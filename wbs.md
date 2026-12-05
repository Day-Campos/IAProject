# WBS y cronograma · SCTR (Seguros, web Angular)

**Proyecto:** Implementación de una estrategia integral de aseguramiento de calidad basada en agentes de inteligencia artificial para los procesos de cotización y emisión de SCTR mediante pruebas funcionales, automatización y medición del rendimiento

**Bases del cálculo**
- **E (h):** horas esperadas de `estimacion.xlsx`, hoja «PERT proyecto», con E = (O + 4M + P) / 6. Los niveles 1 y 2 son los de la hoja. El nivel 3 es un reparto SUPUESTO que suma exactamente el E de su actividad (el Excel no llega a ese detalle).
- **Capacidad:** 15 h/sem × 12 sem = 180 h. Equivale a 3 h por día laborable (15 / 5).
- **Fechas:** un solo recurso trabajando en secuencia, 3 h/día de lunes a viernes, desde el lunes 23/11/2026 (semana 1 de las 12). SUPUESTO: no se descuentan feriados (por ejemplo 25/12 y 01/01) ni imprevistos.
- Los valores O/M/P del PERT son los de ejemplo de clase, no están adaptados a SCTR.
- Los hitos E1-E4 y Final son los de CLAUDE.md. Qué entrega cada uno no está definido en los archivos: la asignación de la columna Hito es SUPUESTO.

| **Código** | **Paquete de trabajo / actividad** | **E (h)** | **Inicio** | **Fin** | **Depende de** | **Hito** | **¿Ruta crítica?** |
|---|---|---|---|---|---|---|---|
| 1 | **Gestión del proyecto** | 11,50 | 23/11 | 12/01 | | | |
| 1.1 | Análisis y plan del proyecto | 6,33 | 23/11 | 25/11 | | E1 | **Sí** |
| 1.1.1 | Revisión de propuesta y contexto SCTR | 1,50 | 23/11 | 23/11 | | | Sí |
| 1.1.2 | Plan de pruebas (plan.md) | 2,50 | 23/11 | 24/11 | 1.1.1 | | Sí |
| 1.1.3 | Riesgos y WBS | 2,33 | 24/11 | 25/11 | 1.1.2 | | Sí |
| 1.2 | Informe y presentación | 5,17 | 11/01 | 12/01 | 4.1, 3.3, 3.2, 5.1 | Final | **Sí** |
| 1.2.1 | Informe final | 3,17 | 11/01 | 12/01 | 5.1.3 | | Sí |
| 1.2.2 | Presentación | 2,00 | 12/01 | 12/01 | 1.2.1 | | Sí |
| 2 | **Estrategia y diseño de pruebas** | 15,83 | 25/11 | 02/12 | | | |
| 2.1 | Estrategia QE | 5,17 | 25/11 | 26/11 | 1.1 | E2 | **Sí** |
| 2.1.1 | Niveles y alcance de automatización | 2,00 | 25/11 | 25/11 | 1.1.3 | | Sí |
| 2.1.2 | Criterios de entrada, salida y suspensión | 1,50 | 25/11 | 26/11 | 2.1.1 | | Sí |
| 2.1.3 | Ambientes y datos sintéticos | 1,67 | 26/11 | 26/11 | 2.1.2 | | Sí |
| 2.2 | Diseño de casos con IA | 10,67 | 26/11 | 02/12 | 2.1 | E2 | **Sí** |
| 2.2.1 | Derivar las 20 HU de los 3 flujos | 2,67 | 26/11 | 27/11 | 2.1.3 | | Sí |
| 2.2.2 | Generar ~100 casos con IA | 5,00 | 27/11 | 01/12 | 2.2.1 | | Sí |
| 2.2.3 | Revisión humana y priorización por riesgo | 3,00 | 01/12 | 02/12 | 2.2.2 | | Sí |
| 3 | **Automatización** | 57,00 | 02/12 | 04/01 | | | |
| 3.1 | Automatización UI (Playwright) | 31,67 | 02/12 | 16/12 | 2.2 | E3 | **Sí** |
| 3.1.1 | Framework, page objects base y autenticación | 6,00 | 02/12 | 04/12 | 2.2.3 | | Sí |
| 3.1.2 | Flujo cotización | 9,00 | 04/12 | 09/12 | 3.1.1 | | Sí |
| 3.1.3 | Flujo emisión | 10,00 | 09/12 | 14/12 | 3.1.2 | | Sí |
| 3.1.4 | Flujo consulta | 6,67 | 14/12 | 16/12 | 3.1.3 | | Sí |
| 3.2 | Automatización API | 17,00 | 25/12 | 04/01 | 2.2 | E4 | No (holgura 25,67 h) |
| 3.2.1 | Exploración y preparación (acceso a la API {PENDIENTE}) | 4,00 | 25/12 | 28/12 | 2.2.3 | | No |
| 3.2.2 | Pruebas API de cotización y emisión | 8,00 | 28/12 | 31/12 | 3.2.1 | | No |
| 3.2.3 | Pruebas API de consulta | 5,00 | 31/12 | 04/01 | 3.2.2 | | No |
| 3.3 | Visual y accesibilidad | 8,33 | 22/12 | 25/12 | 3.1 | E4 | No (holgura 2,67 h, casi crítica) |
| 3.3.1 | Línea base visual de pantallas clave | 4,33 | 22/12 | 24/12 | 3.1.4 | | No |
| 3.3.2 | Accesibilidad básica | 4,00 | 24/12 | 25/12 | 3.3.1 | | No |
| 4 | **Integración continua** | 11,00 | 16/12 | 22/12 | | | |
| 4.1 | Pipeline CI y quality gates (GitHub Actions) | 11,00 | 16/12 | 22/12 | 3.1 | E4 | **Sí** |
| 4.1.1 | Workflow de GitHub Actions | 4,00 | 16/12 | 18/12 | 3.1.4 | | Sí |
| 4.1.2 | Quality gates con los umbrales del plan | 4,00 | 18/12 | 21/12 | 4.1.1 | | Sí |
| 4.1.3 | Reportes y manejo de secretos | 3,00 | 21/12 | 22/12 | 4.1.2 | | Sí |
| 5 | **Agente IA** | 15,33 | 04/01 | 11/01 | | | |
| 5.1 | Agente IA | 15,33 | 04/01 | 11/01 | 2.2 | E4 | No (holgura 27,33 h) |
| 5.1.1 | Diseño del agente | 3,33 | 04/01 | 05/01 | 2.2.3 | | No |
| 5.1.2 | Implementación (casos, análisis de defectos, mantenimiento de scripts, validación de resultados) | 8,00 | 05/01 | 07/01 | 5.1.1 | | No |
| 5.1.3 | Validación y medición de la meta del 30% | 4,00 | 07/01 | 11/01 | 5.1.2 | | No |

