# Media taxonomy v2 — style/eval axes for the Styles screen

Status: **PROPOSAL** (design prerequisite for ledger Q3, approved 2026-11-11).
Docs only — no code changes. Companion: `media-style-layers-compose.md` (offline
Rust compose port + storage). Session: `media-style-layers-design`
(fbdee931-b240-4dfd-a86d-8f217f296a0e). Date: 2026-11-11.

Every contract claim below cites code. Prose design docs were used only for
intent, never as evidence. Citation roots:

- **TRR** = `Projects/the-robot-reviews`, branch `epic.layered-eval` (read via
  `git show`, not checked out). Contract modules live at
  `app/lib/trr_site/rubric/{doc,node,layer,op,composite,canonical}.ex`; spec at
  `docs/contracts/RUBRIC-SPEC.md`.
- **EV** = `Projects/evalonomi.com`, `app/backend/lib/codefresh/rubrics/` and
  `app/backend/lib/codefresh_web/`. The checkout is `develop`; for the rubrics
  tree and the layers migration it is byte-identical to `origin/main`
  (verified `git diff --stat origin/main develop` = empty; compose engine
  landed in #67, contract v1.1 in #71, head `6d32005`). The local `main` ref
  is stale — cite `origin/main`, not local `main`.
- **MT** = `Projects/media-tools` (this repo, `develop`).

**Interop finding (verified, not assumed):** the six TRR contract modules are
byte-identical to EV's modulo the module namespace (`TrrSite.Rubric.*` →
`Codefresh.Rubrics.*`) and one moduledoc sentence in `op.ex:15`. A normalized
diff of all six pairs shows zero semantic lines. There is **no contract
disagreement between codemoshiach and evalonomi** at this head. Doc-level
tensions (degrade-ladder ordering, mockup id grammar) are recorded in the
companion doc § Disagreements.

---

## 1. What this proposes

1. A **facet vocabulary** for the seven Styles facets (Palette, Typography,
   Copy voice, Element construction, Imagery rules, Rubric, Snippets) —
   addressable rule keys, value types, validation, and how each rule compiles
   to a judge question or a generation-time constraint.
2. A **taxonomy v2** proposal: new enum vocabularies and `applies_to` axes for
   media, plus the media scope kinds (detailed in the companion doc). Filed
   with evalonomi, **not forked** (media-workbench-v2.md:122, 141).
3. A worked `codefre.sh` project layer compiling to concrete rubric criteria.

What this does **not** propose: any change to the compose algorithm, op set,
provenance model, or checksum. Those are reused verbatim (companion doc).

### Assumptions in force

| # | Assumption | Consequence if wrong |
|---|---|---|
| A1 | The media rubric is a **separate rubric slug** (e.g. `media-style`) in evalonomi, not the `code-review` rubric. | v2 scope kinds could then leak into codemoshiach composites; v1 consumers reject unknown `scope_kind` (TRR layer.ex:153-158). Separate slug contains the blast radius. |
| A2 | Rule *values* (hex, pt, word lists) ride in clause `body` as a fenced machine block (§4), because the v1 node shape has no value field (TRR node.ex:22). | If the coordinator prefers a first-class `value` field, that is a contract v2 node-schema change; the facet tables below are unaffected. |
| A3 | `required_pass` derives from `severity_floor: P0` (§6.4) rather than a new attr. | A v2 `required` attr would be cleaner but changes `@attr_keys` (TRR node.ex:23) in both repos. |
| A4 | Phase 0e targets the **offline Rust port first**; server sync follows evalonomi OAuth + taxonomy v2 landing. | Nothing here blocks on the server; the interim scope mapping (companion §6) works against today's v1.1 server. |

---

## 2. Contract invariants the taxonomy must compile into

These are hard limits from code, not conventions:

| Invariant | Source |
|---|---|
| Node kinds: `section`, `paragraph`, `clause`, `anchor_set`, `check` | TRR node.ex:12-18 |
| Node id grammar `^[a-z0-9_]+(\.[a-z0-9_]+)*$`; child id = parent id + one segment; globally unique | TRR doc.ex:15, 140-151, 193-200 |
| `anchor_set`: **exactly 10** anchors `{id, label, score}`; ids `^[a-z0-9_]+$`, unique; integer scores **0..100 strictly increasing**; ≤1 anchor_set per parent; leaf (no children) | TRR doc.ex:78-84, 89-109, 182-185; node.ex:185-191 |
| `check`: `question` + `type` required; `type ∈ choice \| boolean`; `choices` iff choice, **2..255** unique `^[a-z0-9_]+$` ids; leaf | TRR doc.ex:161-178; node.ex:19 |
| `attrs` = exactly `{weight, severity_floor, scored, applies_to}`; weight number **0..1**; severity_floor `P0..P3 \| null`; scored boolean | TRR node.ex:23, 210-221 |
| `applies_to` v1 axes = exactly `{file_roles, languages, categories}`; empty list = "every value"; node applies when every non-empty axis contains the asset's value | TRR node.ex:21, 139, 223-243; RUBRIC-SPEC.md:55 |
| `suppressed` = `{reason}` only, set by `suppress` op; no unsuppress in v1 | TRR node.ex:250-253; RUBRIC-SPEC.md:123 |
| Judge wire: `score` ≤ **10** ordered levels, `choice` ≤ **255** options, `noul` = boolean statement probability; **text-only state** | MT src/judge/system_one.rs:19, 21, 159-161, 171-175 |
| Judge score answer: `expected_score = Σ p·level.score` on the caller's level scale; legend must equal the caller's labels exactly | MT src/judge/system_one.rs:578-589, 617-621 |
| Eval gate: weighted `Σ(w·s/10)/Σw` ≥ threshold; every `required_pass` criterion individually ≥ threshold (missing = 0.0); any reject hit fails | MT src/eval.rs:172-194, 900-929 |

The 10-anchor ↔ 10-level mapping is 1:1 (media-workbench-v2.md:125 confirms
intent; the limits above prove it fits).

---

## 3. Taxonomy v2 proposal

### 3.1 Versioning rules (from the contract, not invented)

`RUBRIC-SPEC.md:24-29`: adding an enum **value** is additive (still v1);
removing/renaming needs `taxonomy.v2.json`. New `applies_to` **axes** and new
`scope_kind`s are schema changes (`rubric-layer-ops.v1.json`,
`rubric-composite.v1.json`, TRR node.ex:21 + doc.ex/op.ex validators, EV
`rubric_layers` CHECK constraint) — those are the **v2** part. One PR per repo
against the shared byte-identical `docs/contracts/` (RUBRIC-SPEC.md:5-7, 141).

### 3.2 New enum vocabularies (additive, lower_snake_case, `other` escape hatch)

| Enum | Values | Notes |
|---|---|---|
| `modality` | `image`, `audio`, `video`, `text`, `interactive`, `other` | Coarse sense channel. Drives which judge path can run at all (text-only wire today: system_one.rs:159-161; non-text goes through observe→describe, media-workbench-v2.md:102). |
| `asset_type` | `image`, `svg`, `video`, `music`, `voice`, `sfx`, `diagram`, `html`, `component`, `react_page`, `style_guide`, `document`, `text`, `cli_tool_mockup`, `js_shell`, `text_video`, `other` | Mirrors MT `AssetType::from_type_str` (schema.rs:364-382) **plus `svg` and `text`**, which the runtime enum lacks — see collision C2. |
| `surface` | `landing_hero`, `pricing_page`, `social_post`, `docs_figure`, `ui_component`, `email_header`, `print`, `in_app`, `other` | Where the asset ships; drives construction/imagery rules (a docs figure and a hero obey different rules). |
| `audience` | `internal_tooling`, `developer_tool`, `consumer_general`, `enterprise_b2b`, `regulated`, `education_minors`, `accessibility_critical`, `other` | Value vocabulary deliberately mirrors v1 `demographic` (taxonomy.v1.json) so org-level audience layers can be shared across domains; the **axis name differs** because the semantics differ (C3). |
| `brand` | open registry, lower_snake_case (e.g. `noizu`, `codefre_sh`, `derobot`, `tobor`), `other` | Not a closed enum: brands are org data. Validated as `^[a-z0-9_]+$`, membership checked by the org, same pattern as `repo` (TRR layer.ex:148-149). |

### 3.3 New `applies_to` axes

v2 `applies_to` = `{modality, asset_type, surface, audience}` for media docs.
Semantics unchanged: empty list = every value; a node applies when every
non-empty axis contains the asset's value (RUBRIC-SPEC.md:55).

**Cross-domain normalization rule (the interop key):** an absent axis
normalizes to `[]` (= universal). A v1 code doc read by a v2 engine gains four
empty media axes; a v2 media doc read by a v1 engine is only valid if the v1
engine's axis set is extended — v1 parsers **reject unknown keys**
(TRR node.ex:223-224 `known_keys`), so media layers cannot be stored/composed
server-side until EV ships v2. The compose engine itself is axis-agnostic:
`merge_attrs` merges `applies_to` per axis with no hardcoded names
(EV compose.ex:357-363). The v2 change is confined to parsing/validation
(`@axes`, `attrs_from_map` require_keys, `Op.complete_attrs?`
TRR op.ex:211-214), the JSON Schemas, and the DB CHECK — **not** to compose,
provenance, or checksum.

