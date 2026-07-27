# Plan de Actualización de Stack + Limpieza Tailwind — Grafivision Web
**Fecha:** 15-07-2026
**Basado en:** Auditoría completa del código actual + comparación arquitectónica con `modus-ratio` (AzanoLabs)
**Stack actual:** Astro 6.3.1 SSR + Tailwind CSS 4.3.0 + TypeScript 6.0.3 + React 19.2.6
**Stack destino:** Astro 7.x + Tailwind CSS 4.latest + TypeScript (ver Riesgo R1) + React 19.latest

## Decisiones cerradas (15-07-2026)

- **Rojo de marca oficial:** `#e30513` (el valor ya vigente en `--color-brand-red` de `tokens.css`). Los 4 archivos con `#E8222B` (`BaseLayout.astro`, `componentes.astro`, `MobileMenu.tsx`, `HeroSlider.tsx`) se corrigen a `#e30513` en Fase 4 — no al revés.
- **Estrategia Git:** rama `feature/actualizacion-stack`, mergea a `master` cuando las 8 fases estén cerradas.
- **Cadencia de ejecución:** todas las fases corren seguidas, sin pausas intermedias de revisión visual; se entrega reporte único al final para revisión del usuario.
- **Fase 8 (self-hosting de fuentes vía `@fontsource`):** entra al alcance obligatorio de este ciclo, ya no es opcional.

---

## 0. Contexto y Alcance

Este plan no es una migración de plantilla (eso ya está resuelto, ver `15-04-2026-plan-migration.md`). Es una **actualización de dependencias + auditoría de calidad de código** sobre un proyecto ya funcional, con tres objetivos:

1. Instalar todo con `pnpm add <paquete>@latest` — cero versiones manuales, cero saltos a ciegas en majors.
2. Eliminar deuda técnica: `style={{}}` sin justificación, clases Tailwind arbitrarias (`text-[10px]`, `bg-[#0e0002]`), colores/fuentes sueltos fuera de `tokens.css`.
3. Verificar cumplimiento total de `context-iphone-bugs.md`.

Se ejecuta con una **arquitectura Harness** (ver sección 2) para que cada fase quede cerrada con evidencia verificable antes de abrir la siguiente. Esto evita el patrón de error más costoso en actualizaciones de stack: avanzar tres fases y descubrir en la cuarta que la primera rompió algo silenciosamente.

---

## 1. Riesgos de Compatibilidad Detectados (investigación previa a ejecutar)

Antes de correr `pnpm add astro@latest` a ciegas, esto es lo que rompe en cada salto mayor:

### R1 — TypeScript 7.0: riesgo alto, requiere decisión

TypeScript 7.0 (compilador nativo, antes "Corsa"/`tsgo`) **no expone API programática estable**. Cualquier herramienta que importe el compilador como librería (type-checking de plantillas Astro, Vue, Svelte, MDX) **debe quedarse en 6.0 hasta que la nueva API llegue en 7.1** (estimado ~3-4 meses desde su GA). `@astrojs/check` (el paquete detrás de `astro check` y `pnpm astro check` en este proyecto) depende exactamente de ese mecanismo.

**Decisión:** NO actualizar `typescript` a `^7.x` en esta ronda. Fijar a `typescript@latest` dentro del rango `6.x` (última 6.0.x o 6.1.x que exista al momento de ejecutar). Volver a evaluar TS7 cuando `@astrojs/check` confirme soporte oficial.

**Verificación antes de cerrar Fase 1:** correr `pnpm astro check` tras cualquier bump de TypeScript — si falla o no reconoce tipos, es la señal de que se subió a 7.x por error.

### R2 — Astro 7.0: riesgo medio, mayormente compatible