Las fechas siguen el orden de ejecución 1.1 → 2.1 → 2.2 → 3.1 → 4.1 → 3.3 → 3.2 → 5.1 → 1.2. Con un solo recurso no se pueden hacer actividades en paralelo, aunque no dependan entre sí.

## Hitos frente a las fechas del plan

| Hito | Fecha | Entrega (SUPUESTO) | Fin planificado | Margen |
|---|---|---|---|---|
| E1 | 23/11 | 1.1 Análisis y plan | 25/11 | **−2 días** (el plan termina después del hito) |
| E2 | 04/12 | 2.1 y 2.2 Estrategia y casos | 02/12 | 2 días |
| E3 | 18/12 | 3.1 Automatización UI | 16/12 | 2 días |
| E4 | 22/01 | 3.2, 3.3, 4.1, 5.1 | 11/01 | 11 días |
| Final | 13/02 | 1.2 Informe y presentación | 12/01 | 32 días |

E1 vence el 23/11, el primer día del cronograma y antes de hoy (01/12). Si E1 exige el plan, hay que confirmar qué se entregó; el cronograma no puede cumplir esa fecha sin empezar antes del 23/11.

## Ruta crítica

**Por dependencias:** 1.1 → 2.1 → 2.2 → 3.1 → 4.1 → 1.2 = 6,33 + 5,17 + 10,67 + 31,67 + 11,00 + 5,17 = **70,0 h**.

Holgura de las actividades fuera de la ruta (por dependencias):

| Actividad | Cálculo | Holgura |
|---|---|---|
| 3.3 Visual y accesibilidad | 11,00 (4.1) − 8,33 | 2,67 h |
| 3.2 Automatización API | 42,67 (3.1 + 4.1) − 17,00 | 25,67 h |
| 5.1 Agente IA | 42,67 − 15,33 | 27,33 h |

Nota: tras 2.2 la ruta crítica sigue 3.1 + 4.1 = 31,67 + 11,00 = 42,67 h. 3.2 dura 17,00 h, así que holgura = 42,67 − 17,00 = 25,67 h. 5.1 dura 15,33 h, así que 42,67 − 15,33 = 27,33 h.

**Con un solo recurso**, la duración la fija la suma de horas, no la ruta por dependencias. Las 110,67 h se hacen en secuencia, así que en la práctica toda la cadena es crítica. Las holguras de la tabla solo dicen en qué orden hay margen para reordenar.

## Holgura frente a mi capacidad

| Cálculo | Resultado |
|---|---|
| Total E (PERT) | **110,67 h** |
| Capacidad (15 h/sem × 12 sem) | **180 h** |
| **Holgura = 180 − 110,67** | **69,33 h = 4,6 semanas** (69,33 / 15) |
| Duración del trabajo = 110,67 / 15 | 7,4 semanas (termina 12/01) |
| σ del total = √Σσ² | 7,73 h |
| Total pesimista (E + 2σ) = 110,67 + 2 × 7,73 | 126,12 h |
| Holgura con el pesimista = 180 − 126,12 | 53,88 h = 3,6 semanas |

**Sensibilidades**
- **Capacidad real desde hoy (01/12):** quedan 74 días (hasta el 13/02) = 74 / 7 = 10,6 semanas, o sea 10,6 × 15 = 158,6 h. Holgura = 158,6 − 110,67 = 47,9 h.
- **Esfuerzo de pruebas de la hoja «Esfuerzo de pruebas» (83,6 h):** las actividades de pruebas del PERT (2.2 + 3.1 + 3.2 + 3.3) suman 10,67 + 31,67 + 17,00 + 8,33 = 67,67 h. Si se usara 83,6 h en su lugar, el total sería 110,67 − 67,67 + 83,6 = 126,6 h, con holgura 180 − 126,6 = 53,4 h.
- **Diseño y automatización frente a la hoja «Esfuerzo de pruebas»:** la hoja da diseño 16,7 h y automatización 45 h; el PERT del WBS da 2.2 = 10,67 h (6,0 h menos) y 3.1 = 31,67 h (13,33 h menos; con 3.2 API, 3.1 + 3.2 = 48,67 h). El WBS usa el PERT como línea base. Si la hoja fuera la correcta, la diferencia se cubre con la holgura.
- En los tres casos el trabajo cabe en 180 h, pero las cifras de entrada siguen siendo de ejemplo. Si tu estimación de SCTR sube, esta holgura se consume primero.
