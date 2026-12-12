# Documentos de lanzamiento

Una rama por documento. Cada una dice cuándo aplica (condición detectable en el código o con una pregunta), qué produce y cuándo está hecha. El contenido mínimo de cada cláusula y la fuente de cada exigencia están en [`investigacion-lanzamiento.md`](investigacion-lanzamiento.md), que abre con un resumen de condiciones detectables y trae una sección por rama: 1 términos, 2 cookies, 3 registro de bases, 4 proveedores, 5 procedimientos, 6 tiendas, 7 otros, más la tabla final. Leer su sección antes de escribir la rama, y marcar como pendiente de verificación lo que esa investigación anota como no leído o [secundaria]. Todo sale en `docs/legal/` (o donde el proyecto ya guarde su documentación legal), salvo las páginas públicas, que van donde el proyecto ubica sus rutas.

## Interrogatorio

Preguntar solo lo que el código no responde. Un bloque por vez, cada pregunta con su **respuesta recomendada** y el motivo en una línea, para que el dueño pueda contestar "sí" y avanzar. Cada respuesta se anota con la fecha en `docs/legal/respuestas.md`, que es la fuente de los datos declarados.

| Bloque | Preguntas | Alimenta |
| --- | --- | --- |
| Quién | Perfil (particular u organización, ver abajo), país, domicilio legal, email de contacto y de derechos, ley y tribunal aplicables | Todos |
| A quién | Países de los usuarios, edad mínima, si se cobra, si hay móvil nativo | Privacidad, términos, tiendas |
| Datos | Retención real (incluidos backups), dónde corre cada proveedor, si se puede exportar y borrar la cuenta hoy | Privacidad, procedimientos |
| Terceros | Plan y contrato de cada proveedor, DPA aceptado o no, región de datos | Proveedores |
| Operación | Quién responde un incidente, canal de reportes, plazos que el dueño puede cumplir | Seguridad, procedimientos |

Cortar el interrogatorio cuando cada documento aplicable tiene todos sus datos; las preguntas de una rama que no aplica no se hacen.

### Preguntas sin respuesta

Si el dueño no responde una pregunta, no se insiste ni se frena el resto: se anota en `docs/legal/pendientes.md`, se marca `[pendiente: ...]` donde va el dato y se pasa a la siguiente. Si sin esa respuesta no se puede escribir (el perfil o la voz), se usa la respuesta recomendada y la entrada lo dice como supuesto. Cuando el dueño la conteste más tarde, pasa a `respuestas.md`, se reemplaza el `[pendiente]` y se borra la entrada.

`pendientes.md` agrupa las entradas en este orden: supuestos (preguntas sin respuesta donde se usó la recomendada), datos y decisiones del dueño, y trámites y revisión del abogado. Dentro de cada grupo, primero lo que impide publicar. Cada entrada:

```markdown
### Domicilio legal del responsable

- Pregunta: ¿qué domicilio legal figura como responsable?
- Dónde: `privacidad.md` (Responsable), `terminos.md` (Ley y jurisdicción)
- Quién lo resuelve: dueño
- Respuesta recomendada: un domicilio constituido o profesional, no el particular
- Es importante porque la Ley 25.326 pide identificar al responsable de la base, y sin domicilio la política no dice ante quién se ejercen los derechos ni dónde se notifica un reclamo.
```

"Es importante porque" nombra la consecuencia concreta de dejarlo sin resolver (qué ley se incumple, qué promesa queda falsa, qué trámite no se puede presentar, qué rechaza la tienda), con la fuente de `investigacion.md` o `investigacion-lanzamiento.md` cuando la hay. Nunca un genérico como "para cumplir la ley". Los trámites del checklist y los huecos de desarrollo (exportar o borrar cuenta, banner) también van, con su tarea.

## Perfil del responsable

La primera pregunta del bloque Quién decide el **perfil**, y el perfil cambia lo que se pregunta y cómo se escribe cada documento. Se anota en `respuestas.md` y se repite en la primera fila del checklist.