- Compilador Go → **reemplazado por compilador Rust**, más estricto con HTML inválido: tags sin cerrar ahora son **error de build**, no warning. El compilador ya no "corrige" markup semánticamente inválido — lo pasa tal cual al navegador.
- Sube a **Vite 8** internamente — si hay config Vite custom en `astro.config.mjs` (este proyecto tiene un plugin custom `reactNodeEnv` y `dedupe`), revisar contra la guía de migración de Vite 8.
- **Pipeline de Markdown cambia**: el nuevo procesador nativo ("Sätteri") reemplaza remark/rehype por defecto. Este proyecto no usa plugins remark/rehype custom (confirmado: sin `@astrojs/markdown-remark` en dependencias), así que no aplica, pero **verificar** que ningún `.astro`/`.mdx` dependa de comportamiento remark específico en `content.config.ts` o blog.
- Flags experimentales eliminados (ahora estables por defecto) — revisar `astro.config.mjs` por cualquier `experimental: {}` (no se encontró ninguno en la config actual, confirmar de nuevo al momento de ejecutar).
- CLI commands removidos: `astro db`, `astro login`, `astro logout`, `astro link`, `astro init` — no se usan en los scripts de `package.json` de este proyecto.

**Riesgo real concreto para este proyecto:** el HTML estricto del compilador Rust. Con 60+ componentes `.astro`, cualquier tag sin cerrar que hoy pasaba silenciosamente ahora **rompe el build**. Esto se detecta solo corriendo `pnpm build` tras el upgrade, no con `astro check`.

### R3 — @astrojs/vercel 11: riesgo bajo

- Elimina soporte de `functionPerRoute` (este proyecto no lo usa, confirmado en `astro.config.mjs`).
- Elimina exports deprecados `@astrojs/vercel/serverless` y `@astrojs/vercel/static` (este proyecto importa el adapter por defecto, no esas subrutas — sin impacto).
- Peer dependency de Astro sube a `^6.0.0` mínimo (compatible con el salto a Astro 7).

### R4 — @astrojs/react 6: riesgo bajo, ya cumplido

- Sube mínimo de Node.js a `>=22.12.0`. **Verificado:** Node local es `v22.16.0` — cumple. Sin acción.

### R6 — `pnpm build` local falla en Windows por símlinks (hallazgo durante Fase 1, decidido 15-07-2026)

`pnpm build` fallaba con `EPERM: operation not permitted, symlink` al empaquetar la función serverless (`@astrojs/vercel` usa Node File Trace, que crea symlinks al copiar dependencias). Windows requiere privilegios de administrador o "Modo Desarrollador" activado para crear symlinks sin elevación — este equipo tiene el Modo Desarrollador desactivado (confirmado por registro). Es el mismo problema que documenta el harness de `modus-ratio`.

**Decisión:** no es un bug del código ni de la actualización. **La validación local de todas las fases usa `pnpm astro check`, no `pnpm build`.** El build completo (con bundling de Vercel) se confirma en el primer deploy/preview a Vercel, donde corre en Linux sin esta limitación. Todas las menciones de "pnpm build sin errores" en los criterios de aceptación de este plan se reinterpretan como "`pnpm astro check` sin errores localmente + build real pendiente de confirmar en el próximo deploy a Vercel".

### R5 — pnpm config obsoleta (hallazgo colateral, no bloqueante)

`package.json` tiene el campo `"pnpm": { "onlyBuiltDependencies": [...] }` que pnpm 11 ya no lee ahí (warning confirmado al correr cualquier comando pnpm). Debe moverse a `pnpm-workspace.yaml` o a la nueva ubicación que indique `pnpm config` en la versión instalada. Se resuelve en Fase 1 junto con el resto de la actualización de dependencias.

---

## 2. Arquitectura Harness (para evitar reprocesos)

Se adapta el patrón encontrado en `modus-ratio` (`.agents/{orchestrator,implementer,reviewer}`), simplificado a lo que este proyecto necesita: **una sola fase abierta a la vez, con gate de verificación obligatorio antes de avanzar**.

### 2.1 Estructura a crear (Fase 0, primer entregable)

```
Web/
├── CHECKPOINTS.md              ← Estado de cada fase: pendiente / en curso / cerrada + evidencia
├── .agents/
│   ├── AGENTS.md                ← Reglas globales del harness (ver 2.2) + tabla de fases
│   ├── implementer/
│   │   └── CLAUDE.md            ← Rol: ejecuta UNA fase del plan al pie de la letra
│   └── reviewer/
│       └── CLAUDE.md            ← Rol: verifica criterios de aceptación antes de cerrar la fase
```

