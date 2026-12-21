# Freelancers, actividad empresarial y RESICO

Esto es orientación general. Elegir régimen y calcular impuestos con cifras reales es trabajo de un contador: dilo cuando el usuario quiera decidir.

## 1. Darse de alta o actualizar actividades
- Quien ya tiene RFC y empieza a cobrar por su cuenta presenta un **aviso de actualización de actividades económicas y obligaciones** (en línea con e.firma o Contraseña, según el trámite vigente, o en oficina).
- Al darse de alta se eligen actividad y régimen. Los más comunes para personas físicas:
  - **Sueldos y salarios:** trabaja para un patrón.
  - **Actividades empresariales y profesionales (honorarios):** cobra por servicios o vende productos. ISR con deducciones del negocio.
  - **RESICO:** ISR con tasa baja sobre ingresos cobrados, sin deducciones del negocio.
  - **Plataformas tecnológicas:** vende o presta servicios por apps (transporte, hospedaje, ventas en línea).
  - **Arrendamiento:** renta inmuebles (ver `otros-temas.md`).
- Otros avisos al RFC: **cambio de domicilio fiscal**, **suspensión de actividades** (cuando deja de tener ingresos de ese régimen; no se suspende el RFC si hay salarios), **reanudación**, aumento o disminución de obligaciones.
- Después del alta: habilitar Buzón Tributario, tener e.firma vigente y generar la opinión de cumplimiento para confirmar que todo quedó bien.

## 2. Obligaciones generales (honorarios / actividad empresarial)
- **Emitir CFDI de ingreso** por cada cobro. Si el cliente es público en general, CFDI global según las reglas vigentes.
- **Pagos provisionales mensuales de ISR** y **declaración mensual de IVA**, a más tardar el día 17 del mes siguiente.
- **Retenciones:** cuando una persona moral paga honorarios a una persona física, normalmente le retiene ISR e IVA; esas retenciones se acreditan en las declaraciones.
- **Gastos deducibles del negocio:** estrictamente indispensables, con CFDI a su RFC, pagados con medio bancario si pasan de $2,000, y registrados. Las inversiones (equipo, auto) se deducen por porcentajes anuales.
- **Contabilidad:** llevarla según el régimen; la contabilidad electrónica tiene excepciones (por ejemplo, quien usa "Mis cuentas" o está en RESICO). Confirmar en la RMF vigente.
- **DIOT:** declaración informativa de operaciones con terceros, cuando aplique; RESICO está relevado según la RMF 2026 (confirmar para el año que se pregunte).
- **Declaración anual** en abril.
- **Complementarias:** se usan para corregir una declaración ya presentada.
- **Si contrata personal:** registro patronal en IMSS, CFDI de nómina, retenciones de ISR y pago de cuotas. Esto queda fuera del alcance: recomienda contador.

## 3. RESICO (Régimen Simplificado de Confianza), personas físicas
Montos y estado de verificación en `montos.md`.
- **Quién puede:** personas físicas con actividad empresarial, profesional o arrendamiento cuyos ingresos del año no rebasen el límite (2026: $3,500,000). **No pueden:** socios o accionistas de personas morales, residentes en el extranjero con establecimiento permanente, quienes tengan ingresos sujetos a regímenes preferentes, y otros casos del art. 113-E LISR.
- **ISR:** tasa de 1 % a 2.5 % sobre los ingresos **efectivamente cobrados** del mes, sin deducciones del negocio. Pagos mensuales **a más tardar el día 17** del mes siguiente.
- **IVA:** RESICO no elimina el IVA. Si sus actividades están gravadas, cobra y declara IVA mensual.
- **CFDI:** emitir factura por cada cobro; pedir facturas de sus gastos aunque no los deduzca para ISR (sirven para acreditar IVA).
- **Requisitos:** e.firma vigente y Buzón Tributario habilitado.
- **Declaración anual:** sí presenta anual en abril (art. 113-F LISR). **No aplica deducciones personales** por esos ingresos.
- **Salida del régimen** (art. 113-I LISR; confirmar redacción vigente): rebasar el límite de ingresos, dejar de presentar pagos mensuales o la anual en los supuestos que marca la ley, o colocarse en un supuesto que lo impide (por ejemplo, volverse socio de una persona moral). Al salir pasa al régimen general que corresponda y normalmente no puede regresar.
- **Cambio 2027:** hay versiones de que el límite aumenta para 2027. No lo des como hecho sin verlo en el DOF.

## 4. Facturas (CFDI) en el portal
- Emitir, consultar y cancelar en el **portal de factura electrónica** del SAT (login propio; ver `portal-sat.md`).
- **Cancelación:** requiere un **motivo** (01 con relación a un CFDI que lo sustituye; 02 sin relación con errores; 03 no se llevó a cabo la operación; 04 operación nominativa en factura global). En muchos casos el receptor debe aceptar la cancelación. Hay plazos para cancelar dentro del ejercicio. Emitir o cancelar es una **acción con confirmación** (reglas S4/S5 de la skill).
- **Sustitución:** primero se emite el CFDI nuevo y luego se cancela el anterior con motivo 01 relacionándolo.
