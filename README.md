# Implementación de una estrategia integral de aseguramiento de calidad basada en agentes de inteligencia artificial para los procesos de cotización y emisión de SCTR mediante pruebas funcionales, automatización y medición del rendimiento

Repositorio: `IAProject`. Proyecto final del curso *AI Powered Quality Engineering* (UTEC Posgrado). Propuesta de aseguramiento de calidad basada en agentes de IA para **SCTR**, una aplicación web en Angular del área de Seguros (usuario: Comercial).

- **Integrante:** Dayhanna Campos (proyecto individual, SUPUESTO).
- **IA permitida:** Claude Code y GitHub Copilot.
- **Datos:** solo sintéticos o anonimizados. Nunca datos reales de clientes ni secretos.

## Por qué se llama así

| Parte del nombre | Qué cubre en el proyecto |
|---|---|
| **Estrategia integral de aseguramiento de calidad** | Estrategia QE basada en riesgo (diseño, ejecución, automatización y control), no pruebas sueltas. Ver [plan.md](plan.md) y [riesgos.md](riesgos.md). |
| **Basada en agentes de inteligencia artificial** | Agente IA (Claude Code y GitHub Copilot) que genera casos, analiza defectos, mantiene scripts y valida resultados, siempre con revisión humana. Ver [propuesta-caso.md](propuesta-caso.md) y [riesgos.md](riesgos.md) (R8). |
| **Cotización y emisión de SCTR** | Los dos flujos críticos donde nace la póliza. La consulta de pólizas, el tercer flujo, completa el ciclo. |
| **Pruebas funcionales** | ~100 casos derivados de 20 HU, con IA y revisión humana. |
| **Automatización** | 60 casos con Playwright + TypeScript, ejecutados en GitHub Actions con quality gates. |
| **Medición del rendimiento** | SPI, CPI, flakiness y cobertura, que miden el desempeño del proyecto y de la automatización (ver [metricas.md](metricas.md)). Las pruebas de carga o performance de la aplicación quedan fuera de alcance. |

## Problema y meta

| | |
|---|---|
| **Problema de calidad** | Automatización inestable, fallos de renderizado y detección tardía de errores funcionales y de autenticación. |
| **Meta** | Reducir 30% el tiempo de diseño y mantenimiento de pruebas y aumentar la cobertura. |
| **Flujos críticos** | (1) Cotización de pólizas, (2) emisión de pólizas, (3) consulta de pólizas. |
| **Ambientes** | QA y Staging (URLs {PENDIENTE}). |

## Alcance

- Estrategia QE basada en riesgo.
- Diseño de casos con IA: 20 HU y ~100 casos (60 automatizados, 40 manuales).
- Automatización UI con Playwright + TypeScript.
- Automatización API, solo si hay acceso (acceso {PENDIENTE}).
- Pruebas visuales de 3 pantallas clave y accesibilidad básica.
- Pipeline en GitHub Actions con quality gates.
- Agente IA: generación de casos, análisis de defectos, mantenimiento de scripts y validación de resultados.
- Informe y presentación final.

Fuera de alcance: otros módulos de SCTR, pruebas de carga o performance, datos reales y producción.

## Documentos

| Archivo | Contenido |
|---|---|
| [propuesta-caso.md](propuesta-caso.md) | Propuesta del caso (entrega 16/11). |
| [alcance.txt](alcance.txt) | Alcance resumido. |
| [plan.md](plan.md) | Plan de pruebas de una página: enfoque, criterios de entrada, salida y suspensión, métricas. |
| [riesgos.md](riesgos.md) | Registro de 15 riesgos ordenados por probabilidad × impacto. |
| [wbs.md](wbs.md) | WBS, cronograma, ruta crítica y holgura. |
| [estimacion.xlsx](estimacion.xlsx) | Plantilla de estimación (PERT, esfuerzo de pruebas, defectos, valor ganado). Trae valores de ejemplo de la clase. |
| [metricas.md](metricas.md) | 4 métricas con fórmula, fuente, frecuencia, umbral y decisión: SPI, CPI, flakiness y cobertura. |
| [reporte-estado.md](reporte-estado.md) | Simulación del reporte de la semana 4 (datos hipotéticos). |
| [CLAUDE.md](CLAUDE.md) | Contexto del proyecto para Claude Code. |

## Esfuerzo y capacidad

| Concepto | Cálculo | Resultado |
|---|---|---|
| Esfuerzo esperado (PERT) | Σ de las 9 actividades | **110,67 h** |
| Capacidad | 15 h/sem × 12 sem | **180 h** |
| Holgura | 180 − 110,67 | **69,33 h** (4,6 semanas) |
| Rango 95% | 110,67 ± 2 × 7,73 | 95,2 a 126,1 h |

Los valores O/M/P del PERT son los de ejemplo de clase, no están adaptados a SCTR. Conviene recalcularlos antes de E2 (riesgo R2).

## Hitos e issues

Cada paquete de nivel 2 del WBS es un issue con su estimación (E, PERT) y una casilla por actividad de nivel 3. La asignación de entregables a cada hito es SUPUESTO.

| Hito | Fecha | Issues |
|---|---|---|
| E1 | 23/11/2026 | #1 Análisis y plan (6,33 h) |
| E2 | 04/12/2026 | #3 Estrategia QE (5,17 h), #4 Diseño de casos con IA (10,67 h) |
| E3 | 18/12/2026 | #5 Automatización UI (31,67 h) |
| E4 | 22/01/2027 | #6 API (17,00 h), #7 Visual y accesibilidad (8,33 h), #8 Pipeline CI (11,00 h), #9 Agente IA (15,33 h) |
| Final | 13/02/2027 | #2 Informe y presentación (5,17 h) |

## Métricas de seguimiento

| Métrica | Fórmula | Umbral de alerta |
|---|---|---|
| SPI | EV / PV | < 0,8 en dos revisiones semanales seguidas |
| CPI | EV / AC (EAC = BAC / CPI) | EAC > 150 h (CPI < 0,74); rojo si EAC > 180 h |
| Flakiness | tests inconsistentes / tests automatizados | > 2% |
| Cobertura de automatización | casos automatizados en verde / total de casos | < 50% a E3 (meta 60%) |

El EV se calcula con la regla 0/100: una actividad suma sus horas solo cuando su casilla está marcada. Detalle en [metricas.md](metricas.md).

## Stack

Playwright + TypeScript, GitHub Actions, Claude Code y GitHub Copilot.

## Pendientes

- URLs de QA y Staging, cuenta sintética de rol Comercial y método de generación de datos sintéticos.
- Acceso a la API de SCTR (decide si se hace 3.2).
- Archivo `politica-ia.md` (aún no existe).
- Línea base de horas sin IA para medir el 30%.
- Confirmar qué entrega cada hito. E1 (23/11) vence antes del fin de 1.1 (25/11).
- Registro diario de horas, necesario para calcular el CPI.