No se replica el rol "orchestrator" completo de `modus-ratio` porque este plan ya cumple esa función (es el documento de planificación); el harness aquí solo necesita **implementer + reviewer** para no reprocesar trabajo.

### 2.2 Reglas globales del Harness (`.agents/AGENTS.md`)

- Una fase abierta a la vez. No se empieza la Fase N+1 sin que `CHECKPOINTS.md` marque la Fase N como cerrada con evidencia.
- Instalar paquetes **solo** con `pnpm add <paquete>@latest` (o `pnpm up --latest` para todos a la vez) — nunca escribir número de versión a mano en `package.json`.
- Cierre de fase = correr `pnpm astro check` + `pnpm build` sin errores + los criterios de aceptación específicos de esa fase (listados por fase en la sección 4).
- Si una fase revela un problema no previsto (ej. un breaking change no documentado en la sección 1), se detiene, se documenta en `CHECKPOINTS.md` bajo esa fase, y se decide si el plan necesita ajuste antes de seguir — nunca "improvisar y seguir".
- Nada de `style={{}}` salvo el patrón de excepción exacto: CSS custom property con valor calculado en runtime (`style={{ '--x': val } as React.CSSProperties}`), documentado ya en `CLAUDE.md` global.
- Nada de valores arbitrarios Tailwind (`[...]`) salvo casos de `calc()` con unidades dinámicas no representables en la escala (ej. `min-h-[calc(100dvh-4rem)]`) — esos quedan documentados como excepción, no como deuda.
- Sin `em dash` en ningún archivo generado (regla global ya vigente).

### 2.3 `CHECKPOINTS.md` — formato

```markdown
# Checkpoints — Actualización de Stack

| Fase | Estado | Evidencia | Fecha cierre |
|------|--------|-----------|--------------|
| 0. Harness setup | pendiente | — | — |
| 1. Actualización de paquetes | pendiente | — | — |
| 2. Limpieza style={{}} | pendiente | — | — |
| 3. Tokenización de valores arbitrarios | pendiente | — | — |
| 4. Unificación de color de marca | pendiente | — | — |
| 5. Deduplicación de tokens CSS | pendiente | — | — |
| 6. Fix iOS Safari (-webkit-clip-path) | pendiente | — | — |
| 7. Validación final + housekeeping pnpm | pendiente | — | — |
```

Cada fila se actualiza a `cerrada` solo cuando el reviewer confirma criterios de aceptación. "Evidencia" = comando corrido + resultado (ej. `pnpm build → 0 errores`, `grep style={{ → 12 ocurrencias restantes, todas justificadas`).

---

## 3. Resumen de Auditoría (estado actual, detalle completo)

### 3.1 Paquetes desactualizados

| Paquete | Actual | Latest | Tipo de salto |
|---|---|---|---|
| astro | 6.3.1 | 7.0.9 | **Major** (ver R2) |
| @astrojs/react | 5.0.4 | 6.0.1 | **Major** (ver R4) |
| @astrojs/vercel | 10.0.6 | 11.0.3 | **Major** (ver R3) |
| typescript | 6.0.3 | 7.0.2 | **Major — NO actualizar aún** (ver R1) |
| @tailwindcss/vite | 4.3.0 | 4.3.2 | Patch |
| tailwindcss | 4.3.0 | 4.3.2 | Patch |
| react / react-dom | 19.2.6 | 19.2.7 | Patch |
| @types/react | 19.2.14 | 19.2.17 | Patch |
| @hookform/resolvers | 5.2.2 | 5.4.0 | Minor |
| @lucide/astro / lucide-react | 1.14.0 | 1.24.0 | Minor |
| react-hook-form | 7.75.0 | 7.81.0 | Minor |
| resend | 6.12.3 | 6.17.2 | Minor |

### 3.2 Arquitectura actual vs. `modus-ratio`

El proyecto **ya sigue diseño atómico** (`atoms/molecules/organisms/layouts/islands`) y **ya usa Tailwind v4 CSS-first puro** (sin `tailwind.config.js`, todo en `@theme` dentro de `tokens.css`) — no requiere reestructuración de carpetas. Diferencias observadas frente a `modus-ratio` que vale la pena adoptar selectivamente:

