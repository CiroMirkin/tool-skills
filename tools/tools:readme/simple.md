# README simple

El README es un **manual de operación**: quien llega al proyecto copia y pega comandos y deja corriendo los tres entornos (desarrollo, pruebas y producción) sin preguntarle a nadie. Cada línea es un comando, una versión, una variable o un paso que hace falta para operar el sistema; la presentación del proyecto (logo, badges, features, pitch, diagramas) queda para el modo completo.

## Pasos

1. **Relevar cómo se opera el sistema.** Hecho cuando cada pregunta de la tabla tiene su respuesta con la fuente de donde salió, o quedó anotada como pregunta para el reporte.

   | Qué | Dónde buscarlo |
   |---|---|
   | **Versiones** del runtime, del gestor de paquetes y de cada subsistema (Node, Python, PostgreSQL, Redis, Docker, Docker Compose…) | `.nvmrc`, `.node-version`, `.tool-versions`, `.python-version`, `engines` y `packageManager` de `package.json`, `requires-python`, el `FROM` de cada `Dockerfile`, los tags de `image:` en `docker-compose*.yml`, los `setup-*` de los workflows de CI |
   | **Desarrollo**: instalar, servicios que hay que levantar, migraciones y seeds, correr con recarga | scripts de los manifiestos, `Makefile`, `justfile`, `docker-compose*.yml`, carpetas de migraciones, `--help` |
   | **Pruebas**: cómo se prepara el entorno de test (base de datos aparte, variables propias) y qué comandos corren unit, integración, e2e, lint y typecheck | scripts, config del runner de tests, `.env.test`, el workflow de CI que corre los tests |
   | **Producción**: build, dónde y cómo se hace el deploy, migraciones en producción, rollback | workflows de deploy, `Dockerfile`, `Procfile`, `fly.toml`, `vercel.json`, `render.yaml`, manifiestos de Kubernetes o Terraform, scripts de `deploy` |
   | **Configuración**: cada variable de entorno y secreto por entorno, para qué sirve, si es obligatoria y su valor por defecto | `.env.example`, el código que lee el entorno (`process.env`, `os.environ`, `getenv`), los `secrets.` y `env:` de los workflows |
   | **Versionado**: cómo se numera y se publica una versión (semver, tags, changesets, release-please) y qué dispara un release | workflows de release, `CHANGELOG.md`, config de changesets o semantic-release, `git tag` |

   Si dos fuentes se contradicen (`.nvmrc` dice 20 y CI usa 18), el README toma la que usa producción y el reporte lo señala.
2. **Mover a `docs.md` lo que no es operación.** Solo si ya había un README con contenido que no entra en la estructura de abajo (presentación, features, arquitectura, diagramas, historia, FAQ, guías de uso). Ese contenido pasa a `docs.md` en la raíz, tal cual estaba y con sus encabezados, imágenes y links ajustados a la nueva ruta; si `docs.md` ya existe, se agrega al final sin pisar lo que tenía. Nada del README viejo se descarta: lo que sigue siendo cierto y sirve para operar queda en el README, todo lo demás va a `docs.md`. Hecho cuando cada sección del README viejo está en el README nuevo o en `docs.md`.
3. **Escribir** `README.md` en la raíz con la estructura de abajo, en el idioma de los docs del proyecto. Si el paso 2 creó o usó `docs.md`, el README lo enlaza justo debajo de la línea que dice qué es el proyecto. Hecho cuando cada comando, versión y variable del README es uno que el paso 1 encontró en el repo.
4. **Verificar**: cada ruta relativa y cada link existe (en el README y en `docs.md`), cada script nombrado está en su manifiesto, cada variable de la tabla la lee el código o un workflow, y cada valor de ejemplo de un secreto es un placeholder. Hecho cuando no queda ningún link roto ni secreto real.

## Estructura

Una sección por entorno; dentro de cada una, los pasos en el orden en que se ejecutan. Un entorno que el repo no define se omite y va al reporte como pregunta.

```markdown
# <nombre>

<Qué es, en una línea.>

<Solo si existe docs.md: Documentación del proyecto (presentación, arquitectura, guías) en [docs.md](docs.md).>

## Requisitos

| Herramienta | Versión | Fuente |
|---|---|---|
| Node.js | 20.x | `.nvmrc` |
| PostgreSQL | 16 | `docker-compose.yml` |

## Desarrollo

<Clonar, instalar, copiar el `.env`, levantar servicios, migrar y sembrar, correr: un bloque de código por paso.>

## Pruebas

<Cómo se prepara el entorno de test y los comandos de cada tipo de test, lint y typecheck. Qué corre CI y cuándo.>

## Producción

### Deploy

<Dónde corre, qué dispara el deploy (push a una rama, tag, comando manual) y los pasos, incluidas las migraciones y cómo volver atrás.>

### Configuración

| Variable | Para qué | Obligatoria | Por defecto | Entornos |
|---|---|---|---|---|

### Versionado

<Cómo se numera una versión, cómo se publica y qué la dispara.>

## <Opcional: Troubleshooting, con los errores que el repo documenta>
```

- Comandos en bloques con lenguaje (`bash`, `sql`), listos para copiar y pegar.
- Las versiones van con el número exacto que fija el repo; donde el repo solo fija un rango, el rango.
- Admonitions de GitHub (`> [!WARNING]`, `[!IMPORTANT]`) solo para lo que rompe un entorno o destruye datos: una migración irreversible, un comando que borra la base.
