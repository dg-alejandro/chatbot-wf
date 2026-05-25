# Plan de trabajo — `chatbot-wf` (SaaS de chatbot embebible en WordPress)

> **Para Claude Code:** este documento es la fuente de verdad del proyecto. El producto es un SaaS — un plugin WordPress + un backend hospedado por nosotros que orquesta Claude y gestiona licencias de cliente. Una persona a jornada completa. Trocea cada fase en tareas, inspecciona siempre el estado real del repo antes de actuar, y respeta las decisiones cerradas de "Constantes del proyecto" (esas no se improvisan). El "cómo exacto" es tuyo; el "qué" y el "por qué" están aquí.

---

## Aviso sobre plazo

El alcance real son **6–8 semanas de trabajo a jornada completa, una persona**. No entra en una semana. Esa conversación con el jefe es **bloqueante** antes de empezar — si insiste en una semana, hay que renegociar alcance o usar un servicio externo (Chatbase / Voiceflow envuelto en un plugin), no construirlo desde cero. Este plan asume que se acepta el plazo realista.

Si necesitas algo demostrable antes del viernes para enseñar, hay una opción: una **demo cojeada** en una semana (Fases 1 + 2 sin backend SaaS real, con API key hardcoded en variable de entorno y un solo cliente de prueba). Sirve para enseñar concepto, no para vender.

---

## Modelo de producto

- **Producto:** plugin WordPress que añade un chatbot embebido a la web del cliente.
- **Modelo comercial:** SaaS. El cliente paga una suscripción mensual (planes por número de mensajes/mes). Nosotros gestionamos el LLM por debajo, el cliente no se entera de Claude ni de Anthropic.
- **Onboarding del cliente:** descarga el plugin, lo instala, pega una license key que le hemos enviado por email, y el chatbot funciona. Cero APIs, cero cuentas externas, cero configuración técnica.
- **Multi-cliente:** real, vía sistema de licencias en el backend.

---

## Constantes del proyecto (decisiones cerradas — no improvisar)

| Concepto | Valor |
|---|---|
| Slug del plugin | `chatbot-wf` |
| Namespace PHP | `ChatbotWF\` |
| Prefijo PHP (opciones, hooks, REST) | `cbwf_` (REST namespace: `chatbot-wf/v1`) |
| PHP mínimo | **8.2** (declarado en `Requires PHP`) |
| WordPress objetivo | última estable de la rama 6.x |
| LLM provider | Claude (Anthropic). Modelo por defecto `claude-haiku-4-5` (coste), `claude-sonnet-4-5` opcional (calidad) |
| API key de Claude | **Nuestra**, vive solo en el backend SaaS (variables de entorno), jamás en el plugin ni en código cliente |
| Backend SaaS — stack | Node 20 + TypeScript + Hono (framework HTTP ligero), desplegado en Cloudflare Workers |
| Backend SaaS — base de datos | Postgres en Supabase (free tier suficiente para MVP) |
| ORM | Drizzle (TypeScript-first, ligero, sin runtime overhead) |
| Sistema de licencias | License key = UUID v4, asignada a cliente, con plan + cuotas + estado |
| Pasarela de pago | Stripe (Checkout + webhooks). **Diferida a Fase 6** — en MVP las licencias se emiten manualmente |
| SO de desarrollo | Windows + WSL2 para el plugin (WP en wp-env); Node local nativo para el backend |
| Repo | **Monorepo** en `chatbot-wf` con carpetas `plugin/`, `saas/`, `admin/`, `docs/` |
| Versionado | SemVer 0.x.y mientras inestable |
| Flujo git | ramas + pull requests; `main` siempre desplegable |

---

## Arquitectura global

```
Visitante de la web del cliente
       │
       ▼  (mensaje en el widget)
WordPress del cliente (con plugin chatbot-wf instalado)
       │
       │  POST /wp-json/chatbot-wf/v1/chat
       │  body: { messages, nonce }
       ▼