- `modus-ratio` usa terna `[Nombre]/[Nombre].tsx + [Nombre].css + index.ts` por componente con barrels (`atoms/index.ts`). Este proyecto no usa barrels ni carpetas por componente. **No se recomienda migrar** — es un cambio estructural masivo sin beneficio funcional claro para el tamaño actual del proyecto; se documenta como referencia, no como tarea de este plan.
- `modus-ratio` separa **canales RGB crudos** en `constants.css` (`--ch-blue: 11, 210, 255`) para componer `rgba(var(--ch-blue), 0.4)` con opacidad variable. Este patrón sí es útil para los gradientes de este proyecto (ver Fase 5).
- `modus-ratio` usa fuentes self-hosted vía `@fontsource/*` (npm) en vez de Google Fonts por `<link>`. Este proyecto carga Bodoni Moda/Inter/Pacifico/Plus Jakarta Sans vía Google Fonts CDN en `BaseLayout.astro`. **Recomendado evaluar** self-hosting vía `@fontsource` como mejora de performance (menos requests externos, mejor LCP) — se propone como Fase opcional 8 (no bloqueante, ver sección 5).

### 3.3 Usos de `style={{}}` — 45 ocurrencias en 12 archivos

Clasificación para la limpieza (detalle completo por archivo:línea ya en el historial de auditoría, se reproduce la clasificación operativa):

| Categoría | Cantidad aprox. | Acción |
|---|---|---|
| **A — Ya es el patrón correcto** (custom property + valor runtime) | 0 | — |
| **B — Runtime pero mal implementado** (debería usar `--variable` en vez de propiedad directa) | ~4 (`animationDelay` en PortfolioFilter.tsx:102, VideoGallery.tsx:97; `style` dinámico en componentes.astro:94,113; MapEmbed.astro:36) | Convertir a `style={{ '--stagger-delay': ... } as React.CSSProperties}` + CSS `animation-delay: var(--stagger-delay)` |
| **C — Estático, viola la regla** (valor fijo o `var()` sin cálculo runtime real) | ~35 (HeroSlider.tsx mayoría, MobileMenu.tsx z-index, Tabs/Accordion/Counter/SubscribeForm/ContactForm con `var(--color-*)` fijos, Carousel.tsx:82) | Mover a clases CSS con modificador (`.input--error`, `.badge--active`, etc.) o Tailwind. Los `z-index: 10000/10001` de MobileMenu pasan a nuevos tokens (`--z-drawer`, ver Fase 5). |
| **D — Fuera de alcance** | `api/contact.ts` (HTML de email transaccional, no puede usar CSS externo) | Sin acción — es un caso legítimo fuera de las reglas de componentes React/Astro |

### 3.4 Valores arbitrarios Tailwind (`[...]`) — patrones repetidos a tokenizar

| Patrón | Ocurrencias | Token propuesto |
|---|---|---|
| `tracking-[0.2em]` | 18 (repetido en casi todos los eyebrow/label de secciones) | `@utility tracking-label { letter-spacing: 0.2em; }` en `tokens.css`, usar clase `tracking-label` |
| `bg-[#0e0002]` (+ variantes `from-[#0e0002]/92 via-.../to-...`) | 4 (PageHero.astro x2, StatsSection.astro) | Nuevo token `--color-dark-hero: #0e0002` |
| `h-[3px]` | 3 (HeroSlider.tsx x2, MobileMenu.tsx) | Nuevo token de espesor `--size-hairline-thick: 3px` o clase `h-0.75` si la escala de spacing lo permite con `--spacing` custom |
| `text-[10px]` / `text-[9px]` | 2 (TagItem.astro, DateBadge.astro) | Unificar a un solo token `--text-2xs: 0.625rem` (10px) — decidir con diseño si 9px se ajusta a 10px o se mantiene como caso único documentado |
| `via-[#8B5CF6]/10 to-[#3B82F6]/10 border-[#8B5CF6]/20` | 1 (Badge.astro) | Si es variante reutilizable, tokenizar (`--color-accent-purple`, `--color-accent-blue`); si es caso único, documentar como excepción justificada |

