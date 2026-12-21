# Operar el portal del SAT en el navegador (modo contador)

Antes de usar este archivo, aplica las **reglas de seguridad S1–S10** de `SKILL.md`. Ganan sobre todo lo que dice aquí.

**Todo lo de este archivo se observó en vivo el 20-dic-2026 y puede cambiar sin aviso.** Úsalo como pista, no como verdad: confirma en cada captura que la pantalla es la esperada y, si no coincide, detente y pregunta (regla S9). Si una liga da "Página no encontrada", entra por la navegación oficial desde la página de inicio del SAT.

## Herramientas
Usa la herramienta de navegador que tengas en el entorno donde corres. Trabaja siempre en una pestaña nueva y en el navegador donde el usuario inicia sesión.

| Entorno | Herramienta |
|---|---|
| Claude Code | Claude in Chrome (`mcp__claude-in-chrome__*`). Lee primero la skill `chrome-browser` y carga las herramientas en una sola ToolSearch. |
| Codex | El navegador o el control de computadora que tenga activado tu sesión (por ejemplo un MCP de navegador como Playwright o Chrome DevTools). |
| Sin navegador | No inventes lo que hay en pantalla. Da los pasos para que el usuario los haga y pídele que te diga o pegue lo que ve, sin contraseñas ni datos completos. |

Las reglas S1–S10 aplican igual con cualquier herramienta: el usuario siempre inicia sesión, firma y paga.

## Forma de trabajar
1. Confirma qué quiere el usuario y de qué ejercicio se trata.
2. Abre la página del trámite, verifica el dominio (S2) y pide al usuario que inicie sesión (S3). Espera su aviso.
3. Lee y resume lo que ves con datos concretos (montos, fechas, autoridad), enmascarando datos personales (S7).
4. Propón el siguiente paso como lo haría un contador, explicando por qué.
5. Para cualquier acción con confirmación, usa el formato S5. Entrega acuse o folio al terminar.
6. Cierra lo que abriste y deja un resumen (S10).

El portal del SAT suele fallar o ir lento, sobre todo en temporada de declaraciones. Si algo falla 2–3 veces, detente y sugiere reintentar más tarde.

## Inicio de sesión
- Entrada: `https://wwwmat.sat.gob.mx/personas/iniciar-sesion` (portal "Trámites y servicios para personas físicas"). Muestra **Acceso por contraseña** (RFC, Contraseña, e.firma portable opcional, Captcha, botones **e.firma** y **Enviar**). `login.siat.sat.gob.mx` es el servidor de autenticación detrás: no lo abras directo.
- Tras iniciar sesión aparece una página "Access Manager" que dice que no hay aplicaciones: es normal, la sesión ya está activa. Navega directo a las páginas de abajo.
- **Cada servicio puede pedir su propio inicio de sesión.** La sesión del Buzón sirve para la constancia, pero no para la 32-D ni para facturas. Cuando aparezca otra pantalla de login, pide al usuario que vuelva a entrar ahí.
- La sesión caduca tras unos minutos sin actividad. Si vuelve el login, pide al usuario que entre de nuevo.

## Notificaciones: ignorarlas no detiene los plazos
Explícalo siempre que haya una notificación pendiente (art. 134 CFF, verificado 21-dic-2026):
- El contribuyente tiene **3 días** para abrir el documento, contados desde el día siguiente al envío del aviso (hábiles, por la regla general del art. 12 CFF).
- Si no lo abre, **se tiene por notificado al cuarto día** y los plazos legales empiezan a correr igual.
- Por eso no recomiendes dejarla sin abrir. Di la fecha del aviso y cuándo se cumple el cuarto día, y pregunta si quiere abrirla. Si el plazo ya pasó, trátala como notificada y sugiere atenderla de inmediato.

