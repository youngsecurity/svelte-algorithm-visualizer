# Plan: Migrate Algorithm Visualizer to Svelte 5 + TypeScript

This document is the migration plan for porting the current **Next.js 15 (App Router) + React 18 + JavaScript** app to **SvelteKit + Svelte 5 (runes) + TypeScript**, while keeping the static-export deployment to GitHub Pages and preserving every visualizer's behavior.

---

## 1. Goals & non-goals

### Goals
- Replace React/Next with Svelte 5 + SvelteKit, end-to-end.
- Adopt TypeScript across the entire codebase (`.svelte` + `.ts`).
- Keep the existing **visualizer behavior, look, and routes** identical (`/pathfinder`, `/sorting`, etc.).
- Continue shipping a **static SPA** deployable to GitHub Pages under `/AlgorithmVisualizer`.
- Preserve the shadcn-style design system (Tailwind + CSS variables + Radix primitives) by switching to its first-class Svelte port.

### Non-goals
- Redesigning UI, refactoring algorithms, or fixing pre-existing bugs (track those separately in `REFACTOR.md`).
- Server-side rendering or any backend.
- Adding new visualizers during the migration.
- Migrating `/15-puzzle` if `react-flip-move` is dropped in lockstep — it's already excluded from the home `AlgorithmCards`. See §6.

---

## 2. Current architecture (what we're replacing)

| Concern | Today (Next.js + React) | Tomorrow (SvelteKit + Svelte 5) |
|---|---|---|
| Framework | Next.js 15 App Router, `output: 'export'` | SvelteKit + `@sveltejs/adapter-static` |
| Language | JavaScript (`.js` / `.jsx`) | TypeScript (`.ts` / `.svelte` with `<script lang="ts">`) |
| Reactivity | `useState` / `useRef` / `useEffect` | Svelte 5 runes (`$state`, `$derived`, `$effect`) |
| Routing | App Router (`src/app/<seg>/page.jsx`) | SvelteKit (`src/routes/<seg>/+page.svelte`) |
| Routing API | `next/link`, `next/image` | `<a>` (SvelteKit client router) + `<img>` |
| UI primitives | `@radix-ui/react-*` (shadcn) | `bits-ui` via `shadcn-svelte` |
| Styling | Tailwind v3 + CSS variables | Same (Tailwind v3 + `tailwind-variants`) |
| Icons | `lucide-react` | `@lucide/svelte` |
| List animation | `react-flip-move` | Svelte's built-in `animate:flip` |
| Base path | `next.config.mjs` `basePath: '/AlgorithmVisualizer'` | `svelte.config.js` `kit.paths.base: '/AlgorithmVisualizer'` |
| Static deploy | Next static export → GH Pages | `adapter-static` → GH Pages |

### Source inventory (what gets migrated)

- 10 visualizer routes under `src/app/*/page.jsx` (≈ 5,000 LOC total across pages + per-route components).
- Shared layout: `src/app/layout.js`, `page.js`, `about/page.jsx`, `components/{navbar,hero,footer,algorithm-cards}.jsx`.
- shadcn UI wrappers: `src/components/ui/{button,card,input,select,slider,switch}.jsx`.
- Custom form wrappers: `src/components/custom-{input,select,slider,toggle}.jsx`.
- Algorithm logic (pure, no React): `src/lib/algorithms/*.js` and `src/lib/helpers/array_helpers.js` — these port to `.ts` with **only type annotations added**, no behavior change.

---

## 3. Target stack & dependencies