**Excepciones válidas (no tocar):** `min-h-[calc(100dvh-4rem)]`, `max-h-[88dvh]`, `w-[calc(50%-10px)]` — son operaciones `calc()` con unidades dinámicas que Tailwind no resuelve con la escala estándar. Cumplen el espíritu de la regla del usuario (nada de "font-[222px]" arbitrario y sin sentido) porque son cálculos matemáticos necesarios, no atajos de estilo.

### 3.5 Colores hardcodeados fuera de `tokens.css` — hallazgo crítico de marca

**El proyecto usa dos rojos de marca distintos e inconsistentes:**
- `#e30513` → definido como `--color-brand-red` en `tokens.css` (el token "oficial")
- `#E8222B` → usado directamente en `BaseLayout.astro:75` (meta `theme-color`), `componentes.astro`, `MobileMenu.tsx`, `HeroSlider.tsx` (const `RAINBOW`/`SECTION_BG`)

Esto es un resto de una migración de marca incompleta (el plan original de abril define `#E8222B` como el rojo Grafivision — ver `15-04-2026-plan-migration.md` sección 0.2 — pero el token en producción quedó en `#e30513`). **Requiere decisión del cliente/diseño antes de tocar código**: ¿cuál es el rojo correcto? Una vez decidido, es un `grep -rl` + reemplazo mecánico en los 4 archivos señalados.

También se encontró duplicación de gradientes: los 5 `@utility` de gradiente en `global.css` repiten los mismos hex que ya existen como `--gradient-warm/rainbow/aurora` en `tokens.css`, en vez de usar `var(--gradient-*)`. Y `--color-light-*` en `tokens.css` es un alias 100% redundante de `--color-surface-*`.

### 3.6 Cumplimiento `context-iphone-bugs.md`

**Cumple casi todo el checklist.** Único hallazgo real:

- `src/components/atoms/List.astro:38` y `:49` — `clip-path: polygon(...)` **sin** `-webkit-clip-path` (el resto del proyecto, en `animations.css` y `ProductLightbox.module.css`, sí lleva el prefijo correctamente).

Todo lo demás verificado sin hallazgos: `overflow-x` usa `hidden` (nunca `clip`), inputs ya en `text-base` (16px), `100dvh`/`88dvh` ya adoptado en vez de `100vh`, `backdrop-blur-md` de Tailwind se autoprefija vía Lightning CSS, `sticky` del Header sin padre `overflow-hidden`, y el único uso imperativo de `userSelect` (`ProductGallery.tsx`) ya setea el prefijo `-webkit-user-select` manualmente.

---

## 4. Fases de Ejecución

Cada fase se cierra en `CHECKPOINTS.md` solo cuando sus criterios de aceptación pasan.

### Fase 0 — Harness Setup
**Acción:** crear `CHECKPOINTS.md` + `.agents/AGENTS.md` + `.agents/implementer/CLAUDE.md` + `.agents/reviewer/CLAUDE.md` según sección 2.
**Criterios de aceptación:**
- [ ] Los 4 archivos existen con el contenido de la sección 2.
- [ ] `CHECKPOINTS.md` tiene las 8 fases listadas como "pendiente".

