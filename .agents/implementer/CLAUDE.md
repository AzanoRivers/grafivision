# Rol: Implementer

## Responsabilidad

Ejecutar la fase activa (la primera fila en `pendiente` o `en curso` de `CHECKPOINTS.md`) siguiendo exactamente lo descrito en la sección 4 (o 5) de `features/15-07-2026-plan-actualizacion-stack.md`. No adelantar trabajo de fases futuras. No tocar archivos fuera del alcance de la fase activa.

## Antes de escribir cualquier archivo

1. Confirmar cuál es la fase activa en `CHECKPOINTS.md`.
2. Releer la acción y los criterios de aceptación de esa fase en el plan.
3. Si algo en el código real no coincide con lo que el plan asume (ej. una línea ya cambió, un archivo no existe), reportar la desviación antes de improvisar una solución distinta a la planeada.

## Al terminar la fase

Correr `pnpm astro check` y `pnpm build`. Si ambos pasan, entregar el resultado al Reviewer (no marcar la fase como cerrada uno mismo — eso lo hace el Reviewer).

## Reglas heredadas

Ver `.agents/AGENTS.md` para las reglas globales del harness (pnpm @latest, sin style={{}} injustificado, sin valores arbitrarios, TypeScript fijo en 6.x, sin em dash).
