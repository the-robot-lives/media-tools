# Media style layers — `.media/rubric.yaml` and the offline compose port

Status: **PROPOSAL** (design prerequisite for ledger Q3, approved 2026-11-11).
Docs only — no code changes. Companion: `media-taxonomy-v2.md` (facets, rule
keys, judge compilation). Session: `media-style-layers-design`
(fbdee931-b240-4dfd-a86d-8f217f296a0e). Date: 2026-11-11.

Decision being implemented (media-workbench-v2.md:112, :217): **evalonomi is
the source of truth** for layered rubrics; media-tools consumes the same
contract via a repo `.media/rubric.yaml` and an **offline Rust compose port**.
This doc specifies the file format, the port, the checksum interop, the
degrade ladder, sync/conflict rules, module layout, and tests.

Citation roots (same as companion):

- **TRR** = `Projects/the-robot-reviews`, branch `epic.layered-eval`, read via
  `git show` (never checked out, no worktree). Contract modules:
  `app/lib/trr_site/rubric/{doc,node,layer,op,composite,canonical,client}.ex`;
  spec `docs/contracts/RUBRIC-SPEC.md`; fixtures `docs/contracts/fixtures/`.
- **EV** = `Projects/evalonomi.com`, `app/backend/lib/codefresh/rubrics/`,
  `app/backend/lib/codefresh_web/`. Rubrics tree + layers migration verified
  byte-identical to `origin/main` (head `6d32005`, #71). Local `main` ref is
  stale — all citations are valid as `origin/main`.
- **MT** = `Projects/media-tools` (this repo, `develop`).

**Interop finding (verified):** the six TRR contract modules and EV's mirrors
are byte-identical modulo namespace (`TrrSite.Rubric.*` ↔
`Codefresh.Rubrics.*`) and one moduledoc sentence (TRR op.ex:15). **No
semantic disagreement exists between the codemoshiach contract and
evalonomi's implementation** at these heads. The tensions recorded in §10 are
doc-vs-doc and mockup-vs-contract, not implementation-vs-contract.

---

## 1. What is reused verbatim (zero reinvention)

| Piece | Reused from | Citation |
|---|---|---|
| Doc/Node/Layer/Op/Composite shapes + validation | contract v1.1 | TRR doc.ex, node.ex, layer.ex, op.ex, composite.ex |
| Compose algorithm (select → apply → provenance) | EV engine | EV compose.ex:80-84, 187-383 |
| Canonical JSON + sha256 | contract | TRR canonical.ex:13-44 |
| Ops semantics (replace/amend/insert/append/delete/suppress; unknown target = error; no unsuppress) | contract | TRR op.ex:114-209; RUBRIC-SPEC.md:103-123 |
| Scope precedence + per-scope highest-enabled-version selection | contract | TRR layer.ex:15-35, 72-73; EV compose.ex:187-193 |
| HTTP contract (GET compose + ETag/304, PUT repo layer + If-Match, unchanged ⇒ 200) | EV controller | EV rubric_layer_controller.ex:31-50, 90-102, 116-129, 244-262; RUBRIC-SPEC.md:137-154 |
| Immutable layer rows (only `enabled` mutable; delete = disable) | EV schema | EV rubric_layer.ex:7-8, 79-80; controller:104-112 |
| Eval gate semantics (weighted/required/reject) | MT, unchanged | MT eval.rs:172-194, 900-959 |

New work is confined to: the media taxonomy (companion), the repo-file
binding (§3), the Rust port (§9), the ladder's media rungs (§7), and the
compile step from composite → `EvalSection` + judge questions (companion §6).

## 2. Compose semantics — faithful pseudocode

Port target: EV `compose.ex`. Every step cites its source; the Rust port must
match behavior, not just output shape.

```text
compose(base, layers, ctx):                          # compose.ex:80-84
  selected = select(layers, ctx)                     # :187-193
  (doc, prov) = build(base, selected)                # :228-243
  return assemble(base, doc, prov, selected, ctx)    # :245-261

select(layers, ctx):                                 # :187-193
  keep = [l for l in layers if l.enabled and applies?(l, ctx)]
  # applies?/scope_match? (:195-213): a nil ctx matches no scoped layer;
  # scope_key fields must equal the ctx pins (layer.ex:26-35)
  groups = group_by(keep, (l.scope_kind, l.scope_key))
  winners = [max_by(g, version) for g in groups]     # highest enabled version
  return sort_by(winners, sort_key)                  # {rank, version, checksum}
                                                     # layer.ex:72-73

build(base, selected):                               # :228-243
  doc = base.doc
  prov = { base.id: [ {scope_kind: "default", scope_key: {},
                       op: "base", layer_version: base.version} ] }
  for layer in selected:
    (doc, prov) = apply_ops(doc, prov, layer)
  return (doc, prov)

apply_ops(doc, prov, layer):                         # :289-301
  for (i, op) in enumerate(layer.ops):
    validate_op(op, doc)          # unknown target ⇒ ERROR {code, id, op_index}
                                  # op.ex:119-127 — never a silent skip
    doc = apply(op, doc)          # :318-343, below
    Doc.validate(doc)             # full doc re-validation after EVERY op
    prov = record(prov, op, layer)                     # :369-383
  return (doc, prov)

apply(op, doc):                                      # :318-343
  replace:      put_present(target, op.node)         # :318-323, :354-355
                # kind restrictions: op.ex:144-157
  amend:        node.attrs = merge_attrs(node.attrs, op.attrs)   # :357-363
                # Map.merge; applies_to merged PER AXIS (axis-agnostic)
                node.body = append_body(node.body, op.body)      # :365-367
                # existing <> "\n\n" <> body (prose appends, never replaces)
  insert_after / insert_before / append_child:
                insert op.node; parent-prefix + leaf rules op.ex:161-183;
                duplicate-id / anchor-clash checks op.ex:189-209
  delete:       remove target subtree (ids keep provenance entries)
  suppress:     node.suppressed = {reason: op.reason}  # node.ex:250-253
                # node STAYS in doc; no unsuppress in v1 (RUBRIC-SPEC.md:123)

record(prov, op, layer):                             # :369-383
  ids = Doc.ids([op.node]) if op is insert else [op.target]
  for id in ids: prov[id].append({scope_kind, scope_key, op, layer_version})
  # entries oldest-first; inserts record the WHOLE subtree

assemble(base, doc, prov, selected, ctx):            # :245-261
  generated_at = ctx.generated_at || utc_now() truncated to second  # :247-248
  base_ref = {rubric: base.rubric, version: base.version,
              checksum: base.checksum || sha256(canonical(Doc.to_map(base.doc)))}
                                                     # :252, :40
  layers_used = [layer_ref(l) for l in selected]     # :41-46, :263-270
  anchor_sets = collect anchor_sets, SKIPPING suppressed subtrees  # :272-285
  composite = {base, doc, provenance, layers_used, generated_at, anchor_sets}
  composite.checksum = sha256(canonical(
      Map.take(composite, ["base","doc","provenance","layers_used"])))
                                                     # composite.ex:108-115
  return composite
```

Consequences the port must preserve:

1. **Checksum excludes `generated_at` and `anchor_sets`** (composite.ex:15,
   108-115) — the same inputs always hash identically regardless of when they
   were composed. This is what makes rung-2 caching (§7) sound.
2. **Suppression is exclusion, not deletion**: suppressed nodes remain in
   `doc` (and in the checksum) but are omitted from `anchor_sets`
   (compose.ex:272-285), from markdown render (:387-394), and therefore from
   scoring. `delete` removes; `suppress` hides. No unsuppress (RUBRIC-SPEC.md:123).
3. **Per-op validation**: an invalid intermediate state fails the whole
   compose with `{code, id, op_index}` (compose.ex:289-301) — the port must
   report the same error triple so UI redlines can point at the offending op.
4. **Preview** (compose.ex:94-122): a draft Layer replaces the same-scope
   winner regardless of ctx pins; bare ops become a `pr`-scope draft v1 with
   repo `"preview/draft"`, pr 1. The media port exposes the same call for the
   Styles editor's live preview; collection/prompt drafts use their own
   client-only scope kinds (§6).
5. **Render**: markdown render omits suppressed subtrees (compose.ex:387-394);
   the redline renders a Deleted block for removed ids (:473-486). The Rust
   renderer (§9 `render.rs`) must be byte-compatible for CLI output.

## 3. `.media/rubric.yaml` — format and full worked example

### 3.1 Format

Modeled on the contract's repo-layer fixture (TRR
`docs/contracts/fixtures/trr-rubric.yaml`: `version`, `rubric.slug`, `pins`,
`ops`). The file holds **one layer — the project layer**. House lives
server-side (org scope); collection and prompt layers are client-only (§6)
and never appear in this file.