Endpoint REST del plugin
       │  - valida nonce
       │  - añade license_key (de los ajustes)
       │  - reenvía al backend SaaS
       ▼
Backend SaaS (Cloudflare Workers, dominio cbwf-api.tudominio.com)
       │  POST /api/chat
       │  body: { license_key, messages, business_description? }
       │
       │  - valida license_key (existe, activa, dentro de cuota)
       │  - construye system prompt (con descripción del negocio)
       │  - llama a Claude Messages API con NUESTRA API key
       │  - registra consumo (license + tokens + timestamp)
       │  - devuelve respuesta normalizada
       ▼
Plugin recibe respuesta y la devuelve al widget
       ▼
Widget pinta la respuesta al visitante
```

**Punto clave:** el plugin **nunca** habla con Claude directamente. Solo habla con nuestro backend. La API key de Claude vive exclusivamente en variables de entorno del backend SaaS.

---

# Componentes

## Componente A — Plugin WordPress (`/plugin/`)

**Responsabilidad:** UI dentro de WordPress, widget embebido, relay al backend SaaS.

**Estructura:**
```
plugin/
├── chatbot-wf.php           # archivo principal con cabecera
├── uninstall.php            # limpia cbwf_settings
├── includes/
│   ├── Autoloader.php       # PSR-4
│   ├── Plugin.php           # orquestador de hooks
│   ├── Activation.php       # siembra defaults
│   ├── Admin/
│   │   └── SettingsPage.php # página de ajustes
│   ├── Rest/
│   │   └── ChatEndpoint.php # /wp-json/chatbot-wf/v1/chat
│   ├── Saas/
│   │   └── Client.php       # cliente HTTP al backend SaaS (wp_remote_post)
│   └── Widget/
│       └── Enqueue.php      # encola assets, shortcode
├── public/
│   ├── widget.js            # JS vanilla del widget
│   ├── widget.css
│   └── widget.php           # template del shortcode
└── languages/
```

**Página de ajustes (mínima):**
- License key (obligatorio)
- Descripción del negocio (textarea, opcional — se envía al backend como contexto)
- Posición del widget (esquina inf. dcha / izda)
- Color principal (input color)
- Toggle "activar widget"

**Endpoint REST del plugin:**
- `POST /wp-json/chatbot-wf/v1/chat`
- Valida nonce (público, vale para anónimos vía cookie WP)
- Aplica rate limit local básico (anti-spam, no anti-abuso — el backend tiene su propio rate limit por license)
- Llama al backend SaaS con `license_key` + `messages` + `business_description` vía `wp_remote_post`
- Devuelve la respuesta tal cual al widget

**Widget JS:**
- ~300 líneas, vanilla, sin dependencias ni frameworks
- Burbuja flotante con panel desplegable
- Mantiene historial en memoria (sin persistencia para no preocuparse de privacidad)
- `fetch` al endpoint REST del plugin con nonce
- Estados visibles: vacío, escribiendo, error (genérico), license inválida (mensaje específico)

**Defensas:** todas las archivos PHP empiezan con `defined('ABSPATH') || exit;`.

---

## Componente B — Backend SaaS (`/saas/`)

**Responsabilidad:** validar licencias, llamar a Claude, medir consumo, aplicar cuotas.

**Stack:** Node 20 + TypeScript + Hono + Drizzle ORM + Postgres (Supabase).

**Desplegado en:** Cloudflare Workers (free tier hasta 100k requests/día, suficiente para MVP).

**Endpoints:**
- `POST /api/chat` — el principal. Recibe `{ license_key, messages, business_description? }`. Devuelve `{ message, usage }`.
- `GET /api/health` — healthcheck.
- `GET /api/license/:key/usage` — consumo de una license (para panel admin, opcionalmente para el plugin).

**Esquema de BD (mínimo):**

```sql
customers (
  id uuid pk,
  email text,
  name text,
  created_at timestamptz
)

