# Plan de trabajo — Plugin `chatbot-wf`

> **Para Claude Code:** este documento es la fuente de verdad del proyecto. Está dividido en una **fundación secuencial compartida** (Fases 0–2, las hace una persona y se mergean a `main` antes de abrir carriles) y dos **carriles paralelos** (Backend y Admin+Widget) que avanzan en ramas separadas sin tocar los mismos archivos. Trocea cada fase en tareas, inspecciona siempre el estado real del repo antes de actuar, y respeta las decisiones cerradas de la sección "Constantes del proyecto" (esas no se improvisan). El "cómo exacto" es tuyo; el "qué" y el "por qué" están aquí.

---

## Constantes del proyecto (decisiones cerradas — no improvisar)

| Concepto | Valor |
|---|---|
| Slug / carpeta / repo | `chatbot-wf` |
| Text-domain | `chatbot-wf` |
| Namespace PHP | `ChatbotWF\` |
| Prefijo de opciones, constantes, hooks, REST | `cbwf_` (REST namespace: `chatbot-wf/v1`) |
| PHP mínimo | **8.2** (declarado en `Requires PHP`) |
| WordPress objetivo | última estable de la rama 6.x (fijada en `.wp-env.json`) |
| SO de desarrollo | Windows + WSL2 (el repo vive **dentro** de WSL2, no en `C:\`) |
| Proveedor LLM inicial | Claude (Anthropic). API key del lado servidor, **nunca** del frontend |
| Flujo git | ramas + pull requests; `main` siempre desplegable |
| Audiencia del endpoint REST | **Público** — visitantes anónimos incluidos. Nonce de WP válido para invitados vía cookie de sesión |
| Rate limiting | **Propio en el plugin**: cuotas configurables (msg/min y msg/día) por IP y/o sesión. Persistencia en transients, UI en página de ajustes |
| Cliente HTTP / Composer | **Sin Composer**. Llamadas a Anthropic vía `wp_remote_post` (HTTP API de WordPress). Composer sí permitido más adelante solo para herramientas de dev (PHPUnit/PHPCS), nunca en runtime |
| Ubicación de la API key | **Híbrida**: si `define('CBWF_API_KEY', '...')` existe en `wp-config.php`, prima sobre todo. Si no, fallback a `cbwf_settings['api_key']` editable en la UI. La UI debe detectar la constante y deshabilitar el campo con un aviso |

**Nota sobre la API key:** durante el desarrollo aún **no hay** key de Anthropic. El carril Backend debe incluir un proveedor *mock* para poder construir y probar el bucle de conversación sin gastar créditos ni depender de la key real.

---

## Estado de paralelización

```
SECUENCIAL (una persona, mergea a main)
  Fase 0  Entorno local WSL2 + Docker + wp-env
  Fase 1  Esqueleto y bootstrap del plugin
  Fase 2  CONTRATO de la API  ← señal de salida: a partir de aquí, dos carriles
        │
        ├──────────────► CARRIL A — Backend        (rama: feat/backend)
        │                  Fase A1  Endpoint REST con forma de bucle
        │                  Fase A2  Capa de proveedor LLM + impl. Claude + mock
        │                  Fase A3  Errores, timeouts, robustez
        │
        └──────────────► CARRIL B — Admin + Widget  (rama: feat/admin-widget)
                           Fase B1  Página de ajustes (Settings API)
                           Fase B2  Widget embebible (UI)
                           Fase B3  Cableado widget ↔ endpoint real

INTEGRACIÓN  (cuando ambos carriles cierran)
  Fase F  Merge, prueba end-to-end, pulido
