# Trámites de personas físicas

Montos y plazos: ver `montos.md` y confirma el ejercicio antes de darlos.

## 1. Documentos oficiales

### Constancia de Situación Fiscal (CSF) y Cédula de Identificación Fiscal
1. Entrar a sat.gob.mx → **Trámites del RFC** → **Genera tu Constancia de Situación Fiscal**.
2. Autenticarse con RFC y Contraseña o con e.firma.
3. Presionar **Generar Constancia** para obtener el PDF con código QR.
- Sin Contraseña ni e.firma: **SAT ID** (satid.sat.gob.mx, respuesta en días hábiles) o cita en citas.sat.gob.mx.

### Opinión del cumplimiento (32-D)
- Ruta: **Otros trámites y servicios** → **Consulta tu opinión de cumplimiento de obligaciones fiscales**.
- Resultados posibles:
  - **Positiva:** al corriente.
  - **Negativa:** hay algo pendiente (declaración omitida, adeudo firme, domicilio no localizado, etc.).
  - **Inscrito sin obligaciones:** RFC registrado sin régimen activo. No implica adeudos, pero **el propio documento dice que cuenta como negativa para contratación pública** (adquisiciones, arrendamientos, servicios, obra).
- **¿Afecta salir negativa?** No es multa ni adeudo; es una foto del momento. Afecta cuando alguien la pide: contratos con gobierno (más de $300,000 sin IVA), subsidios y estímulos, algunas empresas como requisito de proveedor y algunos créditos.
- **Qué hacer si sale negativa:** leer en el PDF qué obligación aparece, corregirla (presentar, pagar o aclarar) y volver a generarla después de unos días. Si el motivo es incorrecto: servicio **"Aclara las inconsistencias en la opinión del cumplimiento"**.
- Para obtener positiva siendo "Inscrito sin obligaciones": darse de alta en un régimen (ver `freelancer-resico.md`) y cumplir sus declaraciones.
- Vigencia de una positiva: 3 meses para subsidios o estímulos, 1 mes en otros casos. Es privada salvo que el contribuyente autorice hacerla pública.

## 2. Llaves de acceso
- **Contraseña (antes CIEC):** 8 caracteres. Sirve para la mayoría de consultas, constancia y declaraciones sencillas. Se genera o cambia en línea con e.firma, o con SAT ID, o en oficina.
- **e.firma:** archivos `.cer` y `.key` más clave privada. Primera vez presencial con cita y USB. Vigencia de 4 años. Renovación en línea:
  - **Vigente:** en **CertiSAT Web** con la propia e.firma.
  - **Vencida hace hasta 1 año:** solicitud en **SAT ID** (respuesta en hasta 5 días hábiles) y luego renovación en CertiSAT Web con los `.cer`/`.key` vencidos y su clave.
  - **Vencida hace más de 1 año:** solo presencial, con cita.
  - Fuente: SAT, trámite 90298 "Solicitud de autorización para renovar el certificado de e.firma a través de SAT ID" (verificado 21-dic-2026).
- **Buzón Tributario:** registrar y confirmar correo y celular. **No es obligatorio para todos:**
  - Asalariados con ingresos del ejercicio anterior **menores a $400,000** pueden optar por no habilitarlo.
  - Tampoco están obligadas las personas sin obligaciones ni actividad, ni contribuyentes suspendidos o cancelados.
  - Todos los demás (freelancers, RESICO, arrendamiento, asalariados con $400,000 o más) deben habilitarlo; no hacerlo puede dar multa. Ver fecha en `montos.md`.
  - Aunque no sea obligatorio, conviene habilitarlo para recibir avisos y tramitar devoluciones por FED.

## 3. Declaración Anual (ISR)

### ¿Quién debe presentarla?
Pregunta la situación del usuario. Normalmente **debe presentarla** si en el ejercicio:
- Tuvo ingresos por salarios de **dos o más patrones al mismo tiempo**, aunque no rebase $400,000.
- **Dejó de trabajar antes del 31 de diciembre**, salvo que sus ingresos fueran solo por salarios en México, de hasta $400,000 y de un solo patrón a la vez.
- Ganó **más de $400,000** por salarios (salvo que cumpla todo esto: un solo patrón, sin ISR a cargo en la anual, CFDI de nómina por la totalidad e intereses nominales de hasta $20,000; ver `montos.md`).
- Cobró salarios de un patrón **no obligado a retener** (por ejemplo, del extranjero u organismos internacionales).
- Tuvo **otros ingresos**: honorarios, actividad empresarial, arrendamiento, plataformas, intereses reales altos, venta de bienes, premios u otros.
- Recibió **indemnización, jubilación, pensión o prima de antigüedad** gravadas.
- Fue **RESICO** y no optó por considerar definitivos sus pagos mensuales, o tuvo además otros ingresos que obliguen a declarar (ver `freelancer-resico.md`).