```yaml
# .media/rubric.yaml — project layer, committed with the workspace
version: 1                    # layer version, integer ≥ 1 (migration:38)
rubric:
  slug: media-style           # the media rubric, NOT code-review (companion A1)
pins:                         # default asset context for server-layer selection
  brand: codefre_sh           # v2 axes (companion §3); interim mapping §6
  asset_type: image
  surface: landing_hero
  audience: developer_tool
ops: [ ... ]                  # contract ops, complete attrs on every payload
```

Rules:

- `ops` payloads carry **complete attrs** (`weight`, `severity_floor`,
  `scored`, `applies_to` all present — TRR op.ex:211-214), even for `amend`.
- Node ids obey `^[a-z0-9_]+(\.[a-z0-9_]+)*$` (TRR doc.ex:15). The mockup's
  `rubric.brand-voice` is **invalid** (hyphen); the id is `rubric.brand_voice`
  (§10 D3). UI may display hyphens.
- Rule values ride in fenced `media-style` blocks inside clause bodies
  (companion §4.0). Value changes use `replace`; `amend` appends prose
  (`"\n\n"`, compose.ex:365-367) and merges attrs — amending a value block
  would duplicate the fence, which the compiler rejects.
- The server recomputes the layer checksum on publish and **ignores any
  client-supplied checksum** (EV rubric_layer.ex:62-77, 96-124). The local
  port must compute the identical value (§4) or `If-Match` will always 412.