licenses (
  key uuid pk,                -- esta es la license_key del plugin
  customer_id uuid fk,
  plan text,                  -- 'free', 'starter', 'pro'
  status text,                -- 'active', 'suspended', 'cancelled'
  monthly_message_quota int,
  allowed_origins text[],     -- dominios permitidos (anti-robo de license)
  created_at timestamptz,
  expires_at timestamptz
)

usage_events (
  id uuid pk,
  license_key uuid fk,
  timestamp timestamptz,
  input_tokens int,
  output_tokens int,
  model text,
  estimated_cost_cents int
)
```

**Validación de license en cada petición:**
1. ¿Existe la key? Si no → 401.
2. ¿Estado activo? Si no → 403.
3. ¿Cuota mensual no excedida? (count agregado de `usage_events` del mes actual) Si excedida → 429 con código `quota_exceeded`.
4. ¿Origen permitido? (header `Origin` o `Referer` contra `allowed_origins`) Si no → 403.
5. Si todo OK → llamar a Claude.

**Llamada a Claude:**
- Anthropic Messages API.
- System prompt construido por un `SystemPromptBuilder` que recibe: `business_description` del cliente + lista de "knowledge fragments" (hoy vacía, mañana RAG).
- Modelo: `claude-haiku-4-5` por defecto (rápido, barato). Configurable por license en BD para clientes premium.
- `max_tokens` ajustado por plan.

**Después de la respuesta:**
- Inserta un `usage_event` con tokens consumidos.
- Calcula `estimated_cost_cents` usando los precios públicos de Anthropic.

**Rate limiting:**
- Por license: X peticiones/minuto (configurable por plan).
- Implementado con Cloudflare KV o Durable Objects (incluido en Workers).

---

## Componente C — Panel de admin (`/admin/`)

**MVP brutal (Fase 1):** dashboard de Supabase Studio. Las tablas `customers`, `licenses`, `usage_events` se ven y editan desde el UI nativo de Supabase. Crear license = INSERT manual. Suspender = UPDATE manual. Suficiente para los primeros 5 clientes.

**Versión 0.1 (Fase 3):** página Next.js simple desplegada en Vercel con:
- Lista de clientes y sus licenses
- Consumo agregado por license (gráfico simple del mes con Recharts)
- Botones crear license / suspender license
- Auth básica (Supabase Auth con tu email como único admin)

Esto es ~3 días de trabajo, no semanas, porque Supabase + Next.js viene casi resuelto.

---

## Componente D — Facturación (diferido a Fase 6)

**Fase 1 (MVP):** facturación manual. Tú cobras al cliente por transferencia o Stripe link manual, le emites una license. Vale para los primeros 5–10 clientes.

**Fase 6 (cuando haya tracción):** Stripe Checkout + webhooks que crean/suspenden licenses automáticamente.

---

## Preparado para RAG (futuro)

Sin implementar nada de RAG ahora, pero la arquitectura lo soporta:

- **Tool registry vacío en backend:** `class ToolRegistry` con `register(tool: Tool)` y `getDefinitions()`. Vacío hoy. Cuando llegue RAG: `registry.register(new SearchProductsTool(licenseContext))`.
- **`SystemPromptBuilder` extensible:** recibe `knowledgeFragments: string[]` (hoy `[]`, mañana lleno con chunks recuperados).
- **Endpoint `/api/chat` ya pasa `business_description`** del plugin al backend → el backend puede enriquecerlo con knowledge retrieval sin cambiar el contrato.
- **`docs/RAG-ROADMAP.md`:** documento corto explicando qué se añadirá (tool `search_products` para WooCommerce, tool `search_content` para WP_Query, ingesta de embeddings opcional con Voyage AI o Cohere, vector store en Supabase con pgvector).

Coste de dejar esto preparado: ~medio día en Fase 1. Coste de no dejarlo: rehacer todo el flujo del backend cuando llegue RAG.

---

# Fases de ejecución

Orden y duración realista para una persona a jornada completa.

## Fase 0 — Setup (3 días)

**Entregables:**
- Cuentas creadas: Anthropic (con API key + método de pago), Supabase, Cloudflare, Stripe (sandbox), Vercel.
- Repo monorepo `chatbot-wf` con carpetas `plugin/`, `saas/`, `admin/`, `docs/`.
- Entorno local: wp-env funcionando para el plugin; Node 20 + Hono dev server para el backend; Supabase remoto.
- `.env.example` en `saas/` con todas las variables (ANTHROPIC_API_KEY, DATABASE_URL, etc.).
- `.gitignore` global cubriendo node_modules, vendor, .env, build artifacts.
- README raíz con instrucciones de setup en ambos componentes.
- `docs/ARCHITECTURE.md` con diagrama global y explicación de los componentes.

**Criterio de aceptación:** ambos entornos arrancan en menos de 5 minutos siguiendo el README en una máquina limpia.

---

## Fase 1 — Backend SaaS funcional (2 semanas)

**Entregables:**
- Esquema de BD migrado (Drizzle migrations).
- Endpoint `POST /api/chat` que: valida license, llama a Claude, registra consumo, devuelve respuesta normalizada.
- `SystemPromptBuilder` construido (preparado para `knowledgeFragments` futuros).
- `ToolRegistry` vacío pero presente.
- Manejo de errores controlado:
  - Timeout de Claude (>30s) → 504 con código `provider_timeout`.
  - License inválida → 401 con código `invalid_license`.
  - Cuota excedida → 429 con código `quota_exceeded`.
  - Origen no permitido → 403 con código `origin_not_allowed`.
  - Error de Claude (5xx) → 502 con código `provider_error`.
- Rate limit por license con Cloudflare KV.
- Tests de integración básicos (Vitest) sobre el endpoint con `MockClaudeClient`.
- Desplegado en Cloudflare Workers en un subdominio (`cbwf-api.tudominio.com`).
- 1 license seed insertada manualmente en BD para pruebas.

**Criterio de aceptación:** `curl` al endpoint con la license seed devuelve respuesta real de Claude, el `usage_events` se actualiza correctamente, y los 5 casos de error devuelven el código correcto.

---

## Fase 2 — Plugin WordPress MVP (1.5 semanas)

**Entregables:**
- Estructura de plugin (cabecera, autoloader PSR-4, orquestador, guardas ABSPATH).
- Página de ajustes con: license key, descripción del negocio, posición, color, toggle activo.
- Endpoint REST `/chat` que valida nonce y reenvía al backend SaaS vía `wp_remote_post`.
- Widget JS vanilla con burbuja flotante, panel, historial en memoria.
- Encolado condicional de assets (solo donde se usa el shortcode `[chatbot_wf]` o si el toggle global está activo).
- Manejo elegante de errores (license inválida, sin conexión, cuota excedida) con mensajes específicos para el visitante.
- `uninstall.php` que limpia `cbwf_settings` y `cbwf_*` transients.
- `load_plugin_textdomain` registrado para futuras traducciones.

**Criterio de aceptación:** instalas el plugin en un WP limpio, pegas la license seed, embebes el shortcode en una página, abres la página y mantienes una conversación real con Claude. Los 5 errores de Fase 1 se muestran al visitante con mensaje legible.

---

## Fase 3 — Panel de admin v0.1 (3 días)

**Entregables:**
- Dashboard mínimo en Next.js 15 + Supabase Auth.
- Lista de clientes y licenses con su consumo del mes.
- Botones crear license / suspender license / reactivar.
- Gráfico simple de consumo agregado del mes (Recharts).
- Desplegado en Vercel en subdominio (`cbwf-admin.tudominio.com`).
- Auth: solo emails permitidos (whitelist en variable de entorno).

**Criterio de aceptación:** desde el panel puedes crear una license nueva, verla aparecer instantáneamente en la BD, y suspenderla — la siguiente petición del plugin con esa license recibe 403.

---

## Fase 4 — Cuotas, planes y seguridad (1 semana)

**Entregables:**
- Definición de planes (free: 100 msg/mes; starter: 1000 msg/mes; pro: 10000 msg/mes) con cuotas en la tabla `licenses`.
- Verificación de cuota agregada en cada petición (consulta indexada sobre `usage_events` del mes actual).
- Validación de `Origin`/`Referer` contra `allowed_origins` de la license (anti-robo).
- Email de aviso al cliente al llegar al 80% de cuota (vía Resend o similar).
- Auditoría de seguridad:
  - License key transmitida solo en headers (`X-License-Key`), nunca en query strings.
  - CORS configurado en `/api/chat`.
  - Logging sin filtrar PII ni mensajes del usuario.
  - Variables de entorno revisadas (ninguna key en código ni en logs).
  - SQL parametrizado (Drizzle lo hace por defecto, verificar).
- Rate limit por license más fino (X msg/min según plan, en Cloudflare KV).

**Criterio de aceptación:** un cliente que excede su cuota recibe un error claro, no se gasta más dinero en Claude, y recibe email de aviso al 80%. Un intento de usar una license desde un dominio no permitido es rechazado.

---

## Fase 5 — Pulido y onboarding del primer cliente real (1 semana)

**Entregables:**
- Documentación de instalación del plugin para el cliente (PDF o página web).
- Empaquetado del plugin como `.zip` instalable (script de build que excluye `.git`, tests, dev files).
- Proceso documentado de onboarding interno: crear customer en BD → emitir license → enviar email con license + instrucciones de instalación.
- Primer cliente real instalado y funcionando en su web.
- Observabilidad: notificación a tu email si el backend devuelve >X errores en Y minutos (Cloudflare Workers Tail Workers o Logpush a Slack/email).
- Dashboard de costes: vista en el panel admin que muestra el coste estimado mensual agregado para saber el margen.
- `docs/RAG-ROADMAP.md` escrito.

**Criterio de aceptación:** el primer cliente está usando el chatbot en producción, las alertas funcionan (probadas forzando un error), y puedes ver de un vistazo cuánto te estás gastando y cuánto estás facturando.

---

## Fase 6 — Facturación con Stripe (diferida, 1–2 semanas, cuando haya clientes)

**Entregables:**
- Stripe Checkout para suscripciones (free trial opcional).
- Webhooks que: crean license al cobro exitoso, suspenden license al impago, cancelan al unsubscribe.
- Página de "pricing" simple en el panel admin público (`/pricing`).
- Portal del cliente vía Stripe Customer Portal (gestión de su suscripción).
- Email transaccional al alta y al impago.

**Criterio de aceptación:** un cliente nuevo puede ir a la web pública, contratar un plan, pagar, recibir su license automáticamente, e instalarse el plugin sin que tú intervengas.

---

## Resumen de plazos

| Fase | Duración | Acumulado |
|---|---|---|
| 0. Setup | 3 días | 3 días |
| 1. Backend SaaS | 2 semanas | ~2.5 semanas |
| 2. Plugin WP | 1.5 semanas | ~4 semanas |
| 3. Panel admin v0.1 | 3 días | ~4.5 semanas |
| 4. Cuotas y seguridad | 1 semana | ~5.5 semanas |
| 5. Pulido + primer cliente | 1 semana | ~6.5 semanas |
| 6. Stripe (diferido) | 1–2 semanas | ~8 semanas total |

**MVP comercializable sin facturación automática:** 6–7 semanas.
**MVP comercializable con Stripe:** 7–9 semanas.

---

## Lo que NO entra en este plan

- **RAG real** (preparada la arquitectura, no implementado).
- **Streaming SSE** (puede añadirse en fase posterior sin romper el contrato del endpoint).
- **Soporte de otros proveedores LLM** (la interfaz lo permite, no se implementa — solo Claude).
- **Internacionalización del widget** (text-domain preparado, traducciones quedan para después).
- **Themes/branding muy customizable del widget** (un color y una posición, suficiente para MVP).
- **Soporte multi-idioma del bot** (Claude lo hace automáticamente sin lógica nuestra).
- **Analytics avanzadas para el cliente final** (versión básica en panel admin para nosotros, no para el cliente).
- **Tests E2E completos** (tests de integración del backend sí, E2E del flujo completo no).
- **CI/CD elaborado** (deploy manual con `wrangler deploy` y `vercel --prod` en MVP; GitHub Actions cuando duela).

---

## Riesgos principales

1. **Coste de Claude descontrolado.** Mitigación: cuotas duras por license, rate limit por license, alerta a tu email si el gasto diario excede X €. **No diferible — implementar en Fase 1.**
2. **License key filtrada.** Si alguien extrae la license del JS de un cliente y la usa en otro sitio, gasta su cuota. Mitigación: validar `Origin`/`Referer` contra `allowed_origins` en el backend. **Implementar en Fase 4.**
3. **Backend caído = todos los chatbots caídos.** Mitigación: Cloudflare Workers tiene SLA y multi-región. Healthcheck + alerta a tu email. **Implementar en Fase 5.**
4. **Cambios de pricing de Anthropic.** Mitigación: márgenes con holgura en los planes, capacidad de cambiar de modelo (haiku → sonnet o viceversa) por config por license. **Tenerlo en cuenta desde Fase 1.**
5. **Plazo demasiado optimista.** Mitigación: revisar progreso al final de cada fase y ajustar. Si la Fase 1 lleva 3 semanas en vez de 2, todo el resto se desplaza. Comunicar al jefe a tiempo, no el viernes anterior al deadline.
6. **Burnout por trabajar solo.** Real. Mitigación: parar al final de cada fase, no encadenar fases sin pausa. Documentar antes de descansar para no perder contexto.

---

## Lo que hay que hablar con el jefe antes de empezar

1. **Aceptar el plazo de 6–8 semanas.** Si dice "una semana sigue siendo el plazo", la respuesta es: "entonces hago una demo cojeada en una semana sin backend SaaS, con API key hardcoded y un solo cliente, y eso es lo que enseñamos. El producto vendible son 6–8 semanas o usamos Chatbase envuelto en plugin."
2. **Coste de infra mensual estimado.** Free tier para todo en MVP (~0 €/mes los primeros meses). Cuando crezca: 30–80 €/mes (Cloudflare paid plan, Supabase paid, Vercel, dominio, Resend). Asumirlo o tener presupuesto.
3. **Pricing al cliente.** Sugerencia: free (100 msg/mes), starter (1000 msg/mes, 19 €/mes), pro (10000 msg/mes, 59 €/mes). Margen razonable sobre coste de Claude Haiku. Decisión del jefe.
4. **Quién es el primer cliente piloto.** Necesitas un cliente real para Fase 5. Sin él, no validas nada. Idealmente identificado en Fase 0.
5. **Dominio para el SaaS.** Necesitas comprar o asignar uno (ej. `cbwf-api.tudominio.com`, `cbwf-admin.tudominio.com`). Decisión + compra en Fase 0.

---

## Mapa de propiedad de archivos

| Ruta | Propiedad |
|---|---|
| `plugin/**` | Componente A — Plugin WordPress |
| `saas/**` | Componente B — Backend SaaS |
| `admin/**` | Componente C — Panel admin |
| `docs/**` | Compartido |
| `README.md`, `.gitignore`, `.editorconfig` | Raíz, compartido |

Al ser una persona sola no hay riesgo real de colisión, pero el mapa ayuda a tener foco — trabajar un componente a la vez según la fase activa, no saltar entre los tres.