- **Particular**: una persona humana sin sociedad, con o sin CUIT (monotributo). Cuando factura o cobra en la app, sigue siendo particular para el resto y además es proveedor ante la ley de consumo.
- **Organización**: sociedad (SAS, SRL, SA), asociación civil, fundación o cooperativa, con razón social y CUIT propios.
- Un organismo público queda fuera de la skill: se escriben solo la tabla de evidencia y el checklist, y el resto se deriva al abogado (sus bases siguen reglas propias de la ley y en la UE el DPO es obligatorio [`investigacion-lanzamiento.md`, sección 5]).

| Tema | Particular | Organización |
| --- | --- | --- |
| Responsable en la política | Nombre y apellido, CUIL o CUIT si lo tiene, domicilio y email. El domicilio se publica porque la ley lo pide; recomendar un domicilio constituido o profesional en vez del particular, y dejarlo como decisión del dueño | Razón social, CUIT, domicilio legal y, si existe, el área que atiende consultas y reclamos (como Mercado Libre y PedidosYa en `ejemplos.md`) |
| Voz | Primera persona del singular ("guardo", "uso") o el nombre propio; un "nosotros" sugiere un equipo que no existe. Preguntarlo, con el singular como respuesta recomendada | "Nosotros", con la razón social definida una sola vez al comienzo |
| Contacto | Un alias dedicado (`privacidad@dominio`) en lugar del email personal, para poder delegarlo o cerrarlo sin cambiar la política | Un buzón de un área (`privacidad@`, `security@`) y el contacto del DPO si lo hay |
| Responsabilidad | Responde el patrimonio personal. La limitación de responsabilidad de los términos pesa más, y si cobra, el checklist suma "evaluar constituir una sociedad" como pendiente del abogado, sin recomendarlo la skill | Responde la sociedad. Preguntar si ya hay políticas corporativas o de grupo: los documentos se alinean con ellas y no las contradicen |
| Consumo | Si es gratis y sin fines comerciales, si el dueño entra como proveedor queda como pendiente del abogado. Si cobra, rige completa | Rige completa siempre que haya usuarios finales |
| Registro de bases (AAIP) | Lo presenta la persona con su CUIL o CUIT y clave fiscal. La excepción de uso exclusivamente personal (art. 24) no cubre una app con usuarios | Lo presenta el representante legal con el CUIT de la organización |
| Proveedores y DPA | Los contratos y DPA quedan a nombre de la persona; revisar que la cuenta del proveedor no esté a nombre de otro | A nombre de la organización, y el DPA lo acepta quien puede obligarla |
| Procedimientos | Una sola persona hace todo: plazos que pueda cumplir de verdad, y como limitación, qué pasa si no está disponible (sin reemplazo, tiempos de respuesta). Registro de actividades y evaluación de impacto en su versión mínima | Roles con nombre de área, escalamiento, quién aprueba notificar un incidente y qué categorías de personas acceden a los datos (el registro del art. 21 lo pide) |
| SECURITY.md | Un canal y plazos modestos; sin recompensas ni safe harbor salvo que el dueño los pida | El equipo o buzón de seguridad, y preguntar por programa de recompensas y safe harbor |
| Tiendas | La cuenta de desarrollador individual publica el nombre de la persona como vendedor; si monetiza o distribuye en la UE como comerciante, las tiendas pueden mostrar dirección y teléfono [secundaria, verificar en la política vigente de Apple y Google antes de afirmarlo] | Cuenta de organización, con D-U-N-S en Apple; los datos públicos son los de la sociedad |

Las filas no aplicables al proyecto se saltean, igual que las ramas. Hecho cuando el perfil está en `respuestas.md` y cada documento escrito usa los datos y la voz de su columna.

## Términos y condiciones