### 3.4 Scope kinds (summary; full treatment in companion doc §6)

Proposed v2 precedence (extends media-workbench-v2.md:128):

```
default < org (house) < org_brand < org_asset_type < project < collection < prompt
```

Server-stored: `default`, `org`, `org_brand {brand}`, `org_asset_type
{asset_type}`, `project {project}`. Client-only (never stored, like v1 `pr` —
EV rubric_layer.ex:5, migration:12-14): `collection {collection}`, `prompt
{prompt}`. Interim pre-v2 mapping: house = `org`, project = `repo` when the
workspace has an `owner/name` remote; collection/prompt stay client-side, so
Phase 0e works against today's v1.1 server unchanged.

### 3.5 Collisions with codemoshiach's code taxonomy — explicit

| # | codemoshiach axis/value | Media situation | Decision |
|---|---|---|---|
| C1 | `languages` (elixir, rust, …) | Media has no programming-language axis; the nearest analog is output format, which is **not** a language. | **Different axis** (`asset_type`/`modality`). Do not reuse `languages` — a `rust` value would be meaningless and `html_template`/`markdown` only half-fit. |
| C2 | `asset_type` vs MT `AssetType` | MT folds SVG into `Image` by extension (schema.rs:355) and has no `svg`/`text` type strings (schema.rs:364-382); `from_type_str("svg")` → `Unknown`. | Taxonomy `asset_type` **splits `svg` from `image`** (SVG is text-scannable: fills, viewBox, radius are offline-measurable; raster is not). The compiler derives it from `type` + `output.formats` (format `svg` ⇒ `svg`). No schema.rs change needed — derivation lives in `style/`. |
| C3 | `demographic` = audience **of the reviewed application** (RUBRIC-SPEC.md:26-27) | Media audience = audience **of the asset**. A developer-tool demo video can target `consumer_general`. | **Different axis name** (`audience`), same value vocabulary (§3.2). Reusing `demographic` would silently conflate the two and mis-select org layers. |
| C4 | `file_roles` (source, test, config, …) | No media counterpart; an asset is not a diff file role. | **Drop** for media docs (axis absent ⇒ `[]` ⇒ universal). Do not reuse. |
| C5 | `categories` (web_app, cli_tool, …) | Codebase shape, not asset shape. | **Drop** for media; `surface` is the media analog and is a different axis. |
| C6 | `change_kind`, `change_risk` | Review-of-a-diff concepts; generation has no diff. | Not used by media. (A future "refine" flow could reuse `change_kind`; out of scope.) |
| C7 | Section id `style` in the code base rubric (RUBRIC-SPEC.md:192-197) | Media's whole doc is style; a `style` section would collide with the rubric slug name and with v1 `style` provenance examples. | Media facets use the ids in §4; no top-level `style` section. |
| C8 | Classifier question ids `rubric_alignment.<id>` (RUBRIC-SPEC.md:233) | MT judge ids are `criterion:<name>` / `reject:NN` (judge/mod.rs:325, 333). | Media compiles to **MT's** ids; `rubric_alignment.*` stays codemoshiach-only. Same composite, different wire naming — the composite is naming-agnostic. |

---

## 4. Facets and rule keys

### 4.0 Encoding convention (how a rule carries a value)

The v1 node has no value field (`@node_keys`, TRR node.ex:22). A rule is a
`clause` whose `body` is markdown with an optional fenced machine block:

````markdown
Corner radius for cards, buttons and inputs.

```media-style
value: 12
unit: pt
```
````

- The fence is the **machine value** (parsed by `style::compile` and the
  Styles editor); the surrounding prose is the **generator instruction**
  (rendered into `prompt.system` by the markdown renderer, EV compose.ex:156-183,
  387-444). One artifact instructs and grades (media-workbench-v2.md:129).
- `replace` swaps the whole body (value change: radius 8 → 10 → 12);
  `amend` appends prose and/or merges attrs (weight change) — TRR op.ex:7-8,
  EV compose.ex:325-329, 365-367. Value edits therefore use `replace`, never
  `amend` (amend would append a second value block — the compiler must reject
  duplicate `media-style` fences in one body as a validation error).
- Open question OQ2 (companion § Disagreements): a first-class `value` node
  field in contract v2 would remove the fence convention. Recommended only if
  the fence proves fragile in the editor; it is not needed for Phase 0e.