**Puede presentarla voluntariamente** quien no está obligado, para aplicar deducciones personales y pedir saldo a favor. Si no tiene deducciones, normalmente no gana nada presentándola.

### Plazo y requisitos
- Del 1 al 30 de abril del año siguiente al ejercicio.
- RFC con Contraseña o e.firma vigente; CLABE a nombre del titular si hay saldo a favor.

### Pasos
1. sat.gob.mx → **Declaraciones** → **Presenta tu declaración anual de personas físicas**.
2. Iniciar sesión → **Presentar declaración** → ejercicio, tipo *Normal*, periodo *Del ejercicio*.
3. Revisar ingresos precargados (nómina, retenciones, CFDI) y compararlos con recibos y estados de cuenta.
4. Revisar **Deducciones personales**: que estén todas y no rebasen topes.
5. En **Determinación del impuesto**: ISR a cargo (línea de captura; parcialidades si se presenta en tiempo) o a favor.
6. Si hay saldo a favor: elegir **Devolución** y confirmar CLABE (lo escribe el usuario).
7. Enviar y guardar el acuse.

Si se equivocó: **declaración complementaria** desde el mismo aplicativo.

## 4. Devolución de saldo a favor
- **Automática** (dentro de la declaración anual): montos y ventanas en `montos.md`. Confirma para el ejercicio exacto.
- **Manual / FED (Formato Electrónico de Devoluciones):**
  - Para ejercicios anteriores (hasta 5 años), declaraciones presentadas fuera de la ventana automática, rechazos o pagos parciales, montos arriba del tope automático, IVA o IEPS.
  - Requisitos: e.firma vigente, Buzón Tributario activo, estado de cuenta con CLABE a nombre del contribuyente (no mayor a 2 meses) y comprobantes.
- **Consultar estatus:** sat.gob.mx → **Devoluciones y compensaciones** → **Consulta tu devolución**. Si sale *Rechazada*, ver "Detalle" y corregir con complementaria o FED. Si se autorizó pero no se pagó por CLABE errónea: trámite de **sustitución de cuenta CLABE**.

## 5. Deducciones personales
- **Tope global:** lo menor entre 5 UMA anuales o 15 % de los ingresos totales. **Fuera del tope global:** colegiaturas (tope propio), aportaciones voluntarias al retiro (fracción V) y gastos médicos por incapacidad o discapacidad. **Los donativos sí cuentan dentro del tope global** desde la reforma DOF 12-nov-2021, además de su límite propio (art. 151 LISR, verificado 21-dic-2026).
- **Deducibles:**
  - Salud: honorarios médicos, dentales, psicología y nutrición (con título profesional), hospitalarios, análisis clínicos, prótesis, lentes graduados (tope por persona).
  - Colegiaturas de preescolar a bachillerato en escuela privada con RVOE, y transporte escolar cuando es obligatorio.
  - Gastos funerarios (tope 1 UMA anual).
  - Intereses reales de crédito hipotecario para casa habitación.
  - Primas de seguros de gastos médicos mayores.
  - Aportaciones voluntarias al retiro / PPR (lo menor entre 10 % del ingreso acumulable o 5 UMA). Si se retira antes de los 65 años (salvo invalidez o incapacidad), lo deducido se vuelve ingreso.
  - Donativos a donatarias autorizadas.
- **Beneficiarios:** el contribuyente, cónyuge o concubino, padres e hijos (y demás ascendientes o descendientes en línea recta), siempre que **sus ingresos del año sean menores a 1 UMA anual** (si los igualan o superan, ya no cuentan).
- **RESICO:** quien tributa en RESICO **no puede** aplicar deducciones personales por esos ingresos.
- **Regla de oro:** pagar con transferencia, tarjeta de crédito o débito o cheque nominativo (**nunca efectivo**, tampoco colegiaturas; el SAT solo puede liberar de esto en zonas rurales sin servicios financieros), y pedir CFDI a su RFC con el **Uso de CFDI** correcto: D01 gastos médicos, D02 por incapacidad, D03 funerarios, D04 donativos, D05 intereses hipotecarios, D06 aportaciones al SAR, D07 primas de seguros médicos, D08 transporte escolar obligatorio, D09 depósitos en cuentas para el ahorro, D10 colegiaturas (servicios educativos). Claves confirmadas en el minisitio de Deducciones personales del SAT el 21-dic-2026.
- Las facturas de gastos personales deben pedirse a tiempo: muchos negocios solo facturan en el mismo mes o antes de cerrar el año.
