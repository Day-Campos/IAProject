# One-page test plan · SCTR (Seguros, web Angular, usuario Comercial)

**Proyecto:** Implementación de una estrategia integral de aseguramiento de calidad basada en agentes de inteligencia artificial para los procesos de cotización y emisión de SCTR mediante pruebas funcionales, automatización y medición del rendimiento

| **Sección** | **Contenido** |
|---|---|
| **Alcance** | **Entra:** flujos críticos (1) cotización de pólizas, (2) emisión de pólizas, (3) consulta de pólizas, incluyendo la autenticación necesaria para acceder a ellos. Ámbito: 20 HU, ~100 casos (20 HU × 5 casos/HU). **No entra:** otros módulos de SCTR, pruebas de carga/performance (SUPUESTO: no se pidieron en la propuesta), datos reales de clientes, producción. |
| **Riesgos (15, ordenados por P×I)** | Ver [riesgos.md](riesgos.md) (probabilidad × impacto). Riesgos del problema declarado: inestabilidad de la automatización (tests intermitentes), fallos de renderizado en Angular y errores de autenticación detectados tarde. |
| **Enfoque** | Ver detalle abajo: niveles, qué se automatiza y qué queda manual. |
| **Ambientes y datos** | **Ambientes:** QA y Staging disponibles (según propuesta). URL QA: {PENDIENTE} · URL Staging: {PENDIENTE}. **Cuentas:** usuario con rol Comercial {PENDIENTE}, sin secretos en el repositorio (variables de GitHub Actions Secrets). **Datos:** solo sintéticos o anonimizados; generación: {PENDIENTE} (definir si por script, fixtures o API). |
| **Criterios** | Ver detalle abajo (entrada, salida, suspensión medibles). |
| **Roles y calendario** | **Dayhanna Campos** (individual, SUPUESTO): diseño de casos, automatización, CI, informe. **Capacidad:** 15 h/sem × 12 sem = 180 h. **Hitos:** E1 23/11 · E2 04/12 · E3 18/12 · E4 22/01 · Final 13/02/2027. |
| **Métricas** | Ver detalle abajo. |
| **Uso de IA** | Claude Code y GitHub Copilot (permitidos en la propuesta). Tareas: generación de casos de prueba, análisis de defectos, mantenimiento de scripts, validación de resultados. Controles: revisión humana de todo caso/script generado; sin datos reales ni secretos en prompts. Ver `politica-ia.md` (**{PENDIENTE}**: el archivo aún no existe). |

## Enfoque: qué se automatiza y qué queda manual

Stack: Playwright + TypeScript, ejecución en GitHub Actions.

| Nivel | Decisión | Detalle |
|---|---|---|
| Unit | No entra | Código de la app no es parte del alcance (SUPUESTO). |
| API | Automatizar si hay acceso | Validaciones de cotización/emisión/consulta. Acceso a la API de SCTR: {PENDIENTE}. Si no hay, se mueve su horas (17 h PERT) a UI. |
| UI (Playwright) | **Automatizar** | Ver tabla de casos. |
| Visual / renderizado | Automatizar parcial | Comparación de capturas en pantallas clave de los 3 flujos (ataca el problema de fallos de renderizado). Accesibilidad básica con herramienta automática. |
| Performance | No entra | Fuera de alcance. |

**Reparto de casos** (de `estimacion.xlsx`, hoja «Esfuerzo de pruebas»): 100 casos × 60% = **60 automatizados** y **40 manuales**.

| Se automatiza (60 casos) | Queda manual (40 casos) |
|---|---|
| Camino feliz y variantes frecuentes de cotización, emisión y consulta (repetitivos, base de la regresión). | Pruebas exploratorias de los 3 flujos. |
| Login/autenticación: acceso válido, credenciales inválidas, sesión expirada. | Casos de uso raro o de baja frecuencia (poca repetición, retorno bajo de automatizar). |
| Validaciones de campos y reglas de negocio con datos de entrada definidos. | Evaluación de usabilidad y legibilidad de resultados. |
| Smoke de ambiente (login + carga de cada flujo). | Casos con dependencia de sistemas externos no controlables en QA/Staging. |
| Verificación visual de pantallas clave. | Revisión de defectos nuevos antes de automatizar su regresión. |

Criterio de selección: se automatiza lo de alto riesgo (ver riesgos.md) y alta repetición; lo demás va manual (SUPUESTO: la lista concreta de casos se define en el diseño de casos).

