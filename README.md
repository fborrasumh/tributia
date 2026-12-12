# TributIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25138813.svg)](https://doi.org/10.5281/zenodo.25138813)

Despacho fiscal simulado para la asignatura **1453 Asesoramiento y Práctica Tributaria** (Grado en Derecho, Universidad Miguel Hernández de Elche). Aplicación web de un solo fichero (`index.html`), sin servidor.

**Usar la app:** https://fborrasumh.github.io/tributia/

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt`). El texto de la Guía Docente se cita en español.

## Qué hace

1. **Diagnóstico** (10 actividades, 2 por resultado de aprendizaje) para fijar el punto de partida.
2. **Práctica adaptativa**: un modelo Elo con olvido estima el dominio de cada resultado de aprendizaje (R1-R5). La siguiente actividad se elige por código según el dominio y el peso del resultado en la asignatura. La app explica por qué toca cada actividad. Usa repaso espaciado de los fallos (tras ≥ 3 actividades), intercalado (nunca 3 seguidas del mismo RA) y ejemplos resueltos que se retiran: ejemplo completo → solo el primer paso → sin ayudas.
3. **Banco**: 27 preguntas de elección múltiple con explicación y artículo, y 8 plantillas de problemas calculados con semilla (variantes infinitas y reproducibles): recargo del art. 27, plazo del art. 62.2, recargos del art. 28, sanción (arts. 187, 188 y 191), prescripción (arts. 66-68), plazos de recurso (arts. 223 y 235), IVA 303 e interés de demora (art. 26).
4. **Diagnóstico de errores típicos** por recálculo: sistema de recargos anterior a la Ley 11/2021, mes de más o de menos, reducciones sumadas en vez de encadenadas, días hábiles, plazos de 30 días en vez de meses, interrupciones de la prescripción olvidadas…
5. **Despacho simulado** con 3 casos ficticios. El cliente no cuenta los hechos clave hasta que se le pregunta: sin clave sigue un guion por palabras clave; con clave conversa con IA. El código corrige los cálculos y ofrece la solución razonada. El dictamen recibe una revisión rápida sin IA o feedback socrático con IA, y se exporta a Word.
6. **Calculadoras razonadas** (8), con cada paso y su artículo.
7. **Simulacro de examen** como el de la guía: 1 pregunta teórica (2 puntos, autoevaluada con rúbrica) y 2 prácticas (4 + 4, corregidas por código). Sin IA ni pistas, y con tiempo opcional.
8. **Profesorado**: normativa editable con fecha de revisión; analítica de ítems a partir de las exportaciones anónimas del alumnado (acierto, discriminación y distractores que nadie elige); exportación del banco a Moodle XML, GIFT y CSV; y tabla de alineación de los objetivos literales de la guía con los resultados observables propuestos.

## Cómo se usa la IA (y cómo no)

- **La IA propone y el código comprueba.** Todos los cálculos (fechas, días hábiles, recargos, intereses, sanciones, prescripción, IVA) los hace código determinista probado (`tests/test_nucleo.js`).
- La IA **no recibe nunca las soluciones**. Además, `filtraFugas()` borra de sus respuestas cualquier frase con una cifra o fecha que coincida con una solución.
- En el feedback del dictamen, cada criterio que la IA da por presente debe venir con una **cita literal** del texto del estudiante, que se comprueba por código. Si no hay cita verificable, el criterio queda como «sin evidencia». La IA no pone notas.
- El examen no usa IA, porque el examen real es sin aparatos (Guía, p. 10).
- La reflexión completa, con sus referencias, está en la sección «Usar bien la IA» de la app.

Funciona con la clave de cada persona (OpenAI, Google Gemini o Anthropic Claude), que se guarda solo en su navegador. Sin clave funciona todo salvo el cliente conversacional, la pista con IA y el feedback con IA.

## Privacidad

Las respuestas, el progreso, los dictámenes y la clave se guardan solo en el navegador (IndexedDB y localStorage). Solo si se usa la IA salen hacia el proveedor las preguntas al cliente, la respuesta a un problema o el dictamen. Antes salen enmascarados el correo, el DNI/NIE y el teléfono, y antes del primer envío de cada sesión se muestra una muestra. La CSP impide conexiones a otros orígenes.

**Exportación anónima y voluntaria** (`tributia/1`, JSON). Diccionario de datos:

- `seudonimo`: identificador aleatorio.
- `normativa_revision`: fecha de revisión de la normativa.
- `dominio`: `{R1..R5: {p, n}}`, es decir, probabilidad estimada y número de actividades.
- `eventos`: lista de eventos con estos campos:
  - `ts`: redondeado al minuto.
  - `k`: resp, chat o ia.
  - `fase`: diag, prac, caso o exam.
  - `item`, `ra`, `ok`, `tpl`.
  - `op`: opción elegida.
  - `ayuda`: ejemplo o paso.
  - `uso`, `ia`, `caso`.
- `examenes`: notas orientativas.

**No incluye** nombre, texto libre, dictámenes ni conversaciones.

**Investigación.** Estos datos permiten estudiar el aprendizaje, pero no constituyen por sí solos evidencia publicable. Para publicar hacen falta aprobación del comité de ética (OEP de la UMH), consentimiento informado, cumplimiento del RGPD e, idealmente, un diseño preregistrado con grupo de comparación.

## Normativa

Los parámetros están en `src/nucleo.js` (`NORMA_DEF`), revisados el 13/12/2026:

- LGT tras la Ley 11/2021: recargos del 1 % + 1 % por mes completo, y 15 % + intereses pasados 12 meses.
- Reducciones de las sanciones: 65 / 30 / 40 %.
- Interés de demora: 4,0625 % desde 2023 (Ley 31/2022, PGE prorrogados); 3,75 % en 2016-2022.
- Festivos: solo los nacionales comunes y el Viernes Santo.

El profesorado puede cambiar los parámetros en la app (pestaña «Profesorado»). Cuando cambie la ley, actualízalos y publica una versión nueva.

## Límites

- No es asesoramiento profesional; los casos son ficticios.
- No contempla:
  - festivos autonómicos ni locales (se pueden añadir);
  - regímenes forales;
  - la exoneración del recargo del art. 27.2;
  - suspensiones ni aplazamientos;
  - la ocultación medida por porcentaje (en los ejercicios se da como dato);
  - la normativa autonómica del ISD.
- El cliente sin IA entiende preguntas concretas, no cualquier formulación.
- El dominio es una estimación (Elo con K = 0,45 y olvido de 0,015 por día), no una nota.
- La IA puede equivocarse. **No se ha probado con una clave real**: solo con respuestas simuladas de los tres proveedores.
- La reescritura de los objetivos como resultados observables (R1-R5) y sus pesos son una propuesta de la app que deben validar las profesoras.

## Adoptar la app en otra asignatura

Cambia `src/curriculum.js` (ficha, objetivos y RA), `src/items.js` (banco), `src/casos.js` (casos) y, si procede, las plantillas de `src/nucleo.js`. Después, traduce en `src/tr.js` y ejecuta `python3 build.py`.

**Pruebas:**

- `node tests/test_nucleo.js`: 63 pruebas de la lógica pura.
- `python3 tests/ui_test.py`: 49 comprobaciones con Playwright e IA simulada, entre ellas axe-core WCAG 2.2 AA, móvil, sin red y textos sin traducir.

## Autoría

Fernando Borrás Rocher, Eva Aliaga Agulló y María Soledad Micone (Universidad Miguel Hernández de Elche).

A partir de la Guía Docente 2026-2027 de la asignatura 1453 «Asesoramiento y Práctica Tributaria» (Grado en Derecho, UMH), de Eva Aliaga Agulló y María Soledad Micone.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Eva Aliaga Agulló [0000-0002-2968-2821](https://orcid.org/0000-0002-2968-2821) · María Soledad Micone (pendiente).

**Roles (CRediT):**

- Fernando Borrás Rocher: conceptualización y software.
- Eva Aliaga Agulló y María Soledad Micone: recursos (Guía Docente) y validación del contenido (pendiente).

## Cómo citar

Borrás Rocher, F., Aliaga Agulló, E. y Micone, M. S. (2026). *TributIA* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25138813

## Licencia

MIT. Véase [LICENSE](LICENSE). Para los contenidos pedagógicos (banco de preguntas y casos) podría preferirse CC BY 4.0. Lo deciden los autores.
