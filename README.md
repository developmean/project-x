# Proyecto X

Proyecto X es el nombre provisional de un navegador de escritorio de Nómada
Corp. La primera plataforma prevista es Windows 11 x64. El nombre de producto
definitivo aún no está decidido.

## Arquitectura y estado

El navegador y Servo se mantienen en repositorios coordinados e independientes.
Este repositorio contiene la aplicación anfitriona; el repositorio independiente
[`developmean/servo`](https://github.com/developmean/servo) conserva el nombre,
la historia y el ciclo de contribución propios del motor. La integración se fija
a Servo `d3c09dcb1e33f1106af961a2bb2e9db953b1edf8` (Servo v0.9.0) hasta que una
decisión documentada justifique cambiar el pin.

El código actual es un spike mínimo de embedding: crea una ventana con `winit`,
inicializa un `WebView` de Servo y abre una URL HTTPS. Aún no es un navegador
usable a diario: no incluye pestañas, controles de navegación, entrada de
teclado/ratón, sesiones persistentes, descargas, medios ni las integraciones
previstas. No se ha validado una compilación completa ni compatibilidad con
sitios.

La Fase 0 prepara una base reproducible, inventaría dependencias y bloqueos de
Windows y establece las mediciones y pruebas que permitirán decidir el trabajo
posterior. Los criterios y la metodología están en [Fase 0](docs/phase-0.md).

## Referencias para Servo

- [The Servo Book](https://book.servo.org/) es la referencia principal para
  arquitectura, compilación, contribución, pruebas y embedding.
- [API docs de Servo](https://doc.servo.org/) sirven para contrastar las APIs
  utilizadas por la aplicación.
- La documentación publicada puede avanzar respecto al pin del motor. Antes de
  cada cambio en Servo o en la integración, hay que revisar el capítulo
  pertinente y cotejarlo con el código, la documentación API y las pruebas del
  SHA fijado. Registrar la evidencia y usar `mach` y WPT del checkout fijado
  cuando el cambio afecte al motor.
- El Book actual señala que Servo sigue trabajando para ofrecer una biblioteca
  webview consumible y presenta `servoshell` como el navegador de prueba
  recomendado. También marca el capítulo de embedding como trabajo en curso.
  Esto hace necesaria la validación del spike contra Servo v0.9.0; no acredita
  por sí solo que esta integración sea reproducible o mantenible.

## Comprobación local del spike

En Windows, el spike requiere Rust estable x64/MSVC, Visual Studio 2022 Build
Tools, el SDK de Windows, ATL y `uv`, además de los requisitos que indique Servo
para la revisión fijada. No se deben instalar herramientas globales como parte
de esta fase sin autorización. La resolución previa de Cargo quedó bloqueada
por acceso a las fuentes/dependencias; no se obtuvo un ejecutable y no debe
considerarse compilado.

No se incluye `Cargo.lock` todavía: la resolución no produjo un lockfile
verificado. La Fase 0 debe resolver y registrar las dependencias antes de
declarar reproducible el build. Las comprobaciones locales sin resolución de
dependencias son:

```powershell
cargo +stable fmt --check
cargo +stable metadata --no-deps --format-version 1
```

## Licencia

El repositorio declara MPL-2.0, conforme al archivo [LICENSE](LICENSE). El
código del spike conserva su aviso MPL-2.0. Las licencias de Servo y de cada
dependencia se inventariarán por separado durante la Fase 0.