### Add
- `svelte@^5`, `@sveltejs/kit`, `@sveltejs/adapter-static`, `@sveltejs/vite-plugin-svelte`
- `vite`, `typescript`, `tslib`, `@types/node`, `svelte-check`
- `tailwindcss@^3`, `postcss`, `autoprefixer` (keep current versions where compatible)
- `tailwind-variants` (replaces `class-variance-authority` — idiomatic for Svelte)
- `clsx`, `tailwind-merge` (already used by `lib/utils`)
- `bits-ui` (Radix equivalent for Svelte; backs `shadcn-svelte`)
- `@lucide/svelte` (icons)
- `eslint`, `eslint-plugin-svelte`, `svelte-eslint-parser`, `@typescript-eslint/*`, `prettier`, `prettier-plugin-svelte`

### Remove
- `next`, `eslint-config-next`, `@radix-ui/*`, `lucide-react`
- `react`, `react-dom`, `react-flip-move`, `react-github-btn`, `react-mt-svg-lines`
- `react-router`, `react-router-dom` (already unused — see `REFACTOR.md` §6)
- `fontsource-roboto`, `query-string`, `web-vitals`, `bootstrap`, `lodash` (used only in `/15-puzzle`, which gets dropped or rewritten without `lodash.times`)
- `class-variance-authority` (replaced by `tailwind-variants`)
- `gh-pages` (replaced by GitHub Actions workflow)

### Keep
- `tailwindcss` config (the shadcn CSS variables and `tailwindcss-animate` work as-is)
- `src/lib/algorithms/*` logic — file-rename + add types only

---

## 4. Reactivity translation cheatsheet

The current code leans heavily on a "ref-mirrors-state to avoid stale closures in async loops" pattern (`speedRef`, `isRunningRef`, `numberRef`, etc.). Svelte 5's `$state` is read **live** every time inside async functions, so these refs collapse to a single rune.

