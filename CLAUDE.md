# Contexto del proyecto final (lo lee Claude en cada sesión)

## Caso

- Título del proyecto: Implementación de una estrategia integral de aseguramiento de calidad basada en agentes de inteligencia artificial para los procesos de cotización y emisión de SCTR mediante pruebas funcionales, automatización y medición del rendimiento
- Sistema bajo prueba: SCTR (área Seguros), aplicación web en Angular · usuarios: Comercial. Acceso a ambientes QA y Staging.
- Problema de calidad: automatización inestable, fallos de renderizado y detección tardía de errores funcionales y de autenticación. Meta: reducir 30% el tiempo de diseño y mantenimiento de pruebas y aumentar la cobertura.
- Flujos críticos: (1) cotización de pólizas, (2) emisión de pólizas, (3) consulta de pólizas.
- Modalidad: individual (SUPUESTO: la propuesta lista un solo alumno) · Integrantes: Dayhanna Campos
- IA permitida: Claude Code y GitHub Copilot

## Restricciones

- Horas por semana: 15 · Semanas hasta el 13/02/2027: 12 (según estimacion.xlsx) · Capacidad total: 15 × 12 = 180 h
- Hitos: E1 23/11 · E2 04/12 · E3 18/12 · E4 22/01 · Final 13/02
- Stack: Playwright + TypeScript, GitHub Actions
- Datos: solo sintéticos o anonimizados. Nunca datos reales de clientes ni secretos.

## Cómo quiero que trabajes

- Escribe en español, en Markdown, en la carpeta proyecto/.
- Muestra los cálculos. No inventes cifras: si te falta un dato, pregúntalo o márcalo como SUPUESTO.
- Antes de crear o cambiar un archivo, dime qué vas a hacer.