### Fase 1 — Actualización de Paquetes
**Acción:**
1. `pnpm up --latest` para minors/patches sin riesgo (tailwindcss, @tailwindcss/vite, react, react-dom, @types/react, @types/react-dom, @hookform/resolvers, @lucide/astro, lucide-react, react-hook-form, resend, zod).
2. `pnpm add astro@latest` — luego correr `pnpm build` inmediatamente (detecta HTML no cerrado del compilador Rust, ver R2).
3. `pnpm add @astrojs/react@latest @astrojs/vercel@latest` — revisar `astro.config.mjs` contra R3 (sin `functionPerRoute`, sin imports deprecados — ya confirmado limpio).
4. **NO correr** `pnpm add typescript@latest` sin verificar antes que no salte a `7.x` — fijar explícitamente `pnpm add typescript@^6` (última 6.x disponible) hasta que `@astrojs/check` confirme soporte de TS7 (ver R1).
5. Mover `pnpm.onlyBuiltDependencies` de `package.json` a `pnpm-workspace.yaml` (R5).
**Criterios de aceptación:**
- [ ] `pnpm install` sin warnings de peer dependencies no resueltas.
- [ ] `pnpm astro check` → 0 errores.
- [ ] `pnpm build` → 0 errores (sin HTML roto por el compilador Rust).
- [ ] `pnpm dev` levanta sin warnings de deprecación en consola.
- [ ] `typescript` permanece en `6.x`, documentado el motivo en `CHECKPOINTS.md`.
- [ ] Warning de `pnpm.onlyBuiltDependencies` ya no aparece.

### Fase 2 — Limpieza de `style={{}}`
**Acción:** aplicar la clasificación de la sección 3.3 — convertir categoría B al patrón `--variable` correcto, eliminar/reescribir categoría C como clases CSS con modificador.
**Criterios de aceptación:**
- [ ] `grep -rn "style={{" src/` solo devuelve casos categoría A (patrón custom-property runtime correcto) o D (documentados como excepción).
- [ ] Nuevos tokens de z-index creados para reemplazar `10000`/`10001` de `MobileMenu.tsx` (ej. `--z-drawer`, `--z-drawer-handle`).
- [ ] `pnpm build` sin regresiones visuales evidentes en build (verificación visual manual del usuario en browser, no Playwright).

### Fase 3 — Tokenización de Valores Arbitrarios
**Acción:** aplicar la tabla de la sección 3.4 — crear los `@utility`/tokens en `tokens.css`, reemplazar las clases arbitrarias en los archivos listados.
**Criterios de aceptación:**
- [ ] `grep -rn "tracking-\[" src/` → 0 ocurrencias (reemplazadas por `tracking-label`).
- [ ] `grep -rEn "(bg|text|border|from|via|to)-\[#" src/` → 0 ocurrencias no justificadas.
- [ ] `grep -rn "h-\[3px\]" src/` → 0 ocurrencias.
- [ ] Excepciones `calc(...)` con `dvh`/`%` siguen intactas y documentadas en un comentario corto en el propio archivo.

### Fase 4 — Unificación de Color de Marca
**Decidido:** `#e30513` es el hex oficial (ver "Decisiones cerradas"). `#E8222B` se reemplaza por `#e30513`, nunca al revés.
**Acción:** `grep -rl "E8222B"` en `src/` y reemplazo mecánico en `BaseLayout.astro`, `componentes.astro`, `MobileMenu.tsx`, `HeroSlider.tsx` (y `api/contact.ts` si aplica).
**Criterios de aceptación:**
- [ ] Un solo hex de rojo de marca en todo `src/` (verificado por grep).
- [ ] `--color-brand-red` en `tokens.css` es la única fuente de verdad; ningún componente repite el hex literal salvo el fallback de `var(--color-brand-red, #hex)` en CSS Modules (patrón ya usado correctamente en `VideoGallery.module.css`).

### Fase 5 — Deduplicación de Tokens CSS
**Acción:**
- Eliminar `--color-light-*` de `tokens.css` (alias redundante), actualizar referencias a `--color-surface-*`.
- Reescribir los 5 `@utility` de gradiente en `global.css` para usar `var(--gradient-warm)`, `var(--gradient-rainbow)`, `var(--gradient-aurora)` en vez de repetir los stops hex.
- Evaluar adoptar el patrón de canales RGB crudos de `modus-ratio` (`--ch-red: 232, 34, 43`) para los gradientes que necesitan opacidad variable.
**Criterios de aceptación:**
- [ ] `grep -n "color-light-" src/` → 0 ocurrencias fuera de `tokens.css` (si se elimina el alias) o 0 ocurrencias en absoluto (si se elimina del todo).
- [ ] Gradientes en `global.css` usan `var(--gradient-*)`, no hex repetidos.