```

**Regla de oro anti-colisión:** cada carril tiene su propio subárbol de archivos (ver "Mapa de propiedad de archivos" más abajo). Si una tarea necesita tocar un archivo del otro carril, **se detiene y se anota como punto de integración** en lugar de editarlo.

---

# FUNDACIÓN SECUENCIAL (una persona → `main`)

## Fase 0 — Entorno local reproducible

**Objetivo:** que cualquiera de los dos pueda clonar el repo en su Windows y tener WordPress corriendo en minutos, idéntico en ambas máquinas.

**Contexto que Claude Code debe conocer (y explicar al usuario la primera vez):**
- El entorno corre sobre la cadena **WSL2 → Docker Desktop → Node → wp-env**. WSL2 es un Linux real dentro de Windows; Docker empaqueta PHP/MySQL/WordPress en contenedores reproducibles; `wp-env` (herramienta oficial de WordPress en Node) orquesta esos contenedores leyendo un archivo `.wp-env.json`.
- El repositorio **debe** vivir dentro del sistema de archivos de WSL2 (p. ej. `~/code/chatbot-wf`). Montarlo desde `C:\Users\...` degrada gravemente el rendimiento de I/O de los contenedores.

**Entregables:**
1. Documento `docs/SETUP-WINDOWS.md` con el proceso de preparación de máquina desde cero: instalar WSL2, instalar Docker Desktop con integración WSL2 activada, instalar Node dentro de WSL2 (vía `nvm`, versión LTS fijada), e instalar `wp-env`. Versiones concretas y fijadas, no rangos.
2. `.wp-env.json` en la raíz, declarando: versión de WordPress (6.x estable concreta), versión de PHP (8.2), el plugin actual montado en el contenedor, y el puerto local. Incluir comentarios o un bloque en el README explicando cada campo.
3. `.nvmrc` con la versión de Node fijada, para que ambos usen la misma.
4. Sección en `README.md`: comandos exactos para levantar (`wp-env start`), parar (`wp-env stop`), destruir y recrear (`wp-env destroy` / `clean`), y acceder al admin de WordPress (URL local, usuario y contraseña por defecto de wp-env).
5. `.gitignore` apropiado para un plugin WordPress + Node (node_modules, vendor si aplica, artefactos de build).

**Criterios de aceptación:**
- En una máquina limpia (siguiendo `docs/SETUP-WINDOWS.md`), `wp-env start` levanta WordPress accesible en el navegador.
- Las versiones de WP, PHP y Node están **fijadas** y son idénticas para ambos desarrolladores.
- El usuario entiende, tras leer el README, qué hace cada comando de wp-env.

**Pedagogía requerida:** explicar brevemente, la primera vez que aparezcan, qué es WSL2, qué es Docker, qué es `wp-env` y por qué el repo va dentro de WSL2.

**Al terminar:** PR a `main`. No abrir carriles todavía.

---

## Fase 1 — Esqueleto y bootstrap (sin lógica)

**Objetivo:** andamiaje del plugin: estructura de carpetas, autoloader, archivo principal con cabecera, constantes y un orquestador que registre hooks. **Nada de lógica de negocio aún.**

**Contexto que Claude Code debe conocer (y explicar la primera vez):**
- **Cabecera del plugin:** el archivo principal lleva un bloque de comentario que WordPress lee para mostrar el plugin en el admin (`Plugin Name`, `Description`, `Version`, `Requires PHP: 8.2`, `Requires at least`, `Text Domain: chatbot-wf`). `Requires PHP` impide la activación en servidores con PHP menor, evitando fatal errors en producción.
- **Autoloader:** en vez de incluir archivos a mano, se registra un autoloader (PSR-4 sobre el namespace `ChatbotWF\`) que carga la clase justo cuando se usa. Más limpio y escalable.
- **Hooks (`add_action`/`add_filter`):** WordPress es dirigido por eventos. El plugin no se ejecuta "en orden de arriba abajo"; engancha funciones a momentos del ciclo de vida de WordPress. El **orquestador** centraliza todos esos enganches en un sitio para tener un mapa único de "qué hace este plugin y cuándo".
- **Hooks de activación/desactivación:** `register_activation_hook` / `register_deactivation_hook` corren una sola vez al activar/desactivar; sitio típico para preparar o limpiar estado.
- **Defensa `ABSPATH`:** cada archivo PHP empieza comprobando que se ejecuta dentro de WordPress (`defined('ABSPATH') || exit;`) para que no sea accesible directamente por URL.

**Entregables (estructura propuesta — Claude Code puede ajustar nombres menores, no las fronteras):**
```
chatbot-wf/
├── chatbot-wf.php              # archivo principal: cabecera + arranque
├── uninstall.php               # limpieza al desinstalar (stub por ahora)
├── includes/
│   ├── Autoloader.php          # autoloader PSR-4
│   ├── Plugin.php              # orquestador: registra hooks, punto central
│   └── Activation.php          # lógica de activación/desactivación (stub)
├── admin/                      # (vacío/placeholder — lo llenará Carril B)
├── public/                     # (vacío/placeholder — lo llenará Carril B)
├── src/                        # (vacío/placeholder — lo llenará Carril A)
├── languages/                  # text-domain (placeholder)
├── docs/
└── README.md
```

**Criterios de aceptación:**
- El plugin **se activa y desactiva sin errores** en el WordPress de wp-env y aparece listado en el admin con su cabecera correcta.
- El autoloader carga una clase de prueba sin `require` manuales.
- El orquestador existe y registra al menos un hook trivial (p. ej. carga del text-domain), demostrando el patrón, sin lógica de negocio.
- Todos los archivos PHP tienen la guarda `ABSPATH`.

**Al terminar:** PR a `main`. **Ahora sí** se abren los dos carriles.

---

## Fase 2 — Contrato de la API (documento, no código)

**Objetivo:** congelar la **frontera** entre frontend y backend para que los dos carriles avancen sin verse. Este es el artefacto que hace posible el paralelismo.

**Entregable:** `docs/API-CONTRACT.md` que especifique de forma inequívoca:
- **Endpoint:** método y ruta (`POST /wp-json/chatbot-wf/v1/chat`).
- **Autenticación/seguridad de la petición:** uso de **nonce** de WordPress (token de un solo propósito que viaja en la cabecera para probar que la petición viene de la página legítima y no de un tercero — protección CSRF). El frontend lo recibe inyectado por el backend al cargar la página; el endpoint lo valida.
- **Request body (JSON):** forma exacta. Mínimo: el historial de mensajes (`messages`: array de `{role, content}`) y/o el mensaje nuevo del usuario. Definir si el cliente manda historial completo o solo el turno nuevo (recomendado: historial completo, el servidor es sin estado).
- **Response body (JSON) caso OK:** forma exacta. Debe contemplar **desde ya** la futura existencia de tool calling sin romper compatibilidad (p. ej. un campo `type`/`finish_reason` que hoy siempre vale "message" pero deja sitio a "tool_use" mañana).
- **Response body caso error:** forma exacta y estable (p. ej. `{ code, message }`), y qué códigos HTTP se usan (400 validación, 401/403 nonce, 429 rate del proveedor, 500/502 fallo LLM, 504 timeout).
- **Ejemplos completos** de request y response (OK y error) que el Carril B usará para construir su **mock** y el Carril A usará como especificación a implementar.
- **Audiencia (decisión C1):** el endpoint es **público**. El contrato debe documentar cómo el frontend obtiene el nonce para visitantes anónimos (cookie de invitado WP) y la diferencia con peticiones de usuario logueado.
- **Rate limit propio (decisión C2):** el contrato debe definir un código de error distinto del 429 del proveedor — por ejemplo `code: "rate_limited_local"` con HTTP 429 y cabeceras `Retry-After` y `X-RateLimit-Remaining`. El cliente debe poder distinguir "tú vas demasiado rápido" de "Anthropic está saturado".

**Criterios de aceptación:**
- Ambos desarrolladores leen el contrato y pueden empezar su carril sin más preguntas al otro.
- El contrato no presupone nada del "cómo" interno de cada lado, solo la forma del JSON y los códigos.

**Al terminar:** PR a `main`. A partir de aquí, los carriles A y B trabajan en paralelo en ramas propias.

---

# CARRIL A — Backend  (rama `feat/backend`)

> Depende solo de Fases 0–2 ya en `main`. **No toca** `admin/` ni `public/`. Trabaja en `src/`. Puede desarrollarse y probarse por completo sin que exista el widget, usando peticiones directas al endpoint (curl / cliente REST).

## Fase A1 — Endpoint REST con forma de bucle

**Objetivo:** registrar el endpoint del contrato y estructurarlo desde ya como un **bucle de conversación** preparado para tool calling, aunque hoy dé una sola vuelta.

**Contexto a explicar la primera vez:**
- **REST API de WordPress:** `register_rest_route` crea endpoints propios bajo `/wp-json/`. Cada ruta define método, callback, validación de argumentos y un `permission_callback` (control de acceso — aquí valida el nonce). Nunca dejar `permission_callback` en `true` sin justificación.
- **Por qué "bucle":** el tool calling funciona como un ciclo (LLM responde → ¿pide usar una tool? → se ejecuta → se le devuelve el resultado → vuelve a responder → … → respuesta final). Modelar hoy el flujo como un bucle que casualmente termina en la primera iteración evita reescribirlo cuando se añadan tools.

**Entregables:**
- Registro de la ruta del contrato con su `permission_callback` validando el nonce.
- Validación y saneado del request body conforme al contrato.
- Un "motor de conversación" que implemente el bucle (estructura iterativa con condición de salida), llamando a la capa de proveedor (Fase A2) y devolviendo la respuesta con la forma del contrato.
- Respuestas de error con la forma y códigos del contrato.
- **`permission_callback` (decisión C1):** valida nonce **sin** requerir login. No usar `is_user_logged_in()`. El nonce debe verificarse con la acción correcta y la cabecera estándar (`X-WP-Nonce`).
- **Gate de rate limit (decisión C2):** antes de entrar al bucle del motor, comprobar cuotas (msg/min y msg/día) contra transients indexados por IP y/o sesión. Si se exceden, responder con el error `rate_limited_local` del contrato (no llegar a contactar a Anthropic). Los valores de cuota vienen de `cbwf_settings` (campos definidos en B1).

**Criterios de aceptación:**
- `POST` al endpoint con un body válido devuelve una respuesta con la forma del contrato (usando el proveedor mock de A2).
- Petición sin nonce válido → error con el código correcto.
- Body malformado → 400 con la forma de error del contrato.
- El bucle está escrito como bucle (no como llamada única en línea recta).

## Fase A2 — Capa de proveedor LLM (interfaz + Claude + mock)

**Objetivo:** abstraer el LLM detrás de una **interfaz**, con dos implementaciones: una *mock* (para desarrollar sin key) y una real de Claude. Añadir tools u otro proveedor luego debe ser tocar un solo sitio.

**Contexto a explicar la primera vez:**
- **Patrón interfaz/estrategia:** el motor de conversación habla con un `LLMProviderInterface` (p. ej. método `send(messages, options): respuesta normalizada`), no con Claude directamente. Así el motor no sabe ni le importa qué proveedor hay detrás.
- **De dónde sale la API key:** se lee de la configuración del servidor (la opción guardada por el Carril B / o una constante en desarrollo), **jamás** del request del frontend.

**Entregables:**
- `LLMProviderInterface` con un contrato mínimo y una forma de respuesta normalizada (independiente del formato propio de cada proveedor).
- `MockProvider`: devuelve respuestas deterministas/canned conforme a la forma normalizada; permite simular también un caso de error y un caso "tool_use" futuro.
- `ClaudeProvider`: implementación real contra la API de Messages de Anthropic, traduciendo entre el formato de Anthropic y la forma normalizada. Lee modelo, temperatura y máx. tokens de la config.
- Un punto único de selección de proveedor (factory/config) para alternar mock/Claude.
- **Cliente HTTP (decisión C3):** `ClaudeProvider` llama a la API de Anthropic con `wp_remote_post` (HTTP API de WordPress). **No** se introduce el SDK PHP de Anthropic ni Composer en runtime. Composer sí permitido más adelante para herramientas dev (PHPUnit/PHPCS).
- **Resolución de la API key (decisión C4):** la factory del proveedor lee la key en este orden estricto: (1) constante `CBWF_API_KEY` definida en `wp-config.php`; (2) si no existe, `cbwf_settings['api_key']`. La constante siempre prima sobre el setting cuando ambas están presentes. Exponer un helper interno `cbwf_get_api_key()` para no duplicar la lógica.

**Criterios de aceptación:**
- El motor funciona end-to-end con `MockProvider` sin ninguna key.
- Cambiar de `MockProvider` a `ClaudeProvider` se hace en **un solo lugar**.
- La respuesta normalizada es idéntica en forma venga del mock o de Claude.
- La key nunca aparece en código de cliente ni en el request body.

## Fase A3 — Errores, timeouts y robustez

**Objetivo:** que el backend falle de forma controlada y predecible.

**Contexto a explicar la primera vez:**
- **`wp_remote_post` y timeouts:** las llamadas HTTP salientes usan la HTTP API de WordPress con un `timeout` explícito. Sin timeout, una API lenta cuelga la petición del usuario.
- Distinguir tipos de fallo: error de red/timeout, error del proveedor (4xx/5xx, rate limit 429), respuesta inesperada/no parseable. Cada uno se mapea al código de error del contrato.

**Entregables:**
- Timeout explícito y manejo de fallo de red en `ClaudeProvider`.
- Mapeo de errores del proveedor a los códigos del contrato (incluido 429 y 5xx).
- Manejo de respuesta no parseable / inesperada.
- Que ningún error filtre detalles sensibles (la key, trazas internas) al cliente.

**Criterios de aceptación:**
- Simular timeout → el endpoint responde con el código de timeout del contrato, no se queda colgado.
- Simular 429/5xx del proveedor → código de error correcto y mensaje seguro.
- Los logs internos pueden tener detalle; la respuesta al cliente no expone secretos.

**Al cerrar el carril A:** PR de `feat/backend` a `main` (o a una rama de integración). Listo para conectar con el widget real en Fase F.

---

# CARRIL B — Admin + Widget  (rama `feat/admin-widget`)

> Depende solo de Fases 0–2 ya en `main`. **No toca** `src/`. Trabaja en `admin/` y `public/`. Construye el widget contra un **mock que respeta `docs/API-CONTRACT.md`**, así que no necesita que el backend exista para avanzar.

## Fase B1 — Página de ajustes (Settings API)

**Objetivo:** página de administración con la Settings API: system prompt, API key (guardada de forma segura), modelo y parámetros básicos (temperatura, máx. tokens), con sanitización y validación.

**Contexto a explicar la primera vez:**
- **Settings API:** el framework de WordPress para páginas de ajustes. Se declara un *setting* (`register_setting`, con su `sanitize_callback`), se agrupan campos en *sections* (`add_settings_section`) y se pintan campos (`add_settings_field`). WordPress gestiona el guardado y el nonce del formulario por ti — por eso se usa en vez de un formulario a mano.
- **Options API:** los valores se guardan en la tabla `wp_options` vía `get_option`/`update_option`. La tabla de opciones es un espacio **global** compartido por todos los plugins; por eso todo va bajo una sola opción tipo array con el prefijo `cbwf_`, para no contaminar.
- **Menús del admin:** `add_menu_page`/`add_options_page` registran la entrada en el menú lateral.
- **Sanitización vs validación:** sanitizar = limpiar la entrada a una forma segura (`sanitize_text_field`, `absint`, etc.); validar = rechazar lo que no cumple reglas (temperatura en rango, etc.). Toda entrada se sanea antes de guardar.
- **API key "de forma segura":** como mínimo, no re-mostrarla en claro en el formulario tras guardarla (mostrar placeholder/enmascarada) y solo actualizarla si se introduce un valor nuevo. Documentar la limitación (WordPress no cifra opciones por defecto) y dejar preparado el sitio donde más adelante podría leerse de constante/secreto.

**Entregables:**
- Entrada de menú en el admin y página de ajustes renderizada con Settings API.
- Campos: system prompt (textarea), API key (campo seguro/enmascarado), modelo (select o texto con default sensato), temperatura (número con rango), máx. tokens (entero positivo).
- `sanitize_callback` que sanea y valida cada campo; valores fuera de rango se corrigen o rechazan con aviso.
- Todo persistido bajo una única opción `cbwf_settings` (array).
- **Punto de integración anotado (no implementado aquí):** el backend (Carril A) leerá estos valores. El contrato implícito es "el array `cbwf_settings` contiene estas claves con estos tipos" — anótalo en `docs/API-CONTRACT.md` o un `docs/SETTINGS-SHAPE.md` para que el Carril A sepa qué leer.
- **Cuotas de rate limit (decisión C2):** añadir campos `rate_limit_per_minute` (entero, default 10) y `rate_limit_per_day` (entero, default 200) en la sección de ajustes, con validación de rangos. Documentar su forma en `docs/SETTINGS-SHAPE.md`.
- **Campo API key con detección de constante (decisión C4):** al renderizar el campo, comprobar `defined('CBWF_API_KEY')`. Si está definida: input deshabilitado, valor enmascarado fijo, mensaje "Configurada vía `wp-config.php` — para cambiarla, edita ese archivo". Si no: input normal enmascarado (no re-mostrar en claro), guardando en `cbwf_settings['api_key']`.

**Criterios de aceptación:**
- La página guarda y recarga los valores correctamente.
- Entradas inválidas no se persisten en bruto (rango de temperatura respetado, tokens entero positivo).
- La API key no se muestra en claro tras guardarse.

## Fase B2 — Widget embebible (UI)

**Objetivo:** el chat embebible, con UI pulida, que se puede inyectar en cualquier página del sitio.

**Contexto a explicar la primera vez:**
- **Encolado de assets:** en WordPress el CSS/JS no se mete con `<script>` a mano; se **encola** con `wp_enqueue_script`/`wp_enqueue_style` en el hook adecuado (`wp_enqueue_scripts` para el front). Esto gestiona dependencias, versiones y evita duplicados.
- **`wp_localize_script` / `wp_add_inline_script`:** mecanismo para pasar datos de PHP a JS de forma segura — aquí es como el widget recibe la **URL del endpoint** y el **nonce** sin hardcodearlos.
- **Inyección del widget:** decidir el mecanismo (shortcode y/o hook en el footer). Un shortcode `[chatbot_wf]` es el camino más rápido para "embeber en cualquier página".

**Entregables:**
- Markup + CSS del widget (burbuja flotante / panel de chat), UI cuidada, estado vacío, indicador de "escribiendo", lista de mensajes con roles diferenciados.
- JS del widget que mantiene el historial en memoria y hace `POST` al endpoint del contrato enviando nonce + historial, y pinta la respuesta.
- **Mock local conforme al contrato** para desarrollar sin backend: una bandera/módulo que devuelve respuestas canned con la forma exacta de `docs/API-CONTRACT.md`, incluyendo un caso de error.
- Mecanismo de inyección (shortcode como mínimo) + encolado condicional de assets.
- URL del endpoint y nonce pasados de PHP a JS vía localize/inline (nunca hardcodeados, nunca con la API key).

**Criterios de aceptación:**
- Con el mock activado, el widget mantiene una conversación visual completa de principio a fin.
- El widget muestra de forma elegante el caso de error del contrato.
- Los assets solo se cargan donde se usa el widget.
- En el JS no aparece ninguna API key; solo endpoint + nonce.

## Fase B3 — Cableado al endpoint real

**Objetivo:** sustituir el mock por la llamada real, sin tocar la UI.

**Entregables:**
- Interruptor mock→real centralizado en un solo punto del JS.
- Verificación de que la forma de datos del widget coincide exactamente con el contrato (si algo no encaja, es un bug del contrato o del backend, **no** se parchea en el widget en silencio: se anota como punto de integración).

**Criterios de aceptación:**
- Cambiar de mock a real es un solo cambio.
- El widget no necesita modificaciones de UI para funcionar contra el backend real.

**Al cerrar el carril B:** PR de `feat/admin-widget` a `main` (o a integración).

---

# Fase F — Integración y pulido

**Objetivo:** juntar ambos carriles y validar el flujo completo real.

**Entregables y criterios:**
- Merge de ambas ramas sin conflictos (gracias al mapa de propiedad de archivos).
- El Carril A lee de verdad `cbwf_settings` (system prompt, modelo, temperatura, tokens, key) que guarda el Carril B.
- Prueba end-to-end con `ClaudeProvider` real (requiere ya la API key cargada en ajustes): mensaje del usuario en el widget → endpoint → Claude → respuesta pintada.
- Repaso de seguridad: nonce validado, key nunca expuesta, sanitización en su sitio, `permission_callback` correctos, guardas `ABSPATH`.
- Repaso de los puntos de integración anotados durante los carriles.

---

## Mapa de propiedad de archivos (anti-colisión)

| Ruta | Dueño | Notas |
|---|---|---|
| `chatbot-wf.php`, `includes/`, `uninstall.php` | Fundación (`main`) | Tras Fase 1 quedan estables; cambios coordinados |
| `.wp-env.json`, `.nvmrc`, `docs/SETUP-WINDOWS.md`, `README.md` | Fundación (`main`) | |
| `docs/API-CONTRACT.md` | Fundación → **lectura compartida** | Si hay que cambiarlo después de Fase 2, se cambia en `main` y ambos rebasan |
| `src/**` | **Carril A** | Backend exclusivo |
| `admin/**`, `public/**` | **Carril B** | Admin + widget exclusivo |
| `docs/SETTINGS-SHAPE.md` | Carril B escribe, Carril A lee | Forma del array `cbwf_settings` |

**Si un carril necesita tocar archivos del otro:** se detiene y se registra como punto de integración para la Fase F. No se edita el subárbol ajeno desde una rama de carril.

---

## Resumen de dependencias entre fases

- Fase 0 → 1 → 2 son **estrictamente secuenciales** y van a `main` antes de abrir carriles.
- Carril A (A1→A2→A3) y Carril B (B1→B2→B3) son **independientes entre sí** una vez existe la Fase 2.
- Dentro de cada carril, las fases son secuenciales.
- Fase F requiere ambos carriles cerrados.
- **El único acoplamiento entre carriles** es la forma del array `cbwf_settings` (documentada por B, consumida por A) y `docs/API-CONTRACT.md` (consumido por ambos). Ambos están escritos antes de empezar a programar en paralelo.