Facet sections (top-level ids): `palette`, `type`, `voice`, `construction`,
`imagery`, `rubric`, `snippets`. Rule ids are `<facet>.<rule>` — note the id
grammar forbids hyphens: the mockup's `rubric.brand-voice`
(mw-screen-styles-composite.media.prompt:23) **must** be `rubric.brand_voice`
(TRR doc.ex:15). UI may display hyphens; ids may not carry them.

Every node carries full `attrs` (TRR node.ex:132-142). Defaults below are the
house base doc's; layers override via ops. `applies_to` shown per rule is the
**default gate**; empty axes omitted for brevity (= universal).

### 4.1 Palette

| Rule key | Value type / validation | Offline measurable? | Compiles to | Default `applies_to` |
|---|---|---|---|---|
| `palette.canvas` | color hex `^#[0-9A-Fa-f]{6}$` | yes (parse) | generation constraint (background) | modality: [image, interactive], asset_type: [image, svg, html, component, react_page, style_guide] |
| `palette.ink` | color hex | yes | generation constraint (primary text) | same |
| `palette.accent` | color hex | yes | generation constraint + must-use measurement | same |
| `palette.<role>` (e.g. `teal`, `muted`) | color hex; role is an open lower_snake segment | yes | generation constraint | same |
| `palette.must_use` | list of role names, each must resolve to a `palette.<role>` clause | **yes** — SVG/HTML: scan `fill`/`stroke`/CSS for the hex; raster: pixel-histogram presence ≥ configurable min fraction | `fail_signals` on `palette_fidelity` + offline gate where scannable | asset_type: [image, svg, html, component, react_page, style_guide] |
| `palette.avoid` | list of {name, match} — `match` is hex list or a named pattern (`purple_gradient`) | hex: yes (scan); named pattern: **judge-only** | boolean `check` → `reject_if` → noul | same |
| `palette.contrast_min` | map pair→min ratio, e.g. `{ink/canvas: 4.5}`; ratio > 0 | **yes** — WCAG 2.x relative luminance, computed from the palette itself at edit time (Styles live ratios) and from SVG/HTML at grade time | structural gate + `fail_signals` on `palette_contrast` | asset_type: [svg, html, component, react_page, style_guide] (raster: judge-assisted) |

Scored dimension: `palette` section `scored: true` + `palette.anchors`
(10 anchors, §5) ⇒ one `score` question. The Styles mockup footer "Compiles to
3 rubric criteria" (mw-screen-styles.media.prompt:22) = `palette_fidelity`,
`palette_contrast`, `palette_harmony` (§7 worked example).

### 4.2 Typography (`type`)

| Rule key | Value / validation | Offline? | Compiles to | Default gate |
|---|---|---|---|---|
| `type.headline` | font family + weight string (e.g. "SF Pro Display Semibold") | partially — font availability check on the render host; presence in SVG/HTML `font-family` scan: yes | generation constraint | asset_type: [svg, html, component, react_page, style_guide, image] |
| `type.body` | family + weight | same | generation constraint | same |
| `type.mono` | family | same | generation constraint | same |
| `type.scale` | numeric ratio ≥ 1.0 (modular scale) | yes (value); rendered sizes: SVG/HTML scan | generation constraint + `fail_signals` | same |
| `type.min_size` | `{value, unit: pt\|px}` > 0 | SVG/HTML: yes; raster: judge-only | `fail_signals` on `rubric.legibility`; structural gate for text assets | same |

Scored dimension: none by default (typography rules feed `rubric.legibility`);
a house layer may add `type.anchors` + `scored: true`.

### 4.3 Copy voice (`voice`)

| Rule key | Value / validation | Offline? | Compiles to | Default gate |
|---|---|---|---|---|
| `voice.tone` | list of labelled scale positions, e.g. `["plain", "confident"]`; labels from a house scale (plain↔ornate, dry↔warm, …) | **judge-only** | `score` dimension `rubric.brand_voice` anchors reference these; generation constraint prose | asset_type: [svg, html, component, react_page, style_guide, document, text] + any asset containing copy (media-workbench-v2.md:94) |
| `voice.banned_words` | list of strings | **yes** — case-insensitive substring match on extracted text | boolean check → `reject_if` → noul; offline gate for text assets | same |
| `voice.examples` | list of `{do, dont}` string pairs | judge-only (few-shot material) | generation constraint (rendered into prompt) + anchor label material | same |
| `voice.reading_level` | enum `plain \| standard \| technical` | partially — syllable/word heuristics offline; semantics judge | `fail_signals` on `rubric.brand_voice` | same |

