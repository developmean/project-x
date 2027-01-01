# Fase 0: base reproducible y evidencia

## Objetivo y límite

Preparar una base local que permita construir y evaluar Proyecto X en Windows 11
x64, identificar los bloqueos reales del pin de Servo y dejar criterios
comprobables para las fases posteriores. Esta fase no promete compatibilidad,
rendimiento ni funciones que todavía no se hayan ejecutado y medido; tampoco
inicia una reescritura extensa del motor.

La aplicación (shell) y Servo siguen en repositorios independientes. El shell
consume Servo como dependencia fijada; las correcciones del motor se desarrollan
en el fork, se comparan con el upstream oficial y mantienen su propia trazabilidad.
El pin de integración actual es Servo v0.9.0,
`d3c09dcb1e33f1106af961a2bb2e9db953b1edf8`. No se mueve el pin para resolver un
bloqueo sin una decisión y evidencia documentadas.

## Alcance funcional aprobado (planificado)

La primera etapa usable prevé ventanas y pestañas, navegación, historial,
marcadores, perfil persistente, descargas, permisos y control de popups, además
de bloqueo de anuncios/rastreadores y captura de pantalla. Las etapas posteriores
prevén integraciones propias; soporte WebExtensions comprobado con extensiones
existentes, con Bitwarden oficial como caso prioritario; e integración de
torrents/magnets en el navegador con selección de archivos, cola, pausa y
reanudación, siembra hasta que la persona la detenga y detención del P2P al
cerrar el navegador con reanudación al abrirlo. Este es alcance previsto, no
funcionalidad implementada ni compatibilidad demostrada. Los requisitos de
servicios y medios de la matriz de esta fase se mantienen como pruebas pendientes.

## Método para cambios en Servo