- Scope is derived, not declared: project key from the workspace identity
  (interim: git remote `owner/name`, TRR layer.ex:148-149). An explicit
  `scope:` override is a v2 convenience, not needed for Phase 0e.

### 3.2 The four layers (codefre.sh)

Values from the approved mockups (mw-screen-styles.media.prompt:19-22;
mw-screen-styles-composite.media.prompt:17-24). Base doc = bundled
`media-style` default (abridged to the nodes this example touches).

**Base doc (bundled default, excerpt).** `palette.accent` = `#888888`
(neutral), `construction.radius` = **8**, `type.headline` = system default,
`voice.tone` = `["neutral"]`, `rubric.legibility` weight 0.20 /
severity_floor null, `rubric.brand_voice` weight **0.20**, `rubric.photoreal`
scored section with 10 anchors.

**House layer — server-stored, scope `org`, key `noizu` (shown as YAML):**

```yaml
version: 1
rubric: {slug: media-style}
scope: {kind: org, key: {org: noizu}}
ops:
  - op: replace
    target: palette.accent
    node:
      id: palette.accent
      kind: clause
      attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}}
      body: |
        House accent — warm gold.

        ```media-style
        value: "#C9A227"
        ```
  - op: replace
    target: type.headline
    node:
      id: type.headline
      kind: clause
      attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}}
      body: |
        Headlines set in SF Pro Display Semibold.

        ```media-style
        value: "SF Pro Display Semibold"
        ```
  - op: amend
    target: rubric.legibility
    attrs: {weight: 0.20, severity_floor: P0, scored: true, applies_to: {}}
    # P0 ⇒ required_pass (companion §6.4); weight unchanged at 0.20
```

**Project layer — `.media/rubric.yaml` (the committed file):**

