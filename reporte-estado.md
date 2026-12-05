# Reporte de estado · Semana 4 · SCTR (Seguros, web Angular)

**Proyecto:** Implementación de una estrategia integral de aseguramiento de calidad basada en agentes de inteligencia artificial para los procesos de cotización y emisión de SCTR mediante pruebas funcionales, automatización y medición del rendimiento

> **SIMULACIÓN.** Corte: viernes 18/12/2026 (fin de la semana 4). Las actividades terminadas y las horas reales (AC) son **hipotéticas (SUPUESTO)**: no son datos reales del proyecto. Sirve para ensayar el reporte con [wbs.md](wbs.md) y los umbrales de [metricas.md](metricas.md).

## Para gerencia

- **Avance:** de 110,67 h de trabajo planificado hay 47,17 h terminadas (43%).
- **Cronograma (SPI 0,79):** a esta fecha debían estar hechas 60 h y hay 47,17 h, o sea 12,83 h menos de lo planificado.
- **Costo (CPI 0,76):** se trabajaron 62 h para terminar 47,17 h; cada hora rinde 0,76 h de lo planificado.
- **Pronóstico:** al ritmo actual el proyecto costará 145,46 h en lugar de 110,67 h (34,79 h más), pero **cabe en la capacidad de 180 h**, con 34,54 h de holgura.
- **Hitos:** E3 (18/12) no se cumple, porque falta el flujo de consulta y quedaría listo el 23/12. E4 (22/01) quedaría listo el 25/01, un día hábil tarde. El Final (13/02) sigue holgado: el trabajo termina hacia el 27/01.

**Decisión que se pide:** aprobar que la **automatización API (3.2, 17 h) pase del hito E4 al Final**, sin recortar alcance. Así E4 queda listo hacia el 13/01 (7 días hábiles de margen) y todo el trabajo sigue terminando antes del 13/02. Sin esta decisión E4 se incumple.

## Para el equipo técnico

### Entradas

- **PV:** 4 semanas × 5 días × 3 h = **60 h** (SUPUESTO: sin feriados). Según el WBS, a esa fecha estaría terminado 3.1 completo y 4.1.1, con 4.1.2 en curso.
- **BAC:** 110,67 h (total E de [wbs.md](wbs.md)).
- **EV (0/100):** actividades de nivel 3 terminadas (SUPUESTO del escenario).

| Terminadas | E (h) |
|---|---|
| 1.1.1, 1.1.2, 1.1.3 (Análisis y plan) | 6,33 |
| 2.1.1, 2.1.2, 2.1.3 (Estrategia QE) | 5,17 |
| 2.2.1, 2.2.2, 2.2.3 (Diseño de casos con IA) | 10,67 |
| 3.1.1 Framework y autenticación | 6,00 |
| 3.1.2 Flujo cotización | 9,00 |
| 3.1.3 Flujo emisión | 10,00 |
| **EV = 6,33 + 5,17 + 10,67 + 6,00 + 9,00 + 10,00** | **47,17** |

No terminadas: 3.1.4 Flujo consulta (6,67 h) y 4.1.1 (4,00 h) que debía estar completa, más lo que no empezó.

- **AC:** 62 h (SUPUESTO), es decir 15,5 h por semana, 0,5 h por encima de las 15 h de capacidad.

### Cálculos

| Indicador | Cálculo | Resultado |
|---|---|---|
| SV | EV − PV = 47,17 − 60 | **−12,83 h** |
| CV | EV − AC = 47,17 − 62 | **−14,83 h** |
| **SPI** | EV / PV = 47,17 / 60 | **0,786 ≈ 0,79** |
| **CPI** | EV / AC = 47,17 / 62 | **0,761 ≈ 0,76** |
| **EAC** | BAC / CPI = 110,67 / 0,7608 (= 110,67 × 62 / 47,17) | **145,46 h** |
| **ETC** | EAC − AC = 145,46 − 62 | **83,46 h** |
| **VAC** | BAC − EAC = 110,67 − 145,46 | **−34,79 h** (−31,4% de BAC) |
| Holgura contra capacidad | 180 − 145,46 | 34,54 h |
| Semanas que faltan | ETC / 15 = 83,46 / 15 | 5,56 sem |

Con otro supuesto (el atraso fue un hecho aislado y el resto rinde según lo planificado): ETC = BAC − EV = 110,67 − 47,17 = 63,50 h y EAC = 62 + 63,50 = 125,50 h. Es la cota optimista. El pronóstico por CPI es el prudente.

### Semáforo con los umbrales de [metricas.md](metricas.md)

| Métrica | Valor | Umbral | Estado |
|---|---|---|---|
| SPI | 0,79 | Rojo si < 0,8 en dos revisiones seguidas | **Alerta:** primera lectura bajo 0,8 (semana 3 sin dato en la simulación). Si en la siguiente revisión sigue < 0,8, se activa el replanteo de alcance (el viernes 25/12 es feriado: la revisión se haría el 24/12, SUPUESTO) |
| CPI | 0,76 | Verde si EAC ≤ 150 h (CPI ≥ 0,74) | **Verde por EAC, al límite:** EAC = 145,46 h, solo 4,54 h bajo el corte de 150 h. Como CPI < 1, el EAC se recalculó arriba (R2) |
| Flakiness | {PENDIENTE} | ≤ 2% | Sin dato (la simulación no incluye corridas de CI) |
| Cobertura de automatización | {PENDIENTE} | ≥ 50% a E3 | Sin dato; E3 vence hoy |

### Impacto en fechas (3 h/día, sin feriados: SUPUESTO)

| Hito | Trabajo pendiente (plan → ajustado por CPI) | Fecha estimada | Frente al hito |
|---|---|---|---|
| E3 | 3.1.4: 6,67 h → 6,67 / 0,7608 = 8,77 h = 2,92 días desde el 21/12 | 23/12 | 3 días hábiles tarde (18/12) |
| E4 con 3.2 | 3.1.4 + 3.2 + 3.3 + 4.1 + 5.1 = 6,67 + 17,00 + 8,33 + 11,00 + 15,33 = 58,33 h → 76,67 h = 5,11 sem | 25/01 | 1 día hábil tarde (22/01) |
| E4 sin 3.2 (con la decisión) | 41,33 h → 54,33 h = 3,62 sem | 13/01 | 7 días hábiles antes (22/01) |
| Final | 63,50 h → 83,46 h = 5,56 sem | 27/01 | 13 días hábiles antes (13/02) |

Los feriados del 25/12 y 01/01 sumarían unos 2 días a cada fecha. La asignación de entregables a los hitos es SUPUESTO ([riesgos.md](riesgos.md), R12): conviene confirmarla antes de comunicar el cambio.

## Dos acciones

| # | Acción | Fecha | Dueño |
|---|---|---|---|
| 1 | Terminar 3.1.4 Flujo consulta (≈ 8,77 h) antes de empezar 4.1, avisar el nuevo plazo de E3 y registrar las horas del día. | 21/12 al 23/12 | Dayhanna Campos |
| 2 | Re-estimar O/M/P de 3.2, 3.3, 4.1, 5.1 y 1.2 con el ritmo real (CPI 0,76) y recalcular EAC (riesgo R2); si EAC > 150 h, usar la holgura o recortar 3.3 y 3.2. | 29/12 (SUPUESTO) | Dayhanna Campos |