[The Servo Book](https://book.servo.org/) es la referencia principal. Antes de
cada cambio de motor o integración, revisar el capítulo aplicable de
[arquitectura](https://book.servo.org/design-documentation/architecture.html),
[build de Windows](https://book.servo.org/building/windows.html),
[contribución](https://book.servo.org/contributing/getting-started),
[pruebas](https://book.servo.org/contributing/testing.html) y
[embedding](https://book.servo.org/embedding/overview.html). Consultar también
las [API docs](https://doc.servo.org/) y contrastar cada instrucción con el
código, manifiestos y pruebas en el SHA fijado. La documentación publicada puede
referirse a otra revisión.

El Book actual describe su propio contenido como trabajo en curso. Su página
inicial indica que Servo aún trabaja para ser consumible como webview y
recomienda `servoshell` para ejecutar el motor como navegador; el capítulo de
embedding también avisa que la documentación es escasa y está en desarrollo.
Por eso, el spike `winit` debe validarse contra el pin v0.9.0 y no tratarse como
una integración ya soportada por el estado actual del Book. Para cambios del
motor, hacer diffs pequeños, conservar fork y upstream separados, usar `mach`
y las pruebas de upstream correspondientes (incluido WPT cuando aplique), y
registrar comandos, resultados y SHA. No declarar compatibilidad solo porque un
API exista o una compilación pase.

## Criterios de salida

### 1. Build reproducible en Windows 11 x64

- Registrar SHA de Proyecto X y Servo, revisión exacta de Rust estable y target
  MSVC, versiones/componentes de Visual Studio y Windows SDK, `uv`, variables de
  entorno relevantes y comandos efectivos. Contrastar requisitos con el
  [capítulo oficial de Windows](https://book.servo.org/building/windows.html)
  y la revisión fijada.
- Resolver las dependencias de Cargo sin reutilizar una caché temporal del
  respaldo; registrar `Cargo.lock`, fuentes y licencias. Ejecutar una
  compilación limpia en el entorno documentado y repetirla desde los mismos
  insumos. Guardar los resultados y comparar artefactos cuando el proceso los
  produzca de manera determinista; si hay diferencias inevitables, identificarlas
  y explicar cómo se verifica que los insumos son los mismos.
- Guardar comandos y salida relevante, incluyendo cualquier prerequisito que
  falte. La resolución previa de Cargo quedó bloqueada por acceso a
  crates.io/GitHub; no produjo una compilación. También se habían identificado
  ATL y `uv` como faltantes. El estado actual de esos requisitos debe volver a
  verificarse antes de marcar este criterio como aprobado.

### 2. Inventario de dependencias y bloqueos

Mantener una tabla revisada de cada dependencia directa y nativa con versión,
fuente, licencia, función, requisito de build y responsable de actualización.
Incluir recursos de Servo, codecs/medios, TLS, GPU/renderizado, distribución y
componentes de Windows. Marcar cada elemento como verificado, pendiente o
bloqueado, con evidencia (manifiesto, documentación, comando o error). Identificar
explícitamente qué funciones del producto no están cubiertas por la integración
actual: historial/perfil, descargas, MSE, EME/CDM, WebRTC, sandbox e
integraciones propias.

### 3. Seguridad y aislamiento en Windows

- Dibujar los límites de confianza entre interfaz del navegador, contenido web
  remoto, procesos de Servo, perfil, red y archivos descargados. Confirmar en el
  SHA fijado si el modo usado crea procesos separados y qué ocurre cuando la
  función multiproceso está apagada.
- Documentar el mecanismo de aislamiento que realmente se puede aplicar en
  Windows 11 (identidad y privilegios de procesos, acceso al perfil/archivos,
  red, GPU, IPC y límites de recursos), sus restricciones y dependencias.
  Comparar el estado con la guía de arquitectura oficial; no asumir que Rust
  proporciona una sandbox.
- Definir pruebas negativas reproducibles para permisos de sitio, popups,
  descargas y contenido no confiable. Antes de aprobar, demostrar que el
  proceso de contenido no recibe permisos de archivos o privilegios más amplios
  de los que necesita, y registrar los límites que el motor no puede garantizar.

### 4. WPT y matriz representativa de sitios

Fijar la revisión y configuración del conjunto WPT, ejecutar el subconjunto que
corresponda al build disponible y registrar conteos, fallos, omisiones y causas.
Usar los comandos recomendados por el
[capítulo de pruebas](https://book.servo.org/contributing/testing.html), como
`mach test-wpt` para cambios del motor. La línea base de WPT mide pruebas web,
pero no sustituye pruebas de integración con servicios reales.

Mantener una matriz versionada por servicio, recorrido y resultado observable.
La línea base inicial incluye:

| Grupo | Servicios iniciales | Evidencia de recorrido |
| --- | --- | --- |
| Correo | Gmail, Outlook | Inicio de sesión de prueba, sesión persistente, lectura y acciones básicas |
| Vídeo y DRM | YouTube, Netflix | Carga, reproducción, controles, pausa y recuperación; registrar códec, MSE y EME/CDM |
| Videollamadas | Google Meet, Zoom, Microsoft Teams | Acceso, permisos de cámara/micrófono, llamada y compartir pantalla donde el servicio lo permita |
| Redes sociales | Instagram, TikTok, X, Facebook | Acceso, navegación, contenido multimedia y controles esenciales |

Usar cuentas y datos de prueba. Registrar fecha, SO, SHA, URL o caso, resultado,
consola/log relevante y fallos reproducibles. Netflix requiere un CDM obtenido y
autorizado por su proveedor; no se debe eludir DRM ni presentar reproducción
protegida como soportada hasta probar el flujo autorizado. Probar por separado
MSE, EME y WebRTC para poder distinguir un fallo de API, medio, proveedor o
configuración. Mantener la matriz representativa acotada y ampliarla con
resultados, no afirmar compatibilidad con “todo Internet”.

### 5. Línea base de CPU, RAM, energía y estabilidad

Cuando el shell soporte las cargas, medir escenarios equivalentes con 1, 10,
30 y 50 pestañas, y ejecutar la versión de Speedometer registrada en el informe.
Usar el mismo equipo Windows 11 x64, configuración de energía, resolución,
conjunto y orden de páginas, tiempo de calentamiento, red y estado de caché; si
se compara con otro navegador, mantener iguales esas condiciones. Repetir cada
escenario y publicar valores, dispersión y condiciones, no solo una puntuación.

Registrar CPU (uso y tiempo), RAM (por proceso y total), energía con el método y
fuente de medición identificados, errores, cierres, bloqueos y pestañas
recuperadas. Si el equipo no permite medir energía de forma fiable, anotar la
limitación y no sustituirla por una estimación. Usar cargas públicas o casos
locales reproducibles, sin incluir credenciales ni datos privados. No fijar un
objetivo numérico de rendimiento antes de conocer esta línea base; cualquier
meta posterior debe quedar justificada por evidencia y por el hardware objetivo.

## Estado comprobado de esta base

El código heredado de spike abre una URL HTTPS en una ventana `winit` e intenta
crear un `WebView` de Servo en el pin indicado. El build completo no está
verificado por el bloqueo previo de resolución Cargo. En esta etapa se permiten
solo verificaciones locales sin resolver dependencias:

```powershell
cargo +stable fmt --check
cargo +stable metadata --no-deps --format-version 1
```

No se considera aprobado ningún criterio anterior hasta que se adjunte la
evidencia correspondiente. El siguiente paso es cerrar el inventario de
prerrequisitos y obtener una compilación reproducible en el entorno disponible;
no iniciar implementación masiva antes de resolver ese supuesto.