**Naming collision (explicit):** `voice` here is *copy voice*; MT's
`AudioKind::Voice` is TTS audio (schema.rs:49-54, 367). They never meet in one
asset context because copy-voice rules gate on text-bearing asset types and
audio rules live under `imagery`/`sound` (§4.5). The Styles facet label stays
"Copy voice" (media-workbench-v2.md:74); the section id stays `voice` to match
the mockup rule keys (`voice.tone`, mw-screen-styles-composite.media.prompt:20).
Audio-style rules (genre, tempo, instrumentation) are proposed under a `sound`
section in a follow-up; they are out of Phase 0e scope because the audio judge
path is structural-only today (eval-criteria-catalog.md:114-139).

### 4.4 Element construction (`construction`)

| Rule key | Value / validation | Offline? | Compiles to | Default gate |
|---|---|---|---|---|
| `construction.radius` | `{value ≥ 0, unit: pt\|px}` | SVG/HTML: yes (`rx`, `border-radius` scan); raster: judge-only | generation constraint + `fail_signals` on `rubric.construction` | asset_type: [svg, html, component, react_page, style_guide, image] |
| `construction.stroke` | `{value > 0, unit}` icon stroke width | SVG: yes; raster: judge | generation constraint | same |
| `construction.grid` | `{columns: int ≥ 1, gutter: {value, unit}}` | HTML/component: yes (CSS scan); else judge | generation constraint | asset_type: [html, component, react_page, style_guide] |
| `construction.spacing` | base unit `{value, unit}` (4/8-pt grid) | partially | generation constraint + `fail_signals` | same |
| `construction.button` | prose checklist + optional `{height, padding, radius_ref}` | judge-only (raster); HTML scannable | generation constraint; boolean check for must-have states if declared | same |
| `construction.card` | prose checklist + optional value block | same | same | same |
| `construction.icon` | style enum `outline \| filled \| duotone` + stroke ref | SVG: yes; raster: judge | generation constraint + choice check (suitability-style, §6.3) | same |

Scored dimension: `rubric.construction` (§4.6) consumes these as fail signals.

### 4.5 Imagery rules (`imagery`)