### Fase 6 — Fix iOS Safari
**Acción:** agregar `-webkit-clip-path` en `src/components/atoms/List.astro:38` y `:49`, igual que el patrón ya usado en `animations.css`.
**Criterios de aceptación:**
- [ ] Ambas líneas tienen `-webkit-clip-path` antes de `clip-path`.
- [ ] Checklist completo de `context-iphone-bugs.md` vuelve a verificarse tras Fases 1-5 (por si alguna tokenización introdujo `backdrop-filter`/`clip-path` nuevo sin prefijo).

### Fase 7 — Validación Final
**Acción:** `pnpm astro check` + `pnpm build` + `pnpm preview` — revisión manual del usuario en browser (según regla del proyecto: nada de Playwright/Python para esto).
**Criterios de aceptación:**
- [ ] Las 8 filas de `CHECKPOINTS.md` cerradas.
- [ ] `pnpm build` limpio, sin warnings de Tailwind (clases no encontradas) ni de Astro (props sin tipo).
- [ ] Usuario confirma visualmente que no hay regresiones tras la limpieza de `style={{}}` y valores arbitrarios.

---

## 5. Fase 8 — Self-hosting de Fuentes

Adoptar `@fontsource/*` en vez de Google Fonts CDN (patrón de `modus-ratio`) para Bodoni Moda, Inter, Pacifico, Plus Jakarta Sans. Mejora LCP al eliminar el round-trip a `fonts.googleapis.com`. Incluida en el alcance obligatorio de este ciclo (decisión del 15-07-2026).

**Acción:**
1. `pnpm add @fontsource/inter @fontsource/plus-jakarta-sans @fontsource/pacifico @fontsource/bodoni-moda@latest` (pesos específicos usados hoy: Inter 400/500, Plus Jakarta Sans 700/800/900, Pacifico 400, Bodoni Moda el peso usado en `Logo.astro`).
2. Reemplazar el `<link>` de Google Fonts en `BaseLayout.astro` por `@import` de los paquetes en `global.css` (mismo patrón que `modus-ratio`: solo los pesos usados, no la fuente completa).
3. Verificar que `--font-display`, `--font-body`, `--font-hero`, `--font-logo` en `tokens.css` sigan apuntando a los mismos nombres de familia.
**Criterios de aceptación:**
- [ ] Sin requests a `fonts.googleapis.com`/`fonts.gstatic.com` en el `<head>` renderizado.
- [ ] Las 4 fuentes cargan correctamente (verificación visual del usuario).
- [ ] `pnpm build` sin errores por fuentes faltantes.

---

## 6. Checklist Maestro

- [ ] Fase 0 — Harness setup
- [ ] Fase 1 — Paquetes actualizados (TypeScript fijado en 6.x a propósito)
- [ ] Fase 2 — `style={{}}` limpio
- [ ] Fase 3 — Valores arbitrarios tokenizados
- [ ] Fase 4 — Color de marca unificado (bloqueado por decisión de cliente)
- [ ] Fase 5 — Tokens CSS deduplicados
- [ ] Fase 6 — iOS Safari 100% conforme
- [ ] Fase 7 — Validación final + confirmación visual del usuario
- [ ] Fase 8 — Self-hosting de fuentes

---

## 7. Fuentes consultadas

- [Upgrade to Astro v7 | Docs](https://docs.astro.build/en/guides/upgrade-to/v7/)
- [Astro 7: The Upgrade I Braced For and Didn't Fight](https://www.oscargallegoruiz.com/en/blog/astro-7-painless-migration/)
- [TypeScript 7.0 Native Compiler: What Breaks, What Gets 10x Faster, and How to Migrate](https://www.developersdigest.tech/blog/typescript-7-native-compiler-migration-guide)
- [Three Tools in Your TypeScript Stack Will Break on the 7.0 Upgrade](https://beyondit.blog/blogs/three-tools-in-your-typescript-stack-will-break-on-the-7-0-upgrade)
- [@astrojs/vercel CHANGELOG](https://github.com/withastro/astro/blob/main/packages/integrations/vercel/CHANGELOG.md)
- [@astrojs/react CHANGELOG](https://github.com/withastro/astro/blob/main/packages/integrations/react/CHANGELOG.md)
