# Métricas del proyecto · SCTR (Seguros, web Angular)

**Proyecto:** Implementación de una estrategia integral de aseguramiento de calidad basada en agentes de inteligencia artificial para los procesos de cotización y emisión de SCTR mediante pruebas funcionales, automatización y medición del rendimiento

Cuatro métricas para tomar decisiones, no para decorar un informe. Cada una dice qué se mide, de dónde sale el dato, cada cuánto se mira, cuándo se dispara una alerta y **qué se hace** cuando se dispara.

**Bases**
- Los umbrales de [plan.md](plan.md), [riesgos.md](riesgos.md) y [wbs.md](wbs.md) se mantienen. Los umbrales nuevos están marcados como SUPUESTO.
- **BAC** (presupuesto total) = 110,67 h, el total E de [wbs.md](wbs.md). **Capacidad** = 15 h/sem × 12 sem = 180 h. **Holgura** = 180 − 110,67 = 69,33 h.
- La hoja «Valor ganado» de `estimacion.xlsx` trae valores de ejemplo de la clase (BAC = 85 h, PV 43, EV 36, AC 46): no se usan. El BAC real es 110,67 h.
- El «costo» del proyecto se mide en horas, porque es un proyecto individual sin presupuesto en dinero (SUPUESTO).
- Revisión semanal el viernes (SUPUESTO: el día no está definido). Dueño de todas: Dayhanna Campos.
- Los valores actuales de EV, AC y de las pruebas están {PENDIENTE} hasta registrar el avance. No se inventan cifras.

## Resumen

| # | Métrica | Qué responde | Decisión que habilita |
|---|---|---|---|
| 1 | SPI | ¿Voy al ritmo del cronograma? | Recortar alcance o mantenerlo |
| 2 | CPI | ¿Las horas rinden lo estimado? | Re-estimar y decidir qué se mueve o se recorta |
| 3 | Flakiness | ¿Puedo confiar en un test rojo o verde? | Congelar tests nuevos y estabilizar |
| 4 | Cobertura de automatización | ¿Avanzo hacia los 60 casos automatizados? | Recortar casos manuales o alcance antes de E3 |

## 1. SPI · Índice de desempeño del cronograma