| Rule key | Value / validation | Offline? | Compiles to | Default gate |
|---|---|---|---|---|
| `imagery.style` | prose + optional enum tags (`flat`, `photoreal`, `isometric`, `hand_drawn`, …) | **judge-only** | generation constraint + anchors of `rubric.imagery` | modality: [image, video] |
| `imagery.light` | prose ("honest light, no lens flare") | judge-only | generation constraint | same |
| `imagery.subject` | prose must-have subject rules | judge-only | `fail_signals` on relevance criterion | same |
| `imagery.avoid` | list of named patterns (`purple_gradient`, `stock_gloss`, `watermark`, `extra_limbs`) | judge-only (raster); `watermark` partially offline for SVG text | boolean checks → `reject_if` → noul | same |
| `imagery.photoreal` | boolean allow flag | judge-only | scored dimension `rubric.photoreal` (suppressible — the mockup's prompt-layer suppress, §7) | asset_type: [image, video] |

### 4.6 Rubric (`rubric`)

The rubric facet is the **scored dimensions themselves**. Each
`rubric.<criterion>` is a nested `section` with `attrs.scored: true`, exactly
one `anchor_set` child `rubric.<criterion>.anchors`, and optional `check`
children. Base dimensions proposed for the media house rubric:

| Dimension id | What it grades | Default weight | severity_floor | Default gate |
|---|---|---|---|---|
| `rubric.legibility` | text crisp, readable, min sizes honored | 0.20 | **P0** (⇒ required_pass, §6.4) | text-bearing assets |
| `rubric.brand_voice` | copy matches tone/examples | 0.20 | P1 | copy-bearing assets (media-workbench-v2.md:94) |
| `rubric.construction` | element rules honored | 0.15 | P2 | constructed assets |
| `rubric.imagery` | imagery style/light/subject | 0.15 | P2 | modality [image, video] |
| `rubric.photoreal` | photorealism only where allowed | 0.10 | P2 | asset_type [image, video] |
| `rubric.relevance` | brief coverage (existing catalog criterion, eval-criteria-catalog.md:29-31) | 0.20 | P0 | all |

Weights are relative among siblings (RUBRIC-SPEC.md:52) and need not sum to 1
— `build_score` normalizes by Σw (MT eval.rs:925-929), matching EV
`Scoring.weighted_average` (scoring.ex:9-10, 22-48).

The Styles Rubric editor's per-row `inherit | override | disable | append`
(media-workbench-v2.md:79) maps to ops with **no new semantics**:
`inherit` = no op; `override` = `replace`; `disable` = `suppress` (reason
required); `append` = `append_child` (new clause/check) or `amend` (prose).

### 4.7 Snippets (`snippets`)

`snippets.<name>` clauses carry pure prose bodies (no machine fence). They
compile to generation constraints only — never scored. This bridges v1:
`PromptPayload.snippets` already names house snippets composed into
`prompt.system` (MT schema.rs:94-98; preferences.rs:414 `compose`;
media-workbench.md:297-319, `~/.config/media-tool/snippets/*.md`). The style
compiler emits the composed snippet text through the same path; the v1
`preferences:` cascade (media-workbench.md:321-370) keeps owning **provider
selection**, while style layers own **appearance/copy/rubric**. No overlap:
preferences patches `service/model/quality/snippets` fields; style layers
patch rubric nodes.

---

## 5. Anchor sets (10 levels, authored)

Every scored dimension carries one `anchor_set` with exactly 10 anchors,
integer scores 0..100 strictly increasing (TRR doc.ex:89-109). Convention:
scores on the decile grid `0, 11, 22, …, 100` is **not** required — any
strictly increasing integers pass; the house base uses `0, 10, 20, …, 90, 100`
for readability. Anchor ids are lower_snake segments unique within the set.

Example — `palette.anchors` (abridged; full 10 in the base doc fixture):

```yaml
id: palette.anchors
kind: anchor_set
attrs: {weight: 0, severity_floor: null, scored: false, applies_to: {}}
anchors:
  - {id: absent,    label: "Palette absent or wrong brand entirely", score: 0}
  - {id: off_brand, label: "Recognizably off-brand colors dominate", score: 10}
  # … 8 more, strictly increasing …
  - {id: exact,     label: "All roles exact; must-use present; nothing avoided", score: 100}
```

Compilation (§6.1) maps `anchor.score / 100` → `ScoreLevel.score` and
`anchor.label` → `ScoreLevel.label` verbatim.

---

## 6. Compilation into the judge wire and EvalSection

Target types are **existing, unchanged**: `EvalSection`/`EvalCriterion`
(MT schema.rs:240-294), `judge::Rubric`/`Question` (judge/mod.rs:296-302,
system_one.rs:44-56). The compiler lives in new `style::compile` (companion
§9); it modifies none of those files.

### 6.1 Scored section → one `score` question

For each non-suppressed section with `attrs.scored: true` and an `anchor_set`
child, filtered by `applies_to` against the asset context:

- criterion name = section id with dots → underscores? **No** — keep the id
  verbatim as the criterion name (`rubric.legibility`); `EvalSection.criteria`
  is a `HashMap<String, _>` (schema.rs:249) and the wire id is
  `criterion:<name>` (judge/mod.rs:325). Dots are legal in wire ids (the id
  grammar only constrains node ids, and the criterion name *is* the node id).
- `EvalCriterion.weight` = `attrs.weight` verbatim (normalization happens in
  `build_score`, eval.rs:912-929).
- `EvalCriterion.description` = section title + prose body (fences stripped).
- `EvalCriterion.fail_signals` = union of fail-signal lists contributed by
  facet rules that name this dimension (§4 tables) + `check`-derived signals.
- Levels: the 10 anchors → `ScoreLevel { score: anchor.score as f64 / 100.0,
  label: anchor.label }`. **Scale matters:** `judge::score_result` clamps
  `expected_score` to 0..1 then ×10 (judge/mod.rs:385-392), so levels must be
  on 0..1 — dividing the 0..100 anchor score by 100 is the required mapping.
  (The stock `build_rubric` instead synthesizes index/9 levels,
  judge/mod.rs:318-323; the style compiler supplies authored anchors instead,
  constructing `judge::Rubric` directly — its fields are public.)
- Wire legend must equal these labels exactly or the answer is rejected
  (system_one.rs:578-589).

### 6.2 Boolean check → `reject_if` → `noul`

Each non-suppressed `check` with `type: boolean` (and each `palette.avoid` /
`imagery.avoid` / `voice.banned_words` rule, which the base doc models as
boolean checks) contributes its `question` text to `EvalSection.reject_if`.
The stock builder turns each entry into a `reject:NN` noul question
(judge/mod.rs:332-339); a true answer is a reject hit and fails the gate
(judge/mod.rs:395-402; eval.rs:188-191). Offline-measurable rejects (banned
words, hex avoids in SVG) additionally run as structural gates so they fail
even when the judge is unreachable — mirroring the existing structural reject
path (quality-selection-and-eval.md:120).

### 6.3 Choice check → suitability-style `choice` question (outside the weighted gate)

`EvalSection` has **no choice semantics** (schema.rs:240-259; the gate is
weighted-score + required + rejects only, eval.rs:172-194). A `check` with
`type: choice` therefore compiles to a standalone `Question::Choice`
(system_one.rs:46, ≤255 options enforced at :166-170) used for
suitability/classification verdicts (the R2 four-outcome pattern,
media-workbench-v2.md:61-62), **not** into `EvalSection`. This is a deliberate
boundary: nothing in the existing gate can consume a choice answer, and
`score_result` ignores non-Score/non-Noul answers (judge/mod.rs:383-402).

### 6.4 `required_pass` and `reject_if` conventions (EvalSection semantics unchanged)

- `required_pass` = names of scored dimensions whose `attrs.severity_floor ==
  "P0"`. Rationale: severity_floor is "the minimum severity a finding cited
  against this node may carry" (RUBRIC-SPEC.md:53); a dimension whose
  violations are always P0 must individually pass. This reuses an existing
  attr with zero contract change (assumption A3; alternative OQ3).
- `pass_threshold` is **not** a node attr — it stays on `EvalSection`
  (schema.rs:243, default 0.7 at :263-265), supplied by the prompt file or the
  style stack's compile config. The contract has no threshold field; do not
  invent one in the doc.
- `reject_if` = boolean-check questions (§6.2) + prompt-file entries (existing
  behavior preserved; the compiler merges, prompt-file entries last).
- `max_attempts`, `mode`, `visual` remain prompt-file-owned (schema.rs:245,
  255-258); style layers never set them.

### 6.5 Generation-time constraints

Non-suppressed clause prose (all facets, fences stripped) renders in document
order into the system-prompt text — the same markdown render evalonomi serves
(EV compose.ex:156-183, 387-444; suppressed subtrees omitted at :387-394).
The Rust port implements this renderer byte-compatibly for the CLI; the app
may use the server's `preview.redline` when online (companion §7). Machine
fence values additionally become hard constraints where the provider supports
them (e.g. palette hex → provider style hints); that mapping is
provider-specific and lives in `style::compile`, not in the contract.

### 6.6 `applies_to` gating

At compile time the asset context is `{modality, asset_type, surface,
audience}` derived from `PromptMeta` (schema.rs:300-324) + output formats +
the request's usage field (media-workbench-v2.md:57). A node is included iff
every non-empty axis contains the context value (RUBRIC-SPEC.md:55). Gating
happens **after** compose (the composite is asset-agnostic; the same composite
serves every asset of the project) and **before** question building — so
`rubric.brand_voice` is only scored when the asset actually contains copy
(media-workbench-v2.md:94). Suppressed nodes are excluded regardless
(EV compose.ex:272-285; RUBRIC-SPEC.md:110).

---

## 7. Worked example — the `codefre.sh` project layer

Source of values: the approved S1 mockups
(mw-screen-styles.media.prompt:19-22; mw-screen-styles-composite.media.prompt:17-24).

### 7.1 Palette and computed contrast (offline, verified)

Roles: canvas `#0F1115`, ink `#F2F0EB`, accent `#FF6B4A`, teal `#2EC4B6`,
muted `#6B7280`. WCAG 2.x ratios (relative luminance, `(L_hi+0.05)/(L_lo+0.05)`),
computed this session and matching the mockup:

| Pair | Ratio | WCAG verdict |
|---|---|---|
| ink / canvas | 16.59:1 | AAA (≥7) |
| teal / canvas | 8.72:1 | AAA |
| accent / canvas | 6.71:1 | AA (≥4.5), not AAA |
| muted / canvas | 3.91:1 | AA-large only (≥3, <4.5) |
| ink / accent | 2.47:1 | **Fail** (<3) |

These are **edit-time offline measurements** (Styles screen live checker,
media-workbench-v2.md:76) and **grade-time offline gates** for SVG/HTML
assets. For raster assets the same pairs are judge-assisted (the judge sees
the rendered image, not hex values) — the ratio table itself is always
computable from the palette definition regardless of asset type.

### 7.2 Project layer ops (`.media/rubric.yaml`, excerpt — full file in companion §3)

```yaml
ops:
  # palette.accent: House #C9A227 → Project #FF6B4A   (replace = value change)
  - op: replace
    target: palette.accent
    body: |
      Primary accent — CTAs, links, emphasis. Must appear in every hero.

      ```media-style
      value: "#FF6B4A"
      ```
  - op: replace
    target: palette.must_use
    body: |
      The accent role must be visibly present.

      ```media-style
      value: [accent]
      ```
  - op: replace
    target: palette.avoid
    body: |
      No purple gradient meshes.

      ```media-style
      value: [{name: purple_gradient, match: purple_gradient}]
      ```
  # rubric.brand_voice weight 0.20 → 0.15 (amend = attrs merge, prose append)
  - op: amend
    target: rubric.brand_voice
    attrs: {weight: 0.15}
    body: "codefre.sh copy is dry and precise; understate the claim."
```

### 7.3 Compiled rubric criteria (the mockup's "3 rubric criteria" for palette)

| Criterion | Kind | Weight | Required? | Levels / trigger | Offline part |
|---|---|---|---|---|---|
| `palette_fidelity` | score | 0.30 | no | 10 authored anchors; fail_signals: "accent #FF6B4A absent", "off-brand colors dominate" | must-use hex scan (SVG/HTML), pixel histogram (raster, best-effort) |
| `palette_contrast` | score | 0.20 | no | 10 anchors keyed to the ratio table; fail_signals: "text below 4.5:1 on canvas", "ink on accent (2.47:1)" | ratio gate for SVG/HTML; edit-time table always |
| `palette_harmony` | score | 0.10 | no | 10 anchors, judge-only gestalt | — |
| `reject: purple gradient` | noul | — | gate | "Answer true if the output uses a purple gradient mesh" | judge-only (raster) |

Plus the project's scored dimensions from §4.6 with the amended
`rubric.brand_voice` weight 0.15. Weighted gate example: with only the three
palette criteria active (weights 0.30/0.20/0.10), `build_score` normalizes by
Σw = 0.60 (eval.rs:925-929) — relative weights behave identically at any
scale, which is why the [0,1] contract weights need no rescaling.

### 7.4 Judge wire (one score question, abridged)

```json
{
  "type": "score",
  "instructions": "Grade the output against this criterion: \"Palette fidelity …\". Pick the rubric level (0 = total failure, 9 = excellent) that best matches. Any of these fail signals pushes the grade toward the lowest levels: accent #FF6B4A absent; off-brand colors dominate.",
  "criteria": ["Palette absent or wrong brand entirely", "…8 labels…", "All roles exact; must-use present; nothing avoided"]
}
```

10 labels ⇒ passes `MAX_SCORE_LEVELS` (system_one.rs:21, 171-175); the
`criteria` array is the ordered-label form (system_one.rs:183-186); expected
score remaps through Σp·(anchor.score/100) (system_one.rs:617-621) into the
0..1 clamp of `score_result` (judge/mod.rs:385-392).

### 7.5 Provenance chips (Grade v2)

`Composite.provenance["palette.accent"]` =
`[base v1, replace by project:codefre_sh v1]` → chip "Project", trail
"House #C9A227 → Project" (mockup row 1). The chip is literally the provenance
entry list (media-workbench-v2.md:129; EV compose.ex:369-383).

---

## 8. Measurable-offline vs judge-only summary

| Offline (deterministic, no model) | Judge-only |
|---|---|
| WCAG contrast ratios from palette hex (§7.1, verified) | tone / voice fit |
| hex validity, role resolution, must-use hex scan (SVG/HTML) | composition, hierarchy, harmony |
| banned-word substring match | photorealism, imagery style/light |
| radius/stroke/grid/min-size scans (SVG/HTML/CSS) | raster construction conformance |
| viewBox presence, SVG well-formedness (existing catalog criterion, eval-criteria-catalog.md:47) | relevance/gestalt brand fit |
| duration/aspect/silence (existing structural path, quality-selection-and-eval.md:115-118) | motion quality |

Rule of thumb: **anything derivable from the style definition or from
text-scannable output is offline; anything requiring perception of a raster
or semantics of prose is judge-only.** Offline gates run at rung 5 of the
degrade ladder too (companion §7) — they need no server and no model.

---

## 9. Open questions (for the coordinator; ledger owns the answers)

- **OQ1** Scope naming: new `project` scope vs reusing `repo` (companion §6,
  Disagreements D1). Recommendation: propose `project` in v2; interim `repo`.
- **OQ2** Machine values: fenced `media-style` block in `body` (this doc) vs a
  v2 node `value` field. Recommendation: fence now, revisit after the editor
  ships.
- **OQ3** `required_pass`: `severity_floor == P0` convention (this doc) vs a v2
  `required` attr. Recommendation: convention now.
- **OQ4** `audience` as a new axis vs reusing `demographic`. Recommendation:
  new axis, shared vocabulary (§3.5 C3).
- **OQ5** Audio style rules (`sound` facet) deferred — structural-only audio
  eval today. Confirm deferral.

These are design choices, not contract disagreements; the code-level
agreement between TRR and EV is verified (§ header). The companion doc carries
the doc-vs-doc tensions (ladder ordering, mockup id grammar) with citations.