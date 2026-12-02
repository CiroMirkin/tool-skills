---
name: tools:readme
description: Escribe o reescribe el README.md de un proyecto a partir de relevar todo el repo, en dos modos. Completo, la vitrina estilo open source (logo, badges, features, instalación, uso, diagrama). Simple, solo lo necesario para operar los entornos de desarrollo, pruebas y producción (comandos, configuración, versiones, deploy y versionado). Usar cuando el usuario pida un README, mejorar el que hay, o documentar cómo levantar, probar o desplegar el sistema.
---

# README

Todo lo que dice el README sale del repo: un comando, flag, variable, versión o badge que no está en el repo no existe.

## Pasos

1. **Elegir el modo.** Lo dice el argumento (`/tools:readme simple`, `/tools:readme completo`) o el pedido: *simple* cuando pide lo justo para operar el sistema (levantarlo, probarlo, desplegarlo); *completo* cuando pide la presentación del proyecto. Si el pedido no lo define, preguntar. Hecho cuando el modo está decidido.
2. **Seguir los pasos del modo**: [`completo.md`](completo.md) o [`simple.md`](simple.md). Hecho cuando se cumple el criterio de terminado del último paso de ese archivo.
3. **Reportar** los archivos escritos (`README.md` y, si se creó, `docs.md`) y, como preguntas, lo que no se pudo confirmar desde el repo (un requisito, una versión, un paso de instalación o de deploy dudoso).