| React pattern | Svelte 5 equivalent |
|---|---|
| `const [x, setX] = useState(0)` | `let x = $state(0)` |
| `setX(v)` | `x = v` |
| `setGrid(g => g.map(...))` | `grid = grid.map(...)` — or mutate directly (proxy) |
| `const xRef = useRef(x); useEffect(() => { xRef.current = x; }, [x])` then `xRef.current` inside async loop | Just read `x` directly — runes are live |
| `useEffect(() => { ... }, [])` | `onMount(() => { ... })` |
| `useEffect(() => { ... }, [dep])` | `$effect(() => { ...dep... })` |
| `useMemo(() => f(x), [x])` | `const y = $derived(f(x))` |
| `useCallback(fn, [deps])` | Inline function (Svelte doesn't need stable references) |
| Forwarded refs (`forwardRef`) | `bind:this={element}` on the consumer side |
| `<Comp {...props}>` | `<Comp {...props} />` (spread works the same) |
| Children as `{children}` | `{@render children?.()}` with `Snippet` props |
| `onClick={handler}` | `onclick={handler}` (Svelte 5 uses lowercase native event names) |
| `className="..."` | `class="..."` |
| Conditional `cond && <X />` | `{#if cond}<X />{/if}` |
| `.map(x => <X />)` | `{#each items as item (key)}<X />{/each}` |
| Controlled input `value={v} onChange={...}` | `bind:value={v}` |
| `react-flip-move` reordering | `{#each items as item (item.id)}<div animate:flip>...</div>{/each}` |

**Async animation loops** (the dominant pattern in pathfinder, sorting, n-queen, prime-numbers, recursion-tree, convex-hull, turing-machine) get simpler: keep the `async` function, read state directly, assign to trigger re-render. No `requestAnimationFrame` rewrites needed.

---

## 5. Target file layout

```
src/
├── app.html                            # was: src/app/layout.js
├── app.css                             # was: src/app/globals.css
├── app.d.ts                            # SvelteKit ambient types
├── lib/
│   ├── algorithms/                     # .ts ports, behavior unchanged
│   │   ├── Astar.ts, bfs.ts, dijkstra.ts, grahamScan.ts,
│   │   ├── heapSort.ts, mergeSort.ts, prime.ts, quickSort.ts,
│   │   ├── quickSortRecursive.ts, randomMaze.ts, recursiveMaze.ts,
│   │   ├── sortingAlgorithms.ts, turing.ts, 15puzzle.ts (optional)
│   ├── types.ts                        # GridNode, Rect, Cell, TreeNode, etc.
│   ├── utils.ts                        # cn(...) helper
│   ├── components/
│   │   ├── ui/                         # shadcn-svelte components
│   │   │   ├── Button.svelte
│   │   │   ├── Card.svelte
│   │   │   ├── Input.svelte
│   │   │   ├── Select.svelte           # wraps bits-ui Select
│   │   │   ├── Slider.svelte           # wraps bits-ui Slider
│   │   │   └── Switch.svelte           # wraps bits-ui Switch
│   │   ├── Navbar.svelte
│   │   ├── Footer.svelte
│   │   ├── Hero.svelte
│   │   ├── AlgorithmCards.svelte
│   │   ├── CustomInput.svelte
│   │   ├── CustomSelect.svelte
│   │   ├── CustomSlider.svelte
│   │   └── CustomToggle.svelte
└── routes/
    ├── +layout.svelte                  # global navbar/footer-free shell + globals.css import
    ├── +page.svelte                    # was: src/app/page.js  (home)
    ├── about/+page.svelte
    ├── pathfinder/
    │   ├── +page.svelte                # was: pathfinder/page.jsx
    │   ├── Grid.svelte
    │   ├── Node.svelte
    │   ├── Menu.svelte
    │   └── node.css                    # keyframe-only CSS stays as :global
    ├── sorting/
    │   ├── +page.svelte
    │   ├── Rects.svelte                # uses animate:flip (replaces react-flip-move)
    │   ├── Rect.svelte
    │   └── Menu.svelte
    ├── recursive-sorting/...
    ├── n-queen/...
    ├── turing-machine/...               # uses animate:flip on Ribbon
    ├── prime-numbers/...
    ├── convex-hull/...                  # canvas-based, near-direct port
    ├── binary-search/...
    ├── game-of-life/...
    └── recursion-tree/
        ├── +page.svelte
        ├── CanvasSvg.svelte
        ├── Edge.svelte                  # SMIL <animate> elements (browser-native, no port needed)
        ├── Vertex.svelte
        ├── Menu.svelte
        ├── Tree.ts                      # ported from Tree.js (Buchheim algorithm)
        └── fib.ts
```

---

## 6. Tricky parts — concrete handling

| Area | Approach |
|---|---|
| **`/15-puzzle`** (the only remaining class component, heavy `react-flip-move` use, already hidden from home) | **Drop it from the migration**, delete the route. It's commented out of `AlgorithmCards` already (line 67-72). Removes the `lodash` + `react-flip-move` dependencies entirely. If kept, port `times(16, ...)` → `Array.from({length:16}, (_, i) => ({value: i}))` and use `animate:flip` keyed by `value`. |
| **`react-flip-move`** in `sorting/rects.jsx` and `turing-machine/ribbon.jsx` | Replace with Svelte's built-in `{#each ... (key)}` + `animate:flip={{ duration: speed }}`. Drop the dependency. The behavior is identical (FLIP technique). |
| **`react-github-btn`** in footer | Replace with the official GitHub Buttons script (`<a class="github-button">` + `https://buttons.github.io/buttons.js` loaded via `<svelte:head>`), or static `<a>` links styled as buttons. The package is React-only. |
| **`react-mt-svg-lines`** | Currently unused — remove. |
| **`next/image`** in `hero.jsx`, `algorithm-cards.jsx` | Replace with `<img src={base + '/images/...'}>`. Use SvelteKit's `$app/paths` `base` so paths are basepath-aware without hardcoding `/AlgorithmVisualizer/`. This **fixes REFACTOR.md §5** in passing. |
| **`next/link`** in `navbar.jsx`, `algorithm-cards.jsx` | Replace with `<a href={base + '/path'}>`. SvelteKit intercepts in-app `<a>` clicks for client-side navigation automatically. |
| **`shadcn` UI primitives** (Select, Slider, Switch, Slot) | Initialize `shadcn-svelte` (`npx shadcn-svelte@latest init`), then `add button card input select slider switch`. This gives us drop-in Svelte components backed by `bits-ui` (Svelte port of Radix). Keep the same Tailwind tokens — `components.json` translates 1:1. |
| **`class-variance-authority`** in `button.jsx` | The generated `shadcn-svelte` Button already uses `tailwind-variants` — adopt as-is. |
| **`cn(...)` helper** | Move to `src/lib/utils.ts`, untouched aside from a type signature `(...inputs: ClassValue[]) => string`. |
| **`lucide-react`** | Replace with `@lucide/svelte`. Same icon names, same prop names. |
| **Async-loop state** (`speedRef`, `isRunningRef`, `numberRef`, …) | Delete all refs. Read `$state` variables directly inside `async` functions — runes are reactive by reference. |
| **`useEffect(() => {...}, [])`** | Replace with `onMount(() => { ... })`. For effects with deps, use `$effect(() => { /* track deps */ })`. |
| **DOM measurement** (`gridRef.current.offsetWidth` in pathfinder, game-of-life, convex-hull, turing-machine) | `bind:this={gridEl}` + read inside `onMount` after the element exists. Same pattern. |
| **SVG `<animate>` SMIL elements** (recursion-tree `Vertex.jsx`, `Edge.jsx`) | These are browser-native elements, not React. Direct copy works. The `useEffect`-driven `beginElement()` calls move to `onMount` and `$effect`. The `document.getElementById` lookups can stay — IDs are still global. |
| **Global `div` styling** in `pathfinder/grid.css` (REFACTOR.md §8) | Move into the component `<style>` (auto-scoped) — fixes the global leak as a side effect of the migration. |
| **Keyframe animations** (`@keyframes visitedAnimation`, `wallAnimation`, `shortestPath` in `node.css`) | Keep in component `<style>` with `:global` wrapper for the `@keyframes` rule, or move to `app.css`. Class names referenced from markup stay normal scoped classes. |
| **`document.getElementById('stepsText').innerText = ...`** in `turing-machine/page.jsx` | Convert to `let stepsText = $state('')` and `{stepsText}` in the template — idiomatic Svelte. |
| **Path alias `@/*`** | Replace with SvelteKit's built-in `$lib` alias (`$lib/algorithms/...`, `$lib/components/...`). No custom alias needed. |
| **`"use client"` directives** | Delete all — irrelevant in SvelteKit. |
| **GitHub Pages base path** | Set `kit.paths.base = process.env.NODE_ENV === 'production' ? '/AlgorithmVisualizer' : ''` in `svelte.config.js`. Use `import { base } from '$app/paths'` everywhere an asset/link path is needed. |
| **`public/_redirects`** | Keep at `static/_redirects` (SvelteKit serves `static/` at the root). `static/images/*`, `static/manifest.json`, favicons all move over verbatim. |
| **`Array.prototype.swap` monkey-patch** in `array_helpers.js` | Only used by `/15-puzzle`. If `/15-puzzle` is dropped, delete the helper. If kept, replace with a plain `function swap(arr, a, b)` (no prototype pollution, types are cleaner). |

---

## 7. Migration phases

**The strategy is a full replacement in a new tree, not an in-place gradual port.** Mixing React and Svelte in one app is not worth the complexity for a project this size (~5k LOC, no backend). Each phase below is one commit on `claude/svelte5-typescript-migration-iiOgD`.

### Phase 0 — Baseline & scaffolding
1. Snapshot existing behavior: run `npm run build`, archive the produced `build/` for visual regression comparison.
2. Move all current React source into `legacy/` (one bulk `git mv`) so the diff is reviewable and the old app keeps building until cutover.
3. Scaffold SvelteKit in repo root: `npm create svelte@latest .` choosing TypeScript + ESLint + Prettier + Svelte 5 + `adapter-static`.
4. Configure `svelte.config.js` with `paths.base = '/AlgorithmVisualizer'` (prod only), `adapter-static({ fallback: 'index.html' })` for SPA mode.
5. Install: `bits-ui`, `tailwindcss`, `tailwind-variants`, `clsx`, `tailwind-merge`, `@lucide/svelte`.
6. Initialize `shadcn-svelte`, copy CSS variables from current `globals.css` into `app.css`.
7. Verify: `npm run dev` shows a blank SvelteKit page, `npm run build` produces a `build/` folder.

### Phase 1 — Algorithm logic (no UI)
8. Port `src/lib/algorithms/*.js` → `src/lib/algorithms/*.ts`. Behavior identical; add types only.
9. Add `src/lib/types.ts` with shared shapes (`GridNode`, `Rect`, `QueenCell`, `PrimeCell`, `Strip`, `TreeNode`, etc.) — inferred from current usage.
10. Port `src/lib/utils.ts` (`cn`).
11. Run `svelte-check` — should pass with zero errors before any UI work.

### Phase 2 — Design system & shared shell
12. Generate shadcn-svelte components: `button`, `card`, `input`, `select`, `slider`, `switch`. Verify they render with the same Tailwind tokens.
13. Port `src/lib/components/Navbar.svelte`, `Footer.svelte`, `Hero.svelte`, `AlgorithmCards.svelte`.
14. Port `CustomInput`, `CustomSelect`, `CustomSlider`, `CustomToggle` wrappers (these are the most-reused — get them right once).
15. Build `+layout.svelte` and `+page.svelte` (home). Verify home + about render correctly.

### Phase 3 — Visualizers, simplest first
Port one at a time. Each commit = one visualizer ported, tested in `npm run dev`, screenshot diffed against the archived legacy build.

Suggested order (ascending complexity / risk):
1. **`/about`** — pure markup, no state.
2. **`/binary-search`** — small, mostly forms.
3. **`/game-of-life`** — simple grid + one async loop. Good first visualizer to validate the `$state`-replaces-refs pattern.
4. **`/n-queen`** — recursive async + grid.
5. **`/pathfinder`** — bigger grid, multiple algorithms, mouse interaction, maze generation.
6. **`/sorting`** — first `animate:flip` use; validates the `react-flip-move` replacement.
7. **`/recursive-sorting`** — three nested algorithm step machines, no flip.
8. **`/prime-numbers`** — Sieve + Ulam spiral SVG.
9. **`/convex-hull`** — two stacked `<canvas>` elements, animation loop.
10. **`/turing-machine`** — `animate:flip` ribbon + `Table` + DOM-text mutation to clean up.
11. **`/recursion-tree`** — most complex: Buchheim layout (`Tree.ts`), SVG with SMIL `<animate>` driven by `onMount`/`$effect`. Save for last when the patterns are well-worn.

### Phase 4 — Deployment, tooling, cleanup
16. Replace `.github/workflows/nextjs.yml` with a `sveltekit.yml` that runs `npm ci && npm run build` and publishes `build/` via `actions/upload-pages-artifact@v3` + `actions/deploy-pages@v4`.
17. Update `package.json` scripts: `dev`, `build`, `preview`, `check` (= `svelte-check --tsconfig ./tsconfig.json`), `lint`, `format`.
18. Update `README.md` "Run locally" section.
19. Update `REFACTOR.md` — mark §6 (unused deps), §5 (hardcoded image paths), §11 (TypeScript), §4 (commented-out code) as resolved by migration.
20. Delete `legacy/`. Final commit removes the Next.js source.

### Phase 5 — Verification
21. `npm run check` — zero TypeScript errors.
22. `npm run lint` — clean.
23. `npm run build && npm run preview` — every route loads, every "Visualize" / "Start" button drives the same animation as the legacy build.
24. Manual screenshot diff of each visualizer against the Phase 0 baseline (mid-animation captures, not just initial state).
25. Deploy to a preview branch on GitHub Pages and verify the `/AlgorithmVisualizer` base path works end-to-end.

---

## 8. Acceptance criteria

- [ ] All 10 visualizer routes render and animate identically to the React version (binary-search, convex-hull, game-of-life, n-queen, pathfinder, prime-numbers, recursion-tree, recursive-sorting, sorting, turing-machine).
- [ ] `/` and `/about` render correctly with the same content and layout.
- [ ] `npm run check` passes with zero TypeScript errors and zero `svelte-check` warnings.
- [ ] `npm run lint` passes.
- [ ] `npm run build` produces a static `build/` deployable to GitHub Pages under `/AlgorithmVisualizer`.
- [ ] No React, Next, Radix-React, or `react-flip-move` packages remain in `package.json`.
- [ ] Bundle size is **smaller** than the Next.js build (Svelte's compiler + no React runtime is the expected win — record before/after in the final commit message).
- [ ] CI (GitHub Actions) builds and deploys green on `main`.

---

## 9. Risks & open questions

| Risk | Mitigation |
|---|---|
| `shadcn-svelte` Select/Slider visual differs subtly from Radix-React versions | Visual diff each shared component (Phase 2) before porting any visualizer that uses it. Most differences are easy CSS tweaks. |
| `animate:flip` timing curve differs from `react-flip-move`'s cubic-bezier easing | `animate:flip` accepts `easing` and `duration` params — pass `cubicOut` from `svelte/easing` or a custom function. Tune in the sorting visualizer (highest sensitivity). |
| SMIL `<animate>` element targeting by ID inside recursion-tree relies on `document.getElementById` after mount | Works identically in SvelteKit — just move the `beginElement()` calls from `useEffect` to `onMount` + `$effect`. Verify in dev. |
| Tailwind `darkMode: ['class']` toggle wasn't actually wired up in the current app | Out of scope — keep the config but don't add a theme toggle. |
| `bits-ui` evolves faster than Radix; API may shift between writing this plan and execution | Pin versions in `package.json`; use the `shadcn-svelte` CLI version that matches the installed `bits-ui`. |
| GitHub Pages caches the old Next.js bundle on the deployed branch | First post-migration deploy will invalidate it; users may need a hard refresh once. Document in the release commit. |

### Open questions for the maintainer
1. **Drop `/15-puzzle`?** It's already hidden from the home grid. Dropping it removes `react-flip-move` and `lodash` cleanly. Keeping it costs ~2 hours and pulls in `animate:flip` for tile sliding (which actually looks better than the React version).
2. **Keep `react-github-btn` behavior** (live star/follow/fork counts in the footer) or replace with static styled links? The official `buttons.github.io` script is the drop-in replacement if live counts matter.
3. **Adopt `prettier-plugin-tailwindcss`** while we're already configuring Prettier? Cheap to add and keeps class ordering consistent — worth doing in Phase 0.

---

## 10. Estimated effort

| Phase | Effort | Notes |
|---|---|---|
| 0 — Scaffold | 2-3 h | One-time SvelteKit + shadcn-svelte + Tailwind setup |
| 1 — Algorithms to TS | 2-3 h | Mechanical; types are mostly straightforward |
| 2 — Design system + shell | 3-4 h | Custom* wrappers + Navbar/Hero/Footer/AlgorithmCards |
| 3 — Visualizers (×10) | 12-16 h | ~1-1.5 h each; recursion-tree and turing-machine take ~2 h |
| 4 — CI + cleanup | 1-2 h | New workflow, README, REFACTOR.md updates |
| 5 — Verification | 2-3 h | Manual diff, deploy preview, screenshots |
| **Total** | **~22-31 h** | Single-developer, focused work |
