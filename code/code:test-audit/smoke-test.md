# Smoke test

Referencia del paso 8.

Un smoke test responde una sola pregunta: ¿la aplicación desplegada inicia y hace lo mínimo? Es una prueba de entrada, barata y rápida: si falla, no se sigue probando, el fallo bloquea la promoción de la versión e indica su causa. No necesita ser exhaustivo.

## Qué comprueba

Solo comprobaciones críticas (si una falla, el sistema no sirve), rápidas y de solo lectura: no inserta en la base de datos ni en otros servicios.

- La aplicación arranca y muestra lo esperado, como la pantalla de inicio.
- Los servicios de los que depende (base de datos, cola de mensajes) funcionan.
- Un endpoint importante responde, como la consulta de un producto. Al menos una lectura pasa por la base de datos.
- La versión desplegada es la última.

Si lee con una cuenta, es una cuenta de prueba identificable. Tiene un presupuesto fijado: menos de 60 segundos y un máximo de comprobaciones que define el proyecto.

Las reglas de negocio, los casos borde, la carga y el monitoreo continuo quedan para otras pruebas. El smoke test se suma a las unitarias y no las reemplaza.

## Cuándo corre

| Momento | Contra qué |
| --- | --- |
| Pre-push | La aplicación levantada en local con sus servicios |
| GitHub, antes del merge o push a `main` | La aplicación levantada en el workflow con sus servicios |
| Antes de poner en producción, si hay un entorno previo | Ese entorno |
| Después de cada deploy, como mínimo una vez | La aplicación desplegada, y decide si el deploy es aceptable |

Pre-push y GitHub son obligatorios en la auditoría, igual que la corrida posterior al deploy en un proyecto que se despliega. Comparar la versión aplica donde hay un deploy.

## Cómo auditarlo

1. **Que exista**: el test, su comando y quién lo dispara en cada momento de la tabla. El hook de pre-push cuenta si está versionado en el repo y se instala solo o con un paso documentado; uno que vive solo en `.git/hooks` no llega a los demás.
2. **Que bloquee**: ningún paso ignora el fallo (`continue-on-error`, `|| true`) ni despliega sin depender de su resultado. En GitHub, un workflow en `pull_request` a `main` informa, pero el merge y el push directo se frenan solo si la protección de rama o un ruleset de `main` exige ese check. Comprobarlo con `gh api repos/{owner}/{repo}/rules/branches/main` y `gh api repos/{owner}/{repo}/branches/main/protection`. Sin acceso, el reporte dice que quedó sin verificar.
3. **Que se ponga rojo**: correrlo en la copia, contra servicios locales o descartables (revisar antes a dónde apunta el `.env` copiado). Verde con todo arriba; después, apagar de a una cada dependencia, y tiene que fallar nombrando la causa. Contra producción o un entorno compartido, el test se audita leyéndolo.
4. **Que cumpla** lo de "Qué comprueba", con la duración medida en esa corrida.

## Fallas comunes

- Probar solo que `/health` responda 200: la API puede funcionar con la base de datos caída.
- Crecer hasta ser una prueba e2e: se vuelve lento y frágil.
- Seguir con el despliegue aunque falle.

## Reporte

Cada incumplimiento es un hallazgo de la categoría **Smoke test**, con id como los demás. Cita el `archivo:línea` del test, hook o workflow; si falta, dice dónde se buscó. La propuesta trae completos los archivos que faltan (test, hook de pre-push, workflow), con los comandos reales del proyecto, y la regla de rama a activar en GitHub. Todo se crea o se activa recién con aprobación.