**Esfuerzo (hoja «Esfuerzo de pruebas»):** diseño 100 × 10 min / 60 = 16,7 h · automatización 60 × 45 min / 60 = 45 h · ejecución manual 40 × 12 min × 1 ciclo / 60 = 8 h · subtotal 69,7 h · retrabajo 20% = 13,9 h · **total 83,6 h**. No incluye el re-test de la hoja «Defectos esperados» (10,8 h, con valores de ejemplo). Frente al PERT: diseño 16,7 h frente a 10,67 h (2.2) y automatización 45 h frente a 31,67 h (3.1); el WBS usa el PERT (ver [wbs.md](wbs.md)).

**Plan global (hoja «PERT proyecto»):** total esperado 110,7 h, σ = 7,7 h, rango 95%: 95,2 a 126,1 h. Capacidad 180 h, margen = 180 − 126,1 = 53,9 h. Nota: las actividades y valores O/M/P del PERT son los de ejemplo de clase y no están adaptados a SCTR; el margen se debe revisar al hacerlo.

## Criterios (medibles)

Todos los umbrales son SUPUESTO propuesto: confirmar o ajustar.

**Entrada** (para empezar a ejecutar)
- Ambiente QA accesible y smoke manual de login + 3 flujos sin errores bloqueantes: 3 de 3 flujos cargan.
- ≥ 1 cuenta sintética de rol Comercial operativa.
- Las 20 HU priorizadas con criterios de aceptación escritos.
- Datos de prueba 100% sintéticos o anonimizados (0 datos reales).
- Repositorio con Playwright y workflow de GitHub Actions ejecutándose en verde (1 ejecución vacía).

**Salida** (para dar por cerrado)
- Cobertura de flujos críticos: 3 de 3 con casos ejecutados.
- 100% de casos de prioridad alta ejecutados; ≥ 90% del total (≥ 90 de 100).
- ≥ 60 casos automatizados (60%).
- Tasa de éxito de la suite automatizada ≥ 95% en 3 ejecuciones consecutivas en CI.
- Tests intermitentes (flaky) ≤ 2% de la suite (≤ 1 de 60) medidos en esas 3 ejecuciones.
- 0 defectos críticos o altos abiertos; defectos medios con plan documentado.
- DRE ≥ 90% (referencia de la hoja «Defectos esperados»).

**Suspensión** (detener la ejecución)
- Smoke de ambiente falla (login o carga de algún flujo) → se suspende hasta restablecer.
- > 20% de los tests de una corrida fallan por causa de ambiente/datos, no del producto.
- Defecto bloqueante sin resolución en > 2 días hábiles.
- Se detecta un dato real de cliente o un secreto en el repositorio o en un prompt → se detiene de inmediato y se limpia.
- SPI < 0,8 en dos revisiones semanales seguidas → se replantea el alcance (no es suspensión técnica, es decisión de recorte).

## Métricas

| Métrica | Fórmula | Decisión asociada |
|---|---|---|
| Cobertura de automatización | casos automatizados / total de casos (meta 60 / 100 = 60%) | < 50% a E3 → recortar alcance o reducir casos manuales. |
| Tasa de éxito de la suite | tests aprobados / ejecutados (meta ≥ 95%) | < 95% → priorizar estabilizar antes de agregar tests. Es criterio de salida y quality gate; el seguimiento semanal de confiabilidad es la flakiness (ver [metricas.md](metricas.md)). |
| Flakiness | tests con resultado inconsistente / total automatizados (meta ≤ 2%) | > 2% → congelar nuevos tests y corregir esperas/selectores. |
| DRE | defectos hallados antes de producción / (hallados + escapados) (meta ≥ 90%) | < 90% → revisar cobertura de casos. |
| SPI y CPI | SPI = EV / PV · CPI = EV / AC | CPI < 1 → recalcular EAC = BAC / CPI y evaluar recorte contra los 180 h. SPI < 0,8 en dos revisiones semanales seguidas → replantear el alcance (SPI entre 0,8 y 0,9 = alerta; ver [metricas.md](metricas.md)). |
| Ahorro en diseño/mantenimiento | (horas de referencia − horas con IA) / horas de referencia (meta 30%, de la propuesta) | Horas de referencia: {PENDIENTE} (sin IA la hoja sugiere ~20 min/caso frente a 10 con IA, = 50%, SUPUESTO de ejemplo). |