```yaml
version: 1
rubric: {slug: media-style}
pins: {brand: codefre_sh, asset_type: image, surface: landing_hero, audience: developer_tool}
ops:
  - op: replace
    target: palette.canvas
    node: {id: palette.canvas, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Dark canvas.\n\n```media-style\nvalue: \"#0F1115\"\n```"}
  - op: replace
    target: palette.ink
    node: {id: palette.ink, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Warm off-white ink.\n\n```media-style\nvalue: \"#F2F0EB\"\n```"}
  - op: replace
    target: palette.accent
    node: {id: palette.accent, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Coral accent — CTAs, links, emphasis.\n\n```media-style\nvalue: \"#FF6B4A\"\n```"}
  - op: replace
    target: palette.teal
    node: {id: palette.teal, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Secondary teal.\n\n```media-style\nvalue: \"#2EC4B6\"\n```"}
  - op: replace
    target: palette.muted
    node: {id: palette.muted, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Muted gray — large text only (3.91:1).\n\n```media-style\nvalue: \"#6B7280\"\n```"}
  - op: replace
    target: palette.must_use
    node: {id: palette.must_use, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Accent must be visibly present.\n\n```media-style\nvalue: [accent]\n```"}
  - op: replace
    target: palette.avoid
    node: {id: palette.avoid, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "No purple gradient meshes.\n\n```media-style\nvalue: [{name: purple_gradient, match: purple_gradient}]\n```"}
  - op: replace
    target: voice.tone
    node: {id: voice.tone, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Plain and confident.\n\n```media-style\nvalue: [plain, confident]\n```"}
  - op: replace
    target: construction.radius
    node: {id: construction.radius, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Project corner radius.\n\n```media-style\nvalue: 10\nunit: pt\n```"}
  - op: amend
    target: rubric.brand_voice
    attrs: {weight: 0.15, severity_floor: P1, scored: true, applies_to: {}}
    body: "codefre.sh copy is dry and precise; understate the claim."
```

**Collection layer — client-only, scope `collection`, key `landing_q4`
(in-app or `.media/collections/landing_q4.yaml`, never synced):**

```yaml
version: 1
rubric: {slug: media-style}
scope: {kind: collection, key: {collection: landing_q4}}
ops:
  - op: replace
    target: construction.radius
    node: {id: construction.radius, kind: clause,
           attrs: {weight: null, severity_floor: null, scored: false, applies_to: {}},
           body: "Q4 landing cards run softer.\n\n```media-style\nvalue: 12\nunit: pt\n```"}
```

**Prompt layer — client-only, scope `prompt`, key `hero-001` (inline in the
`.media.prompt` style block or in-app, never synced):**

```yaml
version: 1
rubric: {slug: media-style}
scope: {kind: prompt, key: {prompt: hero-001}}
ops:
  - op: suppress
    target: rubric.photoreal
    reason: "flat vector hero; photorealism does not apply"
```

### 3.3 Expected composite (the Styles composite screen, row by row)

Compose order: base → org(noizu) v1 → project(codefre_sh) v1 →
collection(landing_q4) v1 → prompt(hero-001) v1 (§6 ranks).

| Row | Final value | Chip | Provenance trail (oldest-first) |
|---|---|---|---|
| `palette.accent` | `#FF6B4A` | Project | base `#888888` → org replace `#C9A227` → project replace `#FF6B4A` |
| `type.headline` | SF Pro Display Semibold | House | base → org replace |
| `voice.tone` | plain, confident | Project | base → project replace |
| `construction.radius` | 12 pt | Collection | base **8** → project replace **10** → collection replace **12** |
| `rubric.legibility` | weight 0.20, **required** | House | base → org amend (severity_floor P0 ⇒ required_pass) |
| `rubric.brand_voice` | weight **0.15** | Project (amend) | base 0.20 → project amend 0.15 + appended prose |
| `rubric.photoreal` | suppressed | Prompt | base → prompt suppress; node stays in doc, excluded from anchor_sets/render/scoring |

The radius trail **8 → 10 → 12** is exactly the mockup's
(mw-screen-styles-composite.media.prompt:21): base default 8 (House inherits
it), Project 10, Collection 12. The `brand_voice` amend is the mockup's
0.20 → 0.15 (:23, id corrected per §10 D3). The footer chip "evalonomi ·
checksum match" (:24) is rung 1 of the ladder (§7): the locally computed
composite checksum equals the server's.

Provenance entries are `{scope_kind, scope_key, op, layer_version}`
(composite.ex:34-39); the base seed is `{scope_kind: "default", scope_key: {},
op: "base", layer_version: base.version}` (compose.ex:228-243). Chips render
the last entry's scope; trails render the value-affecting entries.

## 4. Checksum interop — byte-for-byte with evalonomi

Three checksums, all `sha256(canonical(term))` lowercase hex
(TRR canonical.ex:19-21):

| Checksum | Hash input (exact keys) | Source |
|---|---|---|
| Layer | `{scope_kind, scope_key, version, ops}` — the stored `checksum` field is set to nil/omitted before hashing | TRR layer.ex:141-144; EV rubric_layer.ex:96-124 |
| Base | supplied by server, else `Doc.to_map(base.doc)` | EV compose.ex:252 |
| Composite | `Map.take(composite, ["base","doc","provenance","layers_used"])` — **only these four keys**; `generated_at` and `anchor_sets` excluded | TRR composite.ex:15, 108-115 |

Canonical JSON rules (TRR canonical.ex, verified against source this session):

1. Structs → plain maps first (:23).
2. Object keys stringified (atom keys → strings, :43-44) and **sorted by byte
   order** (:25-30, `Enum.sort_by` + `Jason.OrderedObject`).
3. No insignificant whitespace; UTF-8 left unescaped — the output of
   `Jason.encode!/1` with defaults (:15).
4. Lists keep their order (:32) — provenance entry order is therefore
   hash-significant.
5. Floats: if `float == Float.round(float)` and `abs(float) < 1.0e15` →
   integer (`1.0` → `1`); otherwise the float passes to Jason (:34-36).
6. Atoms other than `nil`/`true`/`false` → strings (:38-39); `nil`, `true`,
   `false` pass through (:41). This is why Elixir struct output and decoded
   JSON hash identically (moduledoc :6-10).

Node serialization (`to_map`, TRR node.ex:116-130): `id`, `kind`, `attrs`,
`children` always emitted; optional fields omitted when nil. The exact
`attrs` shape is pinned by the golden fixtures (§8) — the port reproduces the
fixture bytes, not a guess.

**Rust implementation requirements:**

- `BTreeMap<String, Value>` for objects (byte-order sort falls out);
  ordered `Vec` for arrays; a custom serializer emitting compact JSON with
  unescaped UTF-8.
- Integral-float rule exactly as :34-36 (`f == f.round() && f.abs() < 1e15`
  → emit as integer).
- **Non-integral float rendering must match Jason, not ryu.** Jason encodes
  floats via Erlang's shortest round-trip form (`:erlang.float_to_binary(f,
  [:short])`), whose exponent notation differs from ryu's (e.g. Erlang
  `1.0e-5` vs ryu `1e-5`). This is the single highest-risk interop detail
  (§10 D4); golden float vectors are mandatory before any sync ships.
- `sha2` + lowercase hex (`hex` crate). Neither dependency exists in
  Cargo.toml today (serde_yaml 0.9, serde_json 1, reqwest 0.12, tokio 1 are
  present); adding them is implementation-time work (§9), not this task.

**Pinned anchor:** the contract's worked example composite checksum is
`5f37248d486de6d69236d73bfb6a806890edbaef07cf7283fdea2c04c62f9bc6`
(RUBRIC-SPEC.md:201). The Rust port reproducing this value from the shared
fixtures is the acceptance gate for the port.

## 5. Sync and conflict model — nothing silently overwritten

Server contract (EV rubric_layer_controller.ex; RUBRIC-SPEC.md:137-154):

- **Read:** `GET /rubrics/:slug/compose` with ctx pins → composite; `ETag` =
  composite checksum; `Cache-Control: private, max-age=60`; `If-None-Match`
  ⇒ 304 when unchanged (controller:31-50).
- **Write:** `PUT /rubrics/:slug/layers/repo` with the layer body
  (controller:90-102). `If-Match` handling (controller:244-262):
  - header absent ⇒ unconditional write;
  - `*` ⇒ allowed only if a current layer exists;
  - exact checksum of the current highest-enabled version ⇒ proceed;
  - anything else ⇒ **412 precondition_failed**.
- **Publish semantics** (controller:116-129): canonically identical ops ⇒
  **200 "unchanged"** (no new version); otherwise a new immutable version row
  ⇒ **201** + LayerEvents "published". Layer rows are immutable except
  `enabled` (rubric_layer.ex:7-8, 79-80); delete = disable
  (controller:104-112). Unique per `(rubric_id, scope_kind, scope_key,
  version)` (migration:47-50).
- The server **recomputes** the checksum and ignores the client's
  (rubric_layer.ex:62-77, 96-124) — a client cannot publish a layer whose
  stated checksum disagrees with its content.

Client rules (media-tools):

1. Every sync PUT carries `If-Match: <last-known layer checksum>` — the
   checksum the client last saw from the server (or computed locally for a
   first publish, using §4). The TRR reference client gates `put_repo_layer`
   the same way (client.ex:43-48).
2. **412 ⇒ conflict, never auto-merge.** UI shows a redline of local ops vs
   the new remote version (the preview/redline machinery, compose.ex:94-122,
   473-486) and offers: *rebase* (re-apply local ops onto the new remote
   version, bump local version) or *keep local* (stay offline until the user
   resolves). No silent overwrite in either direction.
3. **Unchanged ⇒ 200 noop** is surfaced as "already in sync", not an error.
4. Offline edits queue locally (the repo file is the durable record); on
   reconnect the client re-reads the server version first, then PUTs with
   the fresh `If-Match`. A version bump by someone else mid-edit therefore
   always lands in the conflict flow, never clobbers.
5. Collection/prompt layers never sync (§6) — they cannot conflict with the
   server by construction.
6. Checksum mismatch between a fetched composite and the locally recomputed
   one (same inputs) is a **port bug alarm**: the UI drops to rung 3 and
   reports the divergence; it never trusts either side silently.

## 6. Scope mapping — v1.1 today, v2 proposal, migration needs

**v1.1 server scopes (seven):** `default`, `org`, `org_demographic`,
`org_category`, `org_language`, `org_category_language`, `repo`
(TRR layer.ex:15-24; EV rubric_layer.ex:25-26; DB CHECK migration
20261111000001_rubric_layers.exs:33-36). `pr` is client-only
(rubric_layer.ex:5; migration:12-14). Precedence:
`default < org < org_demographic < org_category < org_language <
org_category_language < repo < pr` (RUBRIC-SPEC.md:94-99), realized as
`sort_key = {rank, version, checksum}` (layer.ex:72-73).

**v2 proposal for the `media-style` rubric** (companion §3.4):

```
default < org (house) < org_brand < org_asset_type < project < collection < prompt
```

| Media scope | Storage | scope_key | v1.1 interim |
|---|---|---|---|
| `default` | bundled base doc | — | unchanged |
| `org` (house) | server | `{org}` | unchanged — works today |
| `org_brand` | server (v2) | `{org, brand}` | deferred; house-wide rules only |
| `org_asset_type` | server (v2) | `{org, asset_type}` | deferred |
| `project` | server (v2) | `{project}` | **`repo`** when the workspace has an `owner/name` remote (layer.ex:148-149); else client-only |
| `collection` | **client-only** | `{collection}` | client-only always (like `pr`) |
| `prompt` | **client-only** | `{prompt}` | client-only always |

Proposed ranks: default 0, org 10, org_brand 20, org_asset_type 30,
project 40, collection 50, prompt 60. The v1 demographic/category/language
scopes are simply unused by the media rubric slug — they remain valid for
`code-review`.

**Why Phase 0e works against today's server:** house = `org`, project =
`repo`, collection/prompt client-only. No v2 dependency for the offline port
or the first sync. The v2 additions need, in evalonomi: new `@scope_kinds` +
`scope_key_fields` (rubric_layer.ex), an `ALTER` of the CHECK constraint
(migration:33-36 pattern), the shared JSON Schemas, and the TRR mirror in the
same contract PR (RUBRIC-SPEC.md:5-7). The compose engine itself needs no
change — selection is scope-agnostic (compose.ex:187-213). Naming choice
(`project` vs reusing `repo`) is open question D1.

**Pins:** v1.1 ctx pins are `{category, language, demographic}`
(layer.ex:26-35); media v2 pins are `{brand, asset_type, surface, audience}`
(companion §3.3). Interim: media requests send no v1 pins (org layers apply
org-wide; `scope_match?` with nil ctx matches no scoped layer,
compose.ex:195-213 — so interim server selection is org + repo only, which is
exactly the interim mapping). `applies_to` gating happens at compile time,
not compose time (companion §6.6), so asset-type refinement works offline
even before v2 scopes exist.

## 7. Degrade ladder — five rungs, with UI

| Rung | Source | Behavior | UI |
|---|---|---|---|
| 1 | **Server compose, fresh** | GET compose; ETag matches local checksum; server layers current | green chip "evalonomi · checksum match" (the mockup footer, mw-screen-styles-composite.media.prompt:24) |
| 2 | **Cached composite + checksum** | serve last composite from cache; revalidate with `If-None-Match` (304 refreshes age; 200 replaces). Sound because the checksum excludes `generated_at` (§2.1) | amber chip "cached · 4m ago"; background refresh |
| 3 | **Repo-file compose (offline port)** | local Rust compose: bundled base + last-cached server layers + `.media/rubric.yaml` + collection/prompt layers. Full ops/provenance/checksum fidelity (§2–4) | chip "local compose · server layers as of 10:32"; checksum shown; provenance chips fully functional |
| 4 | **Built-in defaults** | bundled base doc only; no layers applied | gray chip "built-in defaults" + warning "house/project styles not applied" |
| 5 | **Judge off** | no grading; legacy accept path (MT quality-selection-and-eval.md:82-84). Offline gates (§8 measure) still run where the asset is scannable | chip "judge off"; generation proceeds, results marked ungraded |

Rungs 1–2 need the network; 3–5 never do. The ladder resolves per request and
reports its rung to the grade record, so a verdict always states which style
stack produced it. Ordering dispute: see D10.2 — this doc follows the task
brief's order (repo compose **before** built-in defaults); two existing docs
order it differently and must be reconciled before implementation.

## 8. Test strategy — shared golden fixtures + guard-break proofs

### 8.1 Golden fixtures (shared byte-identical with evalonomi)

The contract already ships fixtures in both repos (RUBRIC-SPEC.md §8; TRR
`docs/contracts/fixtures/` == EV `docs/contracts/fixtures/`):
`base-doc.yaml` (178 lines), `layer-org-noizu.yaml` (25), `layer-repo.yaml`
(12), `composite-expected.json` (778), `composite-expected-demographic.json`
(820), `trr-rubric.yaml`. The Rust port copies these **byte-identical** into
`tests/fixtures/style/` (vendored, with a sync script that diffs against the
EV checkout; drift = CI failure).

Acceptance tests:

1. **Canonical vectors:** key ordering, unicode unescaping, integral floats
   (`1.0` → `1`), atom/nil/bool handling, list order — each asserted against
   Elixir-produced expected bytes.
2. **Float vectors (D4):** `0.15`, `2.5`, `1e-5`, `1e15`, `1e16`, `-0.0`,
   `0.1` — byte-equal to Jason's output. These gate any sync work.
3. **Layer checksum:** fixture layers reproduce their stored checksums.
4. **Composite equivalence:** compose(base-doc, [org-noizu, repo], pinned
   ctx) → serialize → **byte-equal** to `composite-expected.json`
   (generated_at pinned via ctx, compose.ex:247-248), and checksum equal to
   the pinned `5f37248d486de6d69236d73bfb6a806890edbaef07cf7283fdea2c04c62f9bc6`
   (RUBRIC-SPEC.md:201). Same for the demographic variant.
5. **Differential harness:** an EV `mix run` script composes arbitrary input
   bundles to JSON; a Rust test runs the same bundles; bytes must match. Run
   on both repos' CI against the same fixture directory.
6. **Media example:** the §3 four-layer codefre.sh bundle gets its own
   expected composite + checksum, computed once by EV and pinned.

### 8.2 Guard-break proofs (a guard is only real if breaking it breaks a test)

| Guard | Break it by… | Test must… |
|---|---|---|
| Checksum coverage | flip one byte of the base doc; reorder two provenance entries; add a key to the hashed map | fail (checksum changes) |
| `generated_at` exclusion | change only generated_at | still pass (checksum unchanged) |
| Integral-float normalization | disable the :34-36 rule in the port | fail golden vectors |
| Unknown target = error | point an op at a missing id | fail with `{code, id, op_index}`, never skip (op.ex:119-127) |
| Suppression semantics | suppress a scored section | node remains in doc + checksum; absent from anchor_sets/render/score |
| Amend append | amend a body | result is `old <> "\n\n" <> new`, not replacement (compose.ex:365-367) |
| Anchor validation | 9 anchors; duplicate ids; non-increasing scores | each rejected (doc.ex:89-109) |
| Complete attrs | omit `applies_to` from an amend payload | rejected (op.ex:211-214) |
| If-Match | PUT with a stale checksum | 412, no write (controller:244-262) |

Each row is written as a paired test: the guard passes on correct input and
**fails on the mutated input** — mutation-verified, per the house
verify-the-thing rule.

## 9. Rust module layout — new files only

All new code under `src/style/`; existing files are consumed through their
public APIs, never edited.

```
src/style/
  mod.rs        — StyleStack entry; re-exports
  canonical.rs  — canonical_json(&Value) -> String; sha256_hex(&str)
  doc.rs        — Doc/Node types + validation   (port of TRR doc.ex/node.ex)
  layer.rs      — Layer, scope kinds, sort_key  (port of layer.ex)
  op.rs         — Op payloads + validation      (port of op.ex)
  compose.rs    — compose/preview/select/apply_ops/provenance (port of compose.ex)
  composite.rs  — Composite, checksum, validate (port of composite.ex)
  repo_file.rs  — .media/rubric.yaml parse/serialize (serde_yaml 0.9, present)
  cache.rs      — composite cache, checksum-indexed (XDG cache dir)
  client.rs     — GET/PUT, ETag/If-Match (reqwest 0.12, present; OAuth-gated §11)
  ladder.rs     — rung resolution (§7)
  compile.rs    — composite → EvalSection + judge::Rubric + system text
                  (companion §6; constructs existing public types directly)
  measure.rs    — offline gates: WCAG ratios, hex scans, banned words
  render.rs     — markdown render, byte-compatible with compose.ex:387-444
```

Public API (sketch):

```rust
pub fn compose(base: &Base, layers: &[Layer], ctx: &Ctx) -> Result<Composite, ComposeError>;
pub fn preview(base: &Base, layers: &[Layer], draft: &Layer, ctx: &Ctx) -> Result<Preview, ComposeError>;
pub fn load_repo_file(path: &Path) -> Result<RepoFile, StyleError>;
pub fn resolve(asset: &AssetCtx, opts: &LadderOpts) -> Resolved;   // rung + composite + source
pub fn compile(c: &Composite, asset: &AssetCtx, cfg: &CompileCfg) -> CompiledStyle;
// CompiledStyle { eval: EvalSection, rubric: judge::Rubric, system_text: String, gates: Vec<Gate> }
```

Reused unchanged: `EvalSection`/`EvalCriterion` (MT schema.rs:240-294),
`judge::Rubric` with public fields (judge/mod.rs:296-302), gate semantics
(eval.rs:172-194). `compile.rs` builds `judge::Rubric` directly with authored
anchor levels (companion §6.1) instead of the stock `build_rubric`
(judge/mod.rs:306-342) — no judge code changes.

**Must NOT modify (this task and the port's first landing):**
`src/eval.rs`, `src/prep.rs`, `src/schema.rs` (another agent owns Phase 2
edits there), `src/judge/mod.rs`, `src/judge/system_one.rs`, every other
existing `src/*.rs`, `Cargo.toml`, `CHANGELOG.md`, `Makefile`.

**Implementation-time exceptions (coordinated, NOT done here):** one line
`pub mod style;` in `src/lib.rs` (module list at lib.rs:19-44), and `sha2` +
`hex` added to `Cargo.toml` (absent today). Both require the coordinator's
go-ahead given the concurrent Phase 2 work.

## 10. Disagreements and open questions

**Verified agreement:** TRR `epic.layered-eval` contract modules ↔ EV
`origin/main` rubrics modules: normalized diff of all six pairs shows only
namespace substitution plus one moduledoc sentence (op.ex:15). No semantic
contract disagreement exists. The items below are doc-vs-doc,
mockup-vs-contract, or implementation hazards — recorded explicitly rather
than silently resolved, per the task brief.

- **D1 — scope naming (OPEN).** New `project` scope vs reusing `repo` for
  media projects. `repo` is regex-bound to `owner/name` (layer.ex:148-149),
  which fits git-backed workspaces but not arbitrary media projects.
  Recommendation: v2 `project`; interim `repo` (§6). Needs evalonomi +
  contract decision.
- **D2 — ladder ordering, three-way (OPEN).** This doc/task brief: server →
  cached → **repo-file compose → built-in defaults** → judge off (§7).
  media-workbench-v2.md:131-138: fresh → ETag → stale → **bundled fallback →
  local Rust compose** (compose last). RUBRIC-SPEC.md:156-167 and TRR
  client.ex:6-10: fresh → revalidate → stale → bundled fallback → **none**
  (no local-compose rung at all; rung 5 is prose-only guidance).
  Recommendation: the brief's order — a local compose honoring the user's
  committed repo layer beats static defaults, and "none" wastes the port.
  Requires a RUBRIC-SPEC §6 amendment + v2 doc correction; flagged for the
  coordinator, not picked silently.
- **D3 — mockup id grammar (resolved by contract, recorded).**
  mw-screen-styles-composite.media.prompt:23 shows `rubric.brand-voice`;
  node ids forbid hyphens (doc.ex:15). Correct id: `rubric.brand_voice`.
  Mockups are design prose, not contract evidence; both proposal docs use
  the legal id. UI display strings may keep hyphens.
- **D4 — float rendering hazard (implementation risk, OPEN until golden
  tests pass).** Canonical encoding delegates non-integral floats to Jason
  (canonical.ex:15, 34-36), i.e. Erlang shortest form; Rust ryu differs in
  exponent notation (`1.0e-5` vs `1e-5`). A naive ryu port would produce
  different checksums for any layer containing such weights. Mitigation:
  §8.1 float vectors + differential harness before sync ships.
- **D5 — evalonomi moduledoc drift (non-semantic, flag upstream).**
  rubric_layer.ex:4 says "six" server scope kinds; `@server_scope_kinds`
  lists seven (:25-26) and the DB CHECK enforces seven (migration:33-36).
  Code is authoritative; the moduledoc should be fixed in evalonomi.
- **OQ1–OQ5** (companion §9): scope naming (=D1), fenced values vs v2 `value`
  field, `required_pass` via severity_floor P0 vs a v2 `required` attr,
  `audience` vs `demographic` axis, audio `sound` facet deferral.

## 11. What remains blocked on evalonomi OAuth (S7+)

Decision context: media-workbench-v2.md:112 (evalonomi = source of truth,
OAuth 2.1 app auth) and :140 (Q1: the evalonomi OAuth authorization server —
DCR / PKCE / loopback — is not built yet).

**Blocked until the AS + rubric-scoped consent exist:**

- App-driven authenticated sync: `GET compose` / `PUT layers/repo` as the
  media-tool app client (S7+ consent/sync flow).
- Consent UX for rubric scopes (read house layers, publish project layers).
- Dynamic client registration + loopback redirect for the desktop app.

**Not blocked (Phase 0e ships fully offline):**

- The Rust compose port, `.media/rubric.yaml`, collection/prompt layers,
  bundled defaults, ladder rungs 3–5, offline gates, CLI, cache, Styles
  editor with local preview.
- Golden-fixture interop work (§8) — fixtures are files, no auth needed.

**Interim:** read-only export of org layers (manual, or CLI with an org API
token **if evalonomi provides one** — unverified, needs their confirmation)
is the only server-touching path before OAuth; publishing stays disabled
until the consent flow exists. No secret values are stored in the repo file
or the cache; tokens resolve through the existing redacting secrets path
(MT quality-selection-and-eval.md:164-170 pattern).

---

*Both proposal docs are design artifacts only: no `.rs`, `Cargo.toml`, or
`CHANGELOG` changes; left uncommitted in the media-tools main checkout on
`develop`, per the task brief.*