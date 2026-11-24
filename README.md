# JuridAI para Claude

Derecho colombiano verificado en la fuente oficial. Este plugin conecta a Claude con el servidor
MCP de JuridAI (`https://mcp.juridai.co/mcp`) y le enseña cuatro flujos de trabajo para abogados
colombianos. JuridAI comprueba en vivo, en la fuente oficial y sin un modelo de lenguaje de por
medio, que una sentencia de la Corte Constitucional, la Corte Suprema de Justicia o el Consejo de
Estado existe con la identidad exacta citada, y que un artículo de una ley, un decreto o un código
rige hoy y con qué texto.

## Qué trae

**El conector JuridAI** (`.mcp.json`), con doce herramientas de solo lectura: `verificar_cita`,
`verificar_escrito`, `vigencia_norma`, `buscar_subregla`, `buscar_jurisprudencia`,
`buscar_doctrina`, `leer_pasaje`, `calcular_plazo`, `valor_uvt`, `liquidar_intereses`,
`revisar_demanda` y `subsanar_inadmision`.

**Cuatro skills:**

- **verificar-escrito**: revisa cada sentencia y cada artículo que cita un escrito (demanda,
  tutela, recurso, memorial o un texto redactado con IA) y devuelve cada cita con su nivel, su
  fuente oficial y el lugar del escrito donde aparece.
- **revisar-demanda**: compara una demanda civil, de familia, ejecutiva o laboral con el texto
  vigente de los requisitos y anexos de la ley, antes de radicarla.
- **subsanar-inadmision**: calcula la fecha límite para subsanar en días hábiles, contrasta cada
  exigencia del auto inadmisorio con la norma vigente y entrega el borrador de la subsanación.
- **liquidar-credito**: liquida los intereses de mora con la tasa certificada de cada periodo y
  arma las pretensiones, el memorial de liquidación del crédito o la objeción.

## Qué envía y a dónde

El plugin no ejecuta código en el equipo del usuario: no tiene hooks, scripts ni servidores
locales. Lo único que sale de la conversación son los argumentos de las herramientas, y solo van
a `https://mcp.juridai.co`:

- la cita o la norma que se va a comprobar (por ejemplo, «T-760 de 2008» o «artículo 90 de la
  Ley 1564 de 2012»);
- en `verificar_escrito`, la lista de citas que Claude saca del escrito, con la página, el lugar
  y la frase del escrito que contiene cada una, sin nombres de personas, cédulas, NIT ni datos de
  contacto (la skill los reemplaza); el documento completo no se envía;
- en `revisar_demanda` y `subsanar_inadmision`, el texto completo de la demanda o del auto que el
  usuario comparte, porque la revisión se hace sobre el documento: JuridAI lo usa solo para
  responder esa consulta, lo procesa en memoria y no lo guarda ni lo registra;
- en los cálculos, las fechas, el capital, los abonos y las costas que se van a liquidar;
- en las búsquedas, el tema consultado.

JuridAI consulta las fuentes oficiales públicas (relatorías de las altas cortes, Secretaría del
Senado, SUIN-Juriscol, normogramas de las entidades y la Superintendencia Financiera). El servidor
no pide cuenta ni credenciales y no guarda el texto de las consultas. De cada uso registra la
herramienta, la duración, el resultado, el nombre de la aplicación cliente y, si la aplicación lo
envía, un identificador seudónimo de la instalación; para seguridad, los servidores guardan unos
tres días la IP de origen, la hora y la ruta de cada petición, sin su contenido. Política de
privacidad: https://www.juridai.co/legal/privacidad

## Límites

Solo cubre derecho colombiano. Comprueba existencia, identidad y vigencia, no que una sentencia
diga lo que un escrito le atribuye. Los términos no conocen las suspensiones de un despacho
concreto. El liquidador no aplica tasas pactadas ni revisa el tope de usura. Es una herramienta
de apoyo: el abogado decide y responde por el escrito.

## In English

JuridAI is a verification layer for Colombian law. This plugin bundles the JuridAI MCP connector
(twelve read-only tools that check rulings and statutes live at the official source, find curated
case-law rules and verbatim passages, count business-day deadlines, compute statutory default
interest, review a claim against the filing requirements of the law and break down a court order
that dismisses a claim for defects) with four skills for Colombian lawyers: checking every citation in a brief, reviewing a
claim before filing, curing a dismissed claim, and computing the debt in an enforcement
proceeding. Only tool arguments are sent, and only to `https://mcp.juridai.co`; the server keeps
no query text. The two document tools receive the full text of the claim or of the court order,
use it only to answer that request, and neither store nor log it. No account needed.

Soporte: https://www.juridai.co/contacto · Términos: https://www.juridai.co/legal/terminos
