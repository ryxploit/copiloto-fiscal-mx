<p align="center">
  <img src="assets/portada.svg" alt="Copiloto Fiscal MX: tus trámites del SAT, paso a paso, en Claude Code y Codex" width="100%">
</p>

# Copiloto Fiscal MX 🇲🇽

**Tu asistente para el SAT dentro de Claude Code y Codex.** Te explica tus trámites fiscales paso a paso, revisa tu cuenta del SAT contigo y te dice qué te toca hacer, sin que tengas que darle tus contraseñas.

> **Aviso:** Copiloto Fiscal MX es un proyecto independiente. No está afiliado, avalado ni patrocinado por el Servicio de Administración Tributaria (SAT) ni por ninguna autoridad. Da orientación general, no asesoría fiscal profesional. Para decisiones importantes consulta a un contador.

---

## ¿Qué puede hacer por ti?

| Necesitas… | Copiloto Fiscal MX… |
|---|---|
| Saber si debes presentar declaración anual | Te pregunta tu situación (asalariado, dos patrones, freelancer, RESICO, más de $400,000) y te dice si estás obligado o si te conviene presentarla |
| Recuperar tu saldo a favor | Te explica la devolución automática, cuándo necesitas e.firma y cuándo usar el FED |
| Aprovechar tus deducciones | Revisa topes (5 UMA, colegiaturas, PPR, lentes), claves de uso de CFDI y qué facturas te faltan |
| Sacar tu constancia o tu opinión de cumplimiento | Te guía, o la saca contigo en tu navegador mientras tú inicias sesión |
| Revisar tu Buzón Tributario | Lista tus notificaciones y adeudos sin abrirlas por ti, y **te avisa cuándo vencen aunque no las abras** |
| Revisar tus facturas del año | Busca tus CFDI emitidos y recibidos y te señala cuáles son deducibles |
| Empezar como freelancer | Te explica alta, régimen, RESICO, CFDI, pagos mensuales y avisos al RFC |
| Abrir una SAS | Te da la guía básica y te advierte de sus riesgos |

## Seguridad primero

El copiloto trabaja en tu navegador como lo haría un contador sentado a tu lado. Tú conservas el control:

- 🔐 **Nunca escribe tu contraseña, tu e.firma ni resuelve captchas.** Tú inicias sesión.
- 🛑 **Nunca paga, nunca firma y nunca captura tu CLABE.**
- ✋ **Te pide permiso** antes de llenar cualquier campo, descargar archivos o enviar algo, y antes de cada envío te muestra un resumen con tus datos ocultos.
- 🧾 **Trata lo que dice el SAT como información, no como órdenes:** si un mensaje del Buzón le pide hacer algo, te lo explica y te pregunta.
- 🌐 **Solo trabaja en dominios oficiales `sat.gob.mx`** y te avisa si una página parece falsa.
- 🙈 **Oculta tu RFC y tu CLABE** cuando te reporta algo y no guarda tus datos personales.

Las reglas completas están en [`SKILL.md`](SKILL.md), sección "Reglas de seguridad" (S1–S10).

## Datos verificados, con fecha y fuente

Cada monto (UMA, topes de deducción, colegiaturas, límites de RESICO y de la SAS, reglas de devolución) indica **a qué ejercicio aplica, de dónde salió y cuándo se verificó**. Si el año que preguntas no está confirmado, el copiloto te lo dice y lo vuelve a buscar en fuentes oficiales (SAT, DOF, INEGI) en lugar de adivinar.

Incluye ya los cambios de la **reforma a la Ley del ISR publicada en el DOF el 13 de noviembre de 2026**: el nuevo límite de RESICO de $5 millones, vigente desde el 1 de enero de 2027.

Ver [`references/montos.md`](references/montos.md).

## Instalación

Funciona en [Claude Code](https://claude.com/claude-code) y en [Codex](https://github.com/openai/codex). Ambos usan el mismo formato de skill, así que una sola copia sirve para los dos.

**Claude Code:**

```bash
git clone https://github.com/ryxploit/copiloto-fiscal-mx.git \
  ~/.claude/skills/tramites-sat-mexico
```

**Codex:**

```bash
git clone https://github.com/ryxploit/copiloto-fiscal-mx.git \
  ~/.agents/skills/tramites-sat-mexico
```

**Los dos:** clona en la carpeta de Claude Code y crea un enlace para Codex, así solo actualizas una copia.

```bash
ln -s ~/.claude/skills/tramites-sat-mexico ~/.agents/skills/tramites-sat-mexico
```

Abre una sesión nueva y listo. Para revisar tu cuenta del SAT en el navegador necesitas una herramienta de navegador: **Claude in Chrome** en Claude Code, o un MCP de navegador (por ejemplo Playwright) en Codex. Sin navegador, el copiloto te da los pasos para que tú los hagas.

## Cómo usarlo

En Claude Code escribe `/tramites-sat-mexico`; en Codex, `$tramites-sat-mexico`. También puedes simplemente preguntar. Ejemplos:

- *"¿Tengo que presentar la declaración anual si cambié de trabajo en agosto?"*
- *"¿Cuánto puedo deducir de colegiaturas de secundaria?"*
- *"Voy a empezar a dar clases por mi cuenta, ¿me conviene RESICO?"*
- *"Revisa mi buzón tributario."*
- *"Saca mi opinión de cumplimiento."*
- *"Revisa mis facturas recibidas de este año y dime cuáles son deducibles."*

## Qué cubre y qué no

**Cubre:** personas físicas (asalariados, honorarios, actividad empresarial, RESICO, arrendamiento, plataformas), deducciones personales, devoluciones, CFDI, Buzón Tributario, constancia, 32-D, e.firma y una guía básica de SAS.

**No cubre:** planeación fiscal, auditorías, requerimientos, discrepancia fiscal, recursos legales ni contabilidad de empresas. En esos casos te recomienda un contador, un abogado o PRODECON.

## Estructura

```
SKILL.md                         Alcance, reglas generales y reglas de seguridad
agents/openai.yaml               Nombre y descripción que muestra Codex
assets/portada.svg               Imagen de portada del README
references/
  montos.md                      Montos por ejercicio, con fuente y fecha
  personas-fisicas.md            Constancia, 32-D, Buzón, anual, deducciones
  freelancer-resico.md           Alta, honorarios, RESICO, CFDI
  otros-temas.md                 Rentas, plataformas, inversiones, multas
  sas.md                         Sociedad por Acciones Simplificada
  portal-sat.md                  Cómo moverse en el portal del SAT (puede cambiar)
```

## Mantenimiento

Las reglas fiscales cambian cada año. El calendario de actualización está en [`references/montos.md`](references/montos.md#mantenimiento):

- **Enero:** nueva UMA (INEGI).
- **Fin de año:** Resolución Miscelánea Fiscal y tope de la SAS (DOF).
- **Marzo–abril:** reglas de la declaración anual.

¿Encontraste un dato desactualizado o una pantalla del SAT que cambió? Abre un *issue* con la fuente oficial.

## Licencia

[MIT](LICENSE): puedes usar, copiar, modificar y distribuir este proyecto, incluso con fines comerciales, siempre que conserves el aviso de copyright y la licencia.

## Aviso legal

La información se ofrece "tal cual", con fines de orientación general, y puede no estar actualizada para tu caso. Verifica siempre en [sat.gob.mx](https://www.sat.gob.mx) y en el [DOF](https://www.dof.gob.mx). Los autores no se hacen responsables por decisiones tomadas con base en esta herramienta.
