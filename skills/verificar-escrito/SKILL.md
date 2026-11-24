---
name: verificar-escrito
description: Verifica en la fuente oficial cada sentencia y cada artículo que cita un escrito jurídico colombiano (demanda, tutela, recurso, contestación, memorial, concepto o un texto que redactó una IA), con la página y la frase donde aparece cada cita. Úsala cuando el usuario adjunta o pega un escrito y pide revisar sus citas, confirmar que una sentencia existe o que una norma sigue vigente, o pregunta si tiene citas inventadas o derogadas. Si pide revisar los requisitos de una demanda, usa revisar-demanda; si trae un auto que inadmite, subsanar-inadmision.
---

# Verificar las citas de un escrito

1. Lea el escrito completo y saque cada sentencia y cada artículo que cita, con su página y la frase donde aparece, sin nombres ni documentos de personas.
2. Llame `verificar_escrito` una sola vez con esa lista y siga lo que diga cada fila.
3. Entregue una tabla: cita · dónde está · estado · URL oficial · qué corregir. Diga qué no se pudo comprobar; no lo dé por falso.
