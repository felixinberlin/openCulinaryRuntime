# Tortilla World ↔ Open Culinary Runtime Connection Guide

**Status:** Design & integration reference (not yet wired). Written 2026-12-31
to preserve the architectural link between
[`felixinberlin/tortilla-world`](https://github.com/felixinberlin/tortilla-world)
and [`felixinberlin/openCulinaryRuntime`](https://github.com/felixinberlin/openCulinaryRuntime)
so a future session can connect them cleanly without re-discovering the seams.

See also: [`SIMULATOR_API.md`](SIMULATOR_API.md) (Node/direct-import API catalog),
[`CONCEPT.md`](CONCEPT.md) (*"Grandma First, Machine Deep"* — working title
*Tortilla World*), and the companion doc on the frontend side:
`tortilla-world/docs/ocr-connection.md`.

---

## 1. Why both repos exist (and how they divide the world)

`openCulinaryRuntime` (OCR) grew out of `tortilla-world` as its **invisible
background rules engine**: *"Grandma First, Machine Deep."* The user interacts
with a playful, tactile virtual kitchen (drag-and-drop containers, workstations,
Chef Tortilla's gaze and emotions, DE/EN/ES narration); OCR runs quietly
underneath to enforce physical reality, conservation of mass, vessel heat, and
cited food-safety limits.

| Concern | Owner | Concrete Modules |
|---|---|---|
| **Visual world, containers & ordered ownership** | `tortilla-world` | `src/store/worldStore.ts`, `containerSlice.ts`, `entitySlice.ts`, `src/engine/containerRules.ts` |
| **Drag-and-drop, workstations & animations** | `tortilla-world` | `src/components/Scene/*`, `WorkstationSelector.tsx`, Framer Motion, `@dnd-kit` |
| **Chef Tortilla speech, gaze & feelings** | `tortilla-world` | `src/store/emotionStore.ts`, `gazeStore.ts`, `src/systems/emotion/eventEmotionBridge.ts`, `actionRecommendations.ts` |
| **Timeline scrubbing, recording & replay** | `tortilla-world` | `recordSlice.ts`, `timelineSlice.ts`, `ActionRecorder.tsx`, `replayEngine.ts` |
| **Trilingual UI & grammar (DE / EN / ES)** | `tortilla-world` | `src/i18n/grammar/*`, `src/i18n/locales/*.json` |
| **Aromatic flavor-infusion ticks** | `tortilla-world` (for now) | `src/engine/stateEngine.ts` (`infuseEntityInDraft`, `processHeatTickInDraft`) |
| **Physical feasibility & forbidden transitions** | `openCulinaryRuntime` | `src/engine.ts` (`applyAction`), `src/applicable-actions.ts` (`listApplicableActions`) |
| **Conservation of mass (byproducts & composites)** | `openCulinaryRuntime` | `ExecutionResult` (`spawned`, `destroyed`, `secondaryDestroyed`) |
| **Cited HACCP advisories & hard stops** | `openCulinaryRuntime` | `src/thermal.ts`, `src/execution-bounds.ts`, `data/ccps/*.json` |
| **Vessel thermal physics, altitude & doneness** | `openCulinaryRuntime` | `src/place.ts`, `src/heat-source.ts`, `src/altitude.ts`, `src/heat-penetration.ts`, `src/egg-doneness.ts`, `src/potato-doneness.ts`, `src/cut-dimensions.ts` |
| **Guided player, "can I save this?" & auto-hints** | `openCulinaryRuntime` | `src/recipe-player.ts`, `src/reachability.ts` (`isGoalReachable`), `src/planner.ts` (`planIntent`) |
| **Cited domain Q&A & Cooklang / Schema.org interop** | `openCulinaryRuntime` | `src/query.ts`, `src/cooklang.ts`, `src/schema-org.ts` |

**Core boundary rule:** `tortilla-world` never hardcodes food-safety or physics
thresholds that already exist in OCR's cited `data/*.json` files; OCR never
knows about React, DOM layout, Zustand, drag-and-drop, or mascot animations.

---

## 2. First blocker to solve: Browser bundling (`node:fs` / `node:path`)

`SIMULATOR_API.md` was written assuming a Node-only consumer (`tsx`).
`tortilla-world` is a **Vite + React 19 browser app**.

Right now, `src/index.ts` re-exports `src/registry.ts` (which imports
`readdirSync`/`readFileSync` from `node:fs`) and `src/knowledge-base.ts` (which
imports `join` from `node:path`). Importing `"ocr"` directly from `src/index.ts`
in Vite will fail at bundle time.

**Clean fix (small, non-breaking):**
1. Add a browser-safe barrel file **`src/browser.ts`** in `openCulinaryRuntime`
   that re-exports every pure module (`ingredient.ts`, `action.ts`, `engine.ts`,
   `place.ts`, `thermal.ts`, `applicable-actions.ts`, `recipe-player.ts`,
   `reachability.ts`, `planner.ts`, `query.ts`, physics helpers, etc.) —
   **omitting only `registry.ts` and `knowledge-base.ts`**.
2. Export it in `package.json`:
   ```json
   "exports": {
     ".": "./src/index.ts",
     "./browser": "./src/browser.ts"
   }
   ```
3. Add a pure **`loadKnowledgeBaseFromRecords(raw)`** helper (validating raw
   JSON arrays/records against the existing Zod schemas without touching
   `node:fs`). On the `tortilla-world` side, Vite loads `data/**/*.json` via
   `import.meta.glob(..., { eager: true })` (or a generated JSON bundle) and
   passes it straight into `loadKnowledgeBaseFromRecords`.

*Verify before wiring:* keep `npm test`, `npm run validate`, and `npm run build`
green in OCR, and confirm zero `node:*` imports exist outside `registry.ts`,
`knowledge-base.ts`, and `scripts/`.

---

## 3. Verified ID & Concept Mapping (`tortilla-world` ↔ OCR)

Checked against `tortilla-world/src/data/catalog/{ingredients,actions,tools}.ts`
and `openCulinaryRuntime/data/{entities,actions}/*.json` (2026-12-31).

### 3.1 Ingredients / Entities

- **11 exact 1-to-1 ID matches:**
  `potato`, `egg`, `egg_white`, `oil`, `onion`, `salt`, `garlic`, `milk`,
  `butter`, `black_pepper`, `flour`
- **1 rename required in the adapter:**
  - `tortilla-world`: `yolk` ↔ OCR: `egg_yolk`
- **1 dangerous semantic collision (do NOT auto-map!):**
  - `tortilla-world` uses `pepper` for **Bell Pepper (`🫑`)** and
    `black_pepper` for Black Pepper. OCR has `black_pepper` and `chili_flakes`,
    and does **not** model bell pepper yet. Never map `pepper` → `black_pepper`.
- **12 `tortilla-world` ingredients not yet in OCR (`data/entities/`):**
  `chorizo`, `pepper` (bell pepper), `tomato`, `cheese`, `bread`, `sugar`,
  `rice`, `chicken`, `beef`, `mushroom`, `spinach`, `lemon`.
  - **Adapter policy:** The bridge must gracefully fall back to `tortilla-world`'s
    existing `ingredientCapabilities` / `ingredientStateTransitions.json` for
    unmodeled ingredients rather than throwing `"Unknown entity"`.
- **OCR-only entities `tortilla-world` can adopt over time:**
  - Byproducts: `potato_peel`, `egg_shell`, `egg_cracked`, `garlic_peel`, `onion_peel`
  - Composites: `tortilla_mixture`, `tortilla_mixture_con_cebolla`, `potato_onion_mixture`, `dough`
  - Pantry/physics items: `water`, `vinegar`, `baking_soda`, `yeast`, `kosher_salt`, `flaky_salt`, `chili_flakes`, `sunflower_oil`

### 3.2 Actions / Verbs

| `tortilla-world` (`ACTION_CATALOG`) | OCR (`data/actions/*.json`) | Mapping Note |
|---|---|---|
| `wash`, `rinse`, `clean` | `wash` (or `wash_tool` for tools) | Collapse aliases in adapter |
| `drain`, `peel`, `crack`, `beat`, `whisk`, `fry`, `boil`, `separate`, `season`, `dissolve`, `mix`, `flip` | Same IDs (`drain`, `peel`, `crack`, `beat`, `whisk`, `fry`, `boil`, `separate`, `season`, `dissolve`, `mix`, `flip`) | Direct 1-to-1 |
| `cut`, `slice`, `dice`, `mince` | `cut` + `{ shape: "sliced" \| "diced" \| "minced" \| ... }` | `tortilla-world` splits cut shapes into separate verbs; OCR models them as `cut`'s `shape` parameter (with real mm ranges in `cut-dimensions.ts`) |
| `heat` | `heat_place` | Maps to heating a vessel (`place.ts`) |
| `pour` | `fill` / `place_in` | Depends on liquid medium vs. solid entity |
| `cook` (generic) | `fry` / `boil` / `simmer` / `roast` / `steam` / `grill` | Disambiguate by workstation/container (`pan` → `fry`, `pot` → `boil`) |
| `serve` | *(UI/presentation action)* | Not a physical transformation in OCR — stays purely in `tortilla-world` |
| *(not yet in `tortilla-world`)* | `combine`, `combine_con_cebolla`, `combine_potato_onion`, `par-fry`, `simmer`, `shock`, `poach`, `caramelize`, `fold`, `rest`, `marinate`, `knead`, `proof`, `pasteurize`, `emulsify`, `infuse` | New gameplay & recipe depth unlocked by OCR |

### 3.3 Tools & Containers

`tortilla-world` distinguishes **workstations** (`sink`, `cutting_station`,
`preparation_station`, `serving_station`) and **tools** (`knife`, `peeler`,
`mandoline`, `machine`, `big_pan`, `small_pan`, `wok`, `spatula`, `whisk`,
`fork`, `spoon`, `hands`, `separator`, `bowl`).

OCR models cookware as reusable entities (`pan`, `pot`, `saucepan`, `wok`,
`knife`, `bowl`, `grater`, `grill`, `masher`, `mixer`, `mortar`, `oven`,
`steamer_basket`) and checks **capabilities** (e.g. `isVessel`, `isDeepVessel`)
rather than exact IDs wherever generalized. In the adapter, map `big_pan` /
`small_pan` → `pan` (preserving size metadata in `tortilla-world`), `machine` →
`mixer`, and pass the active container + workstation tools as OCR's
`availableTools: ReadonlySet<string>`.

---

## 4. Concrete Integration Seams

1. **Interactive affordances ("What can I do right now?"):**
   - Call OCR's `listApplicableActions(instance, ...)` when the player selects
     or hovers an ingredient in a workstation/container.
   - Grey out impossible actions and feed `reason` into Chef Tortilla's speech
     (`actionRecommendations.ts`) or tooltips.
2. **State transitions & conservation of mass:**
   - Inside `tortilla-world`'s `systems/recipeRunner/` (never inside React
     components, per `tortilla-world/AGENTS.md` Rule 1), run OCR's `applyAction`.
   - Translate `ExecutionResult` back into Zustand mutations:
     - `destroyed: true` → remove source entity from its container (e.g. whole `egg`).
     - `secondaryDestroyed: true` → remove consumed partner entity in `COMBINE`.
     - `spawned[]` → insert new entities (`egg_shell`, `egg_cracked`,
       `potato_peel`, `tortilla_mixture`) into the active container with fresh
       Zustand entity IDs.
3. **HACCP advisories → Chef Tortilla feelings & dialogue:**
   - OCR's `ExecutionResult.warnings` (e.g. *Tortilla de Betanzos* under-15s
     advisory vs. hard raw-egg reject) can drive `eventEmotionBridge.ts`
     (concerned/cautious mascot expression + friendly advisory bubble) and
     `query.ts` (`answerAboutDomainFact`) can power optional "Why?" popovers
     backed by `REFERENCES.md`.
4. **Shared vessel heat (`HEAT_TICK`):**
   - `tortilla-world/src/engine/stateEngine.ts` already runs `HEAT_TICK` on
     active heated containers for aromatic flavor infusion.
   - Pair each heated container with an OCR `PlaceState` (`src/place.ts`) so
     `HEAT_TICK` advances real water/oil temperature, enforces smoke points,
     respects altitude (`altitude.ts`), and keeps `tortilla-world`'s flavor
     infusion running alongside OCR's thermal physics.
5. **"Can I still save this?" & Hint mode:**
   - Wire `isGoalReachable` (`reachability.ts`) to detect dead ends (e.g.
     `burned` potato) and `planIntent` (`planner.ts`) to power a "Show me how"
     hint button.

---

## 5. Known Friction Points to Design Around (Don't Ignore)

- **State serialization (`Map` vs. Zustand / Immer / JSON):** OCR's `Instance`,
  `KnowledgeBase`, and `RecipeRunResult` use `Map` (deliberately not
  JSON-serializable, per `SIMULATOR_API.md`). Keep `KnowledgeBase` outside
  Zustand (module-level singleton) and translate Zustand's plain-object
  entities to/from OCR `Instance` inside a thin `ocrBridge.ts` adapter so
  Immer, Redux DevTools, and `localStorage`/Firestore persistence stay clean.
- **i18n for `ApplicableAction.reason`:** `listApplicableActions` returns
  English free-text `Error` messages from `applyAction`, while `tortilla-world`
  is trilingual (`de`, `en`, `es`). Either add typed reason codes to OCR later
  (already noted as a deferred gap in `SIMULATOR_API.md`) or map known error
  patterns in `tortilla-world`'s adapter.
- **Ingredient uniqueness rule (`tortilla-world` Rule 6) vs. OCR multi-instance
  recipes:** `tortilla-world` currently forbids two identical ingredients in a
  single container, while OCR supports two distinct `egg-1` / `egg-2` instances
  in one shared pot (`two_eggs_shared_pot`). Decide explicitly whether the
  bridge maps a counted stack to one OCR instance or relaxes container
  uniqueness for cooking vessels.
- **3+-input `COMBINE`:** Still an open gap in OCR (currently binary
  `primary + secondary`). Multi-ingredient bowls in `tortilla-world` must
  either chain pairwise `COMBINE` steps (as `tortilla_de_patatas_con_cebolla`
  does) or wait until OCR generalizes `COMBINE`.

---

## 6. Recommended Phased Connection Plan (When Ready)

- **Phase A (in `openCulinaryRuntime`):** Add `src/browser.ts`, export
  `"./browser"`, and add `loadKnowledgeBaseFromRecords(raw)` with a unit test
  verifying zero `node:*` imports.
- **Phase B (in `tortilla-world`):** Add `src/engine/ocrBridge.ts` containing
  the ID maps (Section 3) and pure `toOcrInstance` / `fromOcrResult` helpers,
  plus unit tests covering `potato`, `egg`, `yolk`↔`egg_yolk`, `pepper`
  non-collision, and graceful fallback for `chorizo`/`tomato`.
- **Phase C (Shadow mode — lowest risk):** Call `ocrBridge` alongside the
  existing engine during `tortilla-world` actions without blocking gameplay;
  surface OCR HACCP warnings and physics facts in Chef Tortilla's tips and
  dev tools (`ArchitectureVisualizer.tsx`).
- **Phase D (Authoritative background rules):** Let `listApplicableActions`
  drive workstation affordances, wire `place.ts` into `HEAT_TICK`, and enable
  `isGoalReachable` / `planIntent` for recovery & hint modes.