| Campo | Contenido |
|---|---|
| **Fórmula** | **SPI = EV / PV**. **EV** (valor ganado) = Σ (E de cada actividad de nivel 3 terminada), en horas. Regla 0/100: una actividad cuenta completa solo si está terminada (SUPUESTO, evita estimar «% de avance»). **PV** (valor planificado) = horas que el cronograma dice que debían estar hechas a la fecha de corte. |
| **Fuente** | EV: lista de actividades del WBS ([wbs.md](wbs.md)) marcadas como terminadas, el avance se registra en una lista de tareas dentro de cada issue de nivel 2 (#1 a #9), con una casilla por actividad de nivel 3 (26 casillas en total, ya creadas). Se marca solo al terminar la actividad. PV: cronograma de [wbs.md](wbs.md) (3 h/día laborable). |
| **Frecuencia** | Semanal (viernes). |
| **Umbral** | **Verde** SPI ≥ 0,9 (SUPUESTO). **Amarillo** 0,8 ≤ SPI < 0,9 (SUPUESTO). **Rojo** SPI < 0,8 en **dos** revisiones semanales seguidas (umbral de [plan.md](plan.md) y alerta de R1). |
| **Decisión que habilita** | **Verde:** seguir. **Amarillo:** reordenar usando las holguras del WBS (3.2 API con 25,67 h y 5.1 Agente IA con 27,33 h pueden esperar; 3.3 solo tiene 2,67 h). **Rojo:** replantear el alcance: mover las 17 h de 3.2 API a UI o recortarla, y comunicar el cambio. No se agregan pruebas nuevas hasta volver a ≥ 0,9. |

**Cálculo de PV al corte de hoy (01/12/2026):** desde el lunes 23/11 hay 7 días laborables (23, 24, 25, 26, 27, 30/11 y 01/12) y 3 h/día, así que **PV = 7 × 3 = 21 h** (SUPUESTO: sin feriados). Según el cronograma, a esa fecha deberían estar terminadas 1.1 (6,33 h) y 2.1 (5,17 h), con 2.2 (10,67 h) en curso: 6,33 + 5,17 = 11,50 h completas más 9,50 h del avance previsto de 2.2.

**EV hoy:** {PENDIENTE} (hay que marcar qué actividades están terminadas). **SPI hoy** = EV / 21 = {PENDIENTE}.

## 2. CPI · Índice de desempeño del costo

| Campo | Contenido |
|---|---|
| **Fórmula** | **CPI = EV / AC**, donde **AC** = horas realmente trabajadas hasta la fecha. Pronóstico: **EAC = BAC / CPI = 110,67 / CPI** (horas totales que costará el proyecto si el rendimiento no cambia). |
| **Fuente** | EV: igual que en el SPI. AC: registro diario de horas (hoja o archivo de tiempos, {PENDIENTE}: crearlo; sin él no hay CPI). |
| **Frecuencia** | Semanal (viernes), junto al SPI. Primera lectura confiable al cerrar la primera semana de ejecución (alerta de R2). |
| **Umbral** | Se traduce a horas con EAC = 110,67 / CPI: **Verde** EAC ≤ 150 h, es decir CPI ≥ 110,67 / 150 = **0,74**. **Amarillo** 150 < EAC ≤ 180 h, es decir 0,62 ≤ CPI < 0,74 (110,67 / 180 = 0,615). **Rojo** EAC > 180 h, es decir CPI < **0,62**: el proyecto ya no cabe en la capacidad. Los cortes de 150 y 180 h vienen de [riesgos.md](riesgos.md) (R2) y de la capacidad; que se llamen amarillo y rojo es SUPUESTO. Además, [plan.md](plan.md) pide recalcular EAC siempre que **CPI < 1**. |
| **Decisión que habilita** | **CPI < 1:** recalcular EAC y compararlo con 150 y 180 h. **Amarillo:** re-estimar O/M/P de lo que falta con datos reales de SCTR (R2) y revisar contra la holgura de 69,33 h. **Rojo:** recortar alcance. Primero 3.2 API y 3.3 Visual (25,33 h entre ambas), luego casos manuales. Si el CPI es > 1, la holgura sobrante puede cubrir el retrabajo o la validación del 30% (5.1.3). |

**Ejemplo de lectura (no es un dato real):** si el CPI fuera 0,80, EAC = 110,67 / 0,80 = 138,34 h, que está en verde y deja 180 − 138,34 = 41,66 h de holgura.

**AC hoy:** {PENDIENTE}. **CPI hoy** = EV / AC = {PENDIENTE}.

## 3. Flakiness · tasa de tests intermitentes

Ataca de frente el problema declarado: automatización inestable y fallos de renderizado (riesgo R3).

| Campo | Contenido |
|---|---|
| **Fórmula** | **Flakiness = tests con resultado inconsistente / tests automatizados**. Un test es inconsistente si en 3 ejecuciones consecutivas sobre el mismo código da resultados distintos, o si pasa solo tras un reintento. Con 60 tests, 1 test = 1,67%. |
| **Fuente** | Reporte de Playwright en GitHub Actions (estado «flaky» = pasó tras reintento), guardado como artefacto de cada ejecución. |
| **Frecuencia** | En cada ejecución de CI (se registra); revisión semanal sobre las últimas 3 corridas. |
| **Umbral** | **Verde** ≤ 2% (≤ 1 de 60, criterio de salida de [plan.md](plan.md)). **Rojo** > 2%. Reintentos limitados a 1 o 2 por test para que no escondan el problema (SUPUESTO). |
| **Decisión que habilita** | **Rojo:** congelar la creación de tests nuevos y corregir esperas y selectores antes de seguir (decisión de [plan.md](plan.md)). Los tests flaky se aíslan o se corrigen primero. **Verde:** se puede agregar tests y activar el quality gate en CI (4.1.2). |

**Valor actual:** {PENDIENTE} (aún no hay suite). Empieza a medirse con 3.1.1.

## 4. Cobertura de automatización

Responde a la meta de «aumentar la cobertura».

| Campo | Contenido |
|---|---|
| **Fórmula** | **Cobertura = casos automatizados y en verde en CI / total de casos**. Meta 60 / 100 = **60%**. Complemento: flujos críticos con al menos un caso automatizado, meta 3 de 3. Un caso cuenta solo si está revisado por una persona (control de R8) y se ejecuta en CI. |
| **Fuente** | Matriz de casos del diseño (2.2, ~100 casos con su prioridad) cruzada con el reporte de Playwright de CI. |
| **Frecuencia** | Semanal desde que empieza 3.1 (02/12). Corte formal en E3 (18/12). |
| **Umbral** | **Verde** en camino a 60%. **Rojo** < 50% a E3 (umbral de [plan.md](plan.md) y de R11). |
| **Decisión que habilita** | **Rojo a E3:** recortar alcance o reducir casos manuales, y automatizar primero los de mayor riesgo y repetición; no se agregan flujos nuevos (R14). **Verde:** mantener el orden previsto del WBS. |

**Valor actual:** {PENDIENTE} (los casos aún no están generados; 2.2.2 genera ~100).

## Métricas de vanidad descartadas

Se descartan porque suben sin que mejore la calidad ni la decisión. Ninguna de ellas hace cambiar de plan.

| Métrica descartada | Por qué es vanidad | Qué uso en su lugar |
|---|---|---|
| **Número total de tests o casos generados con IA** (por ejemplo «100 casos en pocas horas») | Mide volumen, no valor. La IA genera casos rápido, y R8 ya prevé que más del 20% se descarten o no verifiquen nada. Un número alto se ve bien aunque los casos sean repetidos o inútiles, y no dice qué decidir. | **Cobertura de automatización** (solo cuentan casos revisados y en verde en CI) y el **ahorro del 30%**, que se mide una vez en 5.1.3 contra una línea base. |
| **Tasa de éxito (pass rate) como único indicador** («95% de los tests pasan») | Un verde alto puede esconder tests que no verifican nada (R8) o que pasan por reintentos (R3). No distingue entre un fallo del producto y uno de la suite, y una corrida verde puede ser flaky. | **Flakiness**, que mide si el resultado es confiable. El pass rate ≥ 95% sigue como criterio de salida y quality gate de [plan.md](plan.md), pero no como métrica de seguimiento. |

## Qué queda fuera y por qué

- **Ahorro del 30% en diseño y mantenimiento (meta de la propuesta):** no se mide semanalmente. La línea base de horas sin IA está {PENDIENTE} en [plan.md](plan.md) y su validación está en 5.1.3 (4 h). Sin línea base no es una métrica con umbral.
- **DRE (≥ 90%):** se mantiene como criterio de salida de [plan.md](plan.md), pero solo se puede calcular al cierre, cuando se sabe cuántos defectos escaparon. No sirve para decidir semana a semana.
