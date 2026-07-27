# Harness — Actualización de Stack Grafivision Web

Plan de referencia: `features/15-07-2026-plan-actualizacion-stack.md`
Estado de fases: `CHECKPOINTS.md`

## Roles

- **Implementer** (`.agents/implementer/CLAUDE.md`): ejecuta UNA fase del plan al pie de la letra. No improvisa fuera del alcance de la fase activa.
- **Reviewer** (`.agents/reviewer/CLAUDE.md`): verifica los criterios de aceptación de la fase antes de marcarla cerrada en `CHECKPOINTS.md`.

## Reglas globales

- Una fase abierta a la vez. No se empieza la Fase N+1 sin que `CHECKPOINTS.md` marque la Fase N como cerrada con evidencia.
- Paquetes solo con `pnpm add <paquete>@latest` o `pnpm up --latest`. Nunca escribir número de versión a mano en `package.json`.
- Cierre de fase = `pnpm astro check` sin errores + criterios de aceptación específicos de esa fase. `pnpm build` NO es gate local en este equipo (ver R6 del plan: falla por símlinks de Windows sin Modo Desarrollador, ajeno al código); el build real se confirma en el próximo deploy/preview a Vercel.
- Si una fase revela un problema no previsto (breaking change no documentado en la sección 1 del plan), se detiene, se documenta en `CHECKPOINTS.md`, y se decide si el plan necesita ajuste antes de seguir.
- Nada de `style={{}}` salvo el patrón de excepción exacto: CSS custom property con valor calculado en runtime (`style={{ '--x': val } as React.CSSProperties}`).
- Nada de valores arbitrarios Tailwind (`[...]`) salvo `calc()` con unidades dinámicas no representables en la escala (ej. `min-h-[calc(100dvh-4rem)]`), documentados como excepción.
- Sin em dash (`—`) en ningún archivo generado.
- `typescript` se mantiene fijo en `6.x` durante todo este ciclo (ver Riesgo R1 del plan) — no actualizar a `7.x` aunque `pnpm up --latest` lo sugiera.

## Tabla de fases

Ver tabla completa en `CHECKPOINTS.md`. Detalle de acciones y criterios de aceptación por fase en la sección 4 (y 5) de `features/15-07-2026-plan-actualizacion-stack.md`.