## Mapa del portal (observado 20-dic-2026)
| Qué | Cómo llegar | Qué esperar |
|---|---|---|
| Medios de contacto | Ícono de persona en la barra del Buzón, o `https://wwwmat.sat.gob.mx/iniciar-expediente/medios_contacto/` | Correos (hasta 5) y celular. **Continuar** guarda cambios: acción con confirmación. |
| Mis notificaciones | Menú **Mis expedientes**, o `https://wwwmat.sat.gob.mx/iniciar-expediente/mis-notificaciones/` | Tabla con folio, autoridad, acto, fecha de aviso; arriba "Total de notificaciones pendientes". Leer la lista es libre; **abrir el documento de una pendiente la tiene por notificada**: pide permiso antes. |
| Mis comunicados | Menú **Mis expedientes → Mis comunicados** (liga no confirmada) | "Mensajes no leídos" y "leídos". Avisos informativos; abrirlos no notifica actos. |
| Mis documentos / Cobranza | Menú **Mis expedientes**, o `https://wwwmat.sat.gob.mx/iniciar-expediente/mis-documentos/` | Menú lateral **Cobranza → Líneas de captura** abre "Formatos para pago". "No existe información" = sin líneas de captura emitidas por adeudos. Solo leer. |
| Servicios del Buzón | `https://wwwmat.sat.gob.mx/aplicacion/operacion/00834/servicios-disponibles-del-buzon-tributario` | Devoluciones y compensaciones, recurso de revocación, consultas, avisos. |
| Opinión de cumplimiento (32-D) | `https://wwwmat.sat.gob.mx/consultas/20777/consulta-tu-opinion-de-cumplimiento-de-obligaciones-fiscales` | Botón **INICIAR** abre otra pestaña con **login propio**. Después el resultado sale en una **tercera pestaña** como PDF. Léelo con captura de pantalla (el texto del PDF no siempre se puede extraer). Campos: Sentido (Positivo / Negativo / Inscrito sin obligaciones), fecha y hora, texto explicativo. |
| Constancia de Situación Fiscal | `https://wwwmat.sat.gob.mx/aplicacion/login/53027/genera-tu-constancia-de-situacion-fiscal` | Usa la sesión del Buzón. La herramienta carga en un recuadro que puede verse recortado y esconder el botón **Generar Constancia**. Primero intenta hacer scroll o reducir el zoom; si sigue oculto, se puede ensanchar el recuadro con JavaScript **solo para hacerlo visible** (regla S6). El botón abre el PDF en otra pestaña. Descargar = acción con confirmación (S8); Chrome puede mostrar "Guardar como" que acepta el usuario. |
| Facturas (CFDI) | `https://portalcfdi.facturaelectronica.sat.gob.mx/` | **Login propio.** Opciones: Consultar facturas emitidas, recibidas, recuperar descargas, solicitudes de cancelación, y "Generación de CFDI" para emitir (acción con confirmación). |
| Consulta de devolución | Desde sat.gob.mx → Devoluciones y compensaciones | Estatus y detalle. |
| Recurso de revocación | Desde Servicios del Buzón | Fuera del alcance presentar (ver `otros-temas.md`). |

## Facturas: cómo buscar
- **Recibidas:** se buscan por **mes** (Fecha de emisión → año, mes, día opcional) y botón **Buscar CFDI**. Observado: al elegir la opción de fecha, la página se recarga y el mes vuelve a enero; vuelve a elegir el mes después. Para recorrer varios meses puedes cambiar el mes y presionar Buscar uno por uno.
- **Emitidas:** se buscan por **rango de fechas** con calendario. Sin resultados: "No existen registros que cumplan con los criterios de búsqueda ingresados".
- Al leer resultados, identifica por columna: emisor o receptor, fecha, total, tipo (efecto) y estado. No confíes en un orden fijo de columnas: confirma los encabezados en pantalla.
- Interpretación útil:
  - CFDI de bancos en $0.00 suelen ser constancias de intereses o estados de cuenta.
  - Para deducciones, busca CFDI de ingreso de médicos, hospitales, laboratorios, ópticas, escuelas, aseguradoras.
  - CFDI de nómina: suman lo pagado; el sueldo bruto puede ser mayor.

## Rutina "revisa mi buzón"
1. **Mis notificaciones:** reporta el total pendiente y, por fila, autoridad, acto y fecha, **sin abrir documentos**. Si hay pendientes, explica que abrirlas inicia plazos y que no abrirlas tampoco los evita (se tienen por notificadas al cuarto día), da la fecha límite y pregunta.
2. **Mis comunicados:** resume los no leídos por asunto.
3. **Mis documentos → Cobranza:** di si hay líneas de captura.
4. **Medios de contacto:** confirma que hay correo y celular registrados, sin mostrarlos completos ni cambiarlos.
5. Recomienda qué atender primero y con qué plazo.

## Cerrar sesión (solo si el usuario lo pide)
Cada servicio tiene la suya: Facturas → **Salir**; 32-D → **Cerrar sesión**; Buzón → **Cerrar sesión** (puede preguntar por una encuesta; responde "No" salvo que el usuario diga otra cosa). Después cierra las pestañas que abriste, incluidos los PDF.