Aplica siempre que haya cuentas o contenido de usuario. Produce `terminos.md` más la página pública, con: uso aceptable, cuentas y baja, propiedad y licencia del contenido, limitación de responsabilidad, suspensión, cambios, ley y jurisdicción. Si se cobra, suma las exigencias de consumo de la investigación (información previa, botón de baja, arrepentimiento). El registro y el inicio de sesión enlazan los términos y la política junto al botón (aceptación expresa, con versión guardada). Hecho cuando cada cláusula obligatoria de la investigación aparece y los datos del responsable coinciden con `respuestas.md`.

## Cookies y consentimiento

Aplica si el código usa cualquier cookie o almacenamiento local que no sea estrictamente necesario (analítica, píxeles, A/B, mapas o videos embebidos, fuentes de terceros que cargan al abrir la página). Produce una tabla de cookies y almacenamiento local (nombre, finalidad, duración, tercero, si es necesaria) dentro de la política de privacidad y, si hay no esenciales, el banner: aceptar y rechazar al mismo nivel, nada se carga antes de la elección, la elección se guarda y se puede cambiar. Si solo hay necesarias, la política lo dice y no se agrega banner. Hecho cuando cada cookie y cada clave de `localStorage` del código figura en la tabla, y ningún script no esencial se ejecuta antes del consentimiento.

## Registro de bases de datos

Aplica si el responsable está en Argentina o trata datos de personas en Argentina. Es un trámite y no un texto: produce en `checklist-lanzamiento.md` los datos ya preparados para cargarlo (finalidad, categorías de datos, origen, cesiones y transferencias, medidas de seguridad, tiempo de conservación) y deja el estado en pendiente de presentación. Hecho cuando el dueño tiene todos los campos listos o la investigación confirma que no corresponde, con la fuente.

## Proveedores y transferencias

Aplica si el paso 1 encontró algún tercero que recibe datos de usuarios. Produce `proveedores.md`: una fila por proveedor con qué datos recibe, finalidad, región, URL de su DPA y de su lista de subprocesadores, mecanismo de transferencia internacional y estado (aceptado, pendiente, no aplica). La skill no firma ni acepta nada; deja los enlaces y el paso exacto. Hecho cuando cada tercero de la política de privacidad tiene fila y cada estado es verificado o pendiente.

## Procedimientos internos

Aplica siempre que se traten datos personales. Produce `procedimientos.md`, un runbook mínimo para el tamaño del proyecto: respuesta a un incidente con plazos de notificación, atención de pedidos de acceso, rectificación y supresión con su plazo, registro de actividades de tratamiento (generado de la tabla de evidencia) y evaluación de impacto solo si se trata algo sensible o a gran escala. Cada procedimiento nombra quién lo ejecuta y con qué herramienta del código; si esa herramienta no existe (exportar o borrar cuenta), queda como hueco en el checklist con la tarea de desarrollo, y la política no lo promete como disponible. Hecho cuando cada derecho prometido en la política tiene un procedimiento y una herramienta, o un hueco registrado.

## Tiendas de apps

Aplica solo si el repositorio produce una app para App Store o Google Play (Capacitor, React Native, Expo, carpetas `ios/` o `android/`). Produce `tiendas.md` con las respuestas para las etiquetas de privacidad de Apple y la sección de seguridad de los datos de Google, generadas de la tabla de evidencia, más el requisito de borrar la cuenta desde la app. Hecho cuando cada dato recolectado figura en ambas declaraciones.

## Otros según el caso

Menores, pagos y correo transaccional se agregan como secciones de las ramas anteriores cuando el código o el interrogatorio los activan (por ejemplo, un proveedor de correo suma baja de suscripción y remitente a la política).

## Checklist de lanzamiento

Siempre se produce. `checklist-lanzamiento.md` tiene una fila por documento o trámite con quién lo hace (skill, dueño o abogado), estado, y dónde se publica o presenta. Lo que la skill dejó escrito va como hecho; lo que depende de una firma, un registro o una decisión legal va como pendiente del dueño o del abogado y enlaza su entrada en `pendientes.md`, donde está el dato que falta y por qué importa. Es el cierre honesto de la skill: lo que ahí figura como pendiente no está resuelto por haber leído el código.
