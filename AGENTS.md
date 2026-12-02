# AGENTS.md

## Scope

These instructions apply to the entire repository.

## Canonical source order

1. Owner intent and frozen decisions in `PROJECT_STATE.md`
2. Accepted decisions in `decisions/DECISION_REGISTER.md`
3. `DATA_DICTIONARY.md`, `SOURCES.yml`, `CENTER_MODEL.md`, and `schema/canonical.sql`
4. Versioned transformation code and tests
5. Derived artifacts

When canonical sources conflict, stop and record the conflict before modifying data or model behavior.

## Frozen constraints

- Initial display domain: Tokyo, Kanagawa, Saitama, Chiba; analysis may extend into a documented buffer.
- Public entry unit: station; computational unit: commercial center.
- Scale, Type, Access, and Confidence remain separate outputs.
- Ridership must not directly determine CoreScale or its class.
- A fixed-radius station buffer must not become the canonical center boundary.
- Data reference date/year must not be collapsed into a synthetic “2026 value.”
- No unauthorized scraping of Google Maps, Tabelog, or comparable services.
- Core inputs must be region-wide and methodologically comparable.
- PLATEAU, POI, and human-flow data remain Enhanced until a recorded decision promotes them.
- Raw-source values are immutable. Manual changes live in an override/decision layer with reason and provenance.
- e-Stat prefecture mesh rows that share a `mesh_code` are prefecture-specific components, not disposable duplicates. Do not pick one or sum them into a whole mesh until an audited, authorized scope clip is available.
- N03-derived polygons, component classifications, and rollups are prohibited while `data/reference/G3_1_BOUNDARY_SOURCE_AUDIT.yml` has `license_and_reuse.underlying_gsi_result.use_conditions_resolved: false`. Do not acquire N03 merely because its catalog displays CC BY 4.0; the recorded GSI secondary-use determination is a hard gate.

## ID and missingness guardrails

- Never use mutable source station codes, names, coordinates, or slugs as canonical primary keys.
- Canonical IDs are opaque, minted once, and connected to source releases through alias tables.
- Never infer `0` from an absent row, blank field, suppression token, non-public code, or out-of-scope record.
- Preserve the raw token and an explicit `observation_status` before numeric casting.
- Split/merge events create lineage records; do not silently recycle an existing center ID.

## Write scope by phase

Phase 0 permits governance documents, schemas, source manifests, pilot scope, Golden Evals, and synthetic fixtures only. It prohibits final scores, final center polygons, rankings, and public UI.

Phase 1 may acquire the fixed pilot sources, build crosswalks, run candidate extraction methods, and produce review-only outputs. Publication remains blocked until `PROJECT_STATE.md` explicitly changes.

## Required checks before commit

Run the clone-safe validation on every change:

```bash
make verify-fast
```

`verify-fast` must remain runnable from a clean Git clone. It validates the
canonical contracts and synthetic missingness fixtures but intentionally does
not claim that external raw archives were verified.

When a change touches source acquisition, locked raw inputs, G2 identity, or a
later transformation that consumes those inputs, mount the exact locked raw
bundle and additionally run:

```bash
make verify-locked
```

Do not weaken or skip `verify-locked` because raw inputs are absent from Git;
they are deliberately external and must match the source-lock hashes.

After generating local Phase 1 G3 derivatives, additionally run:

```bash
make verify-g3
```

`verify-g3` requires the regenerated local derivatives. It checks that partition
mesh identity, raw-token/status semantics, S12's Access-only boundary, L01's
validation-only boundary, and the unresolved administrative-clip gate are all
preserved.

The G3.1 boundary-source preflight is clone-safe and also runs in `verify-fast`:

```bash
make verify-g3-1
```

It verifies that the license/use determination and no-allocation contract remain
in force; a passing preflight is not permission to download or process N03.

For later phases, add tests that separately report:

- Primary outcome: Golden Eval agreement and boundary quality
- Safety constraints: no null-to-zero conversion, no ridership leakage into CoreScale, no duplicate center count per line
- Cost/latency: ETL runtime and artifact size

The repository CI runs only `verify-fast`. Full locked-input validation is a
required local or controlled-runner gate, not a best-effort CI check.

## STOP conditions

Stop rather than improvise when any of the following is true:

- source usage terms are unresolved;
- station/center identity cannot be normalized without an ambiguous merge;
- missing and zero cannot be distinguished;
- reference and publication dates are conflated;
- a non-comparable source is proposed for Core;
- a prefecture-mesh component is treated as a full mesh before scope-aware rollup;
- an N03-derived geometry or component rollup is attempted before the recorded GSI use determination;
- a requested change exceeds the current phase or write scope.

## 配色の決まり（2026-12-02 本人指示・全作品共通）

- 本人の指示（原文、2026-12-02）：「なんでテンプレート配色にしちゃうの?」「配色の松葉色とクリーム色主体なのはテンプレート感強いからやめて。他のプロジェクトにも徹底して。」
- クリーム色・生成りの紙色（例 `#f6f3ec`・`#faf7f1`・`#fffdf8`・`#ece6da`）を地の色にしない。松葉・深緑などのくすんだ緑を主な色にしない。クリーム地に赤茶（テラコッタ）を合わせない。紺青1色にリンク・ボタン・選択中・見出し・注意書きをすべて担わせない。
- 「クリーム地＋明朝（セリフ）の見出し＋くすんだ強調色1色」のような、生成AIが作りがちな型を避ける。色は役割で決め、題材に根ざして選ぶ。
- 新しい配色は、実際の画面に当てた見本・写真で本人に見せてから採用する。図・グラフの色は、色覚の多様性とコントラストを点検する道具で確かめる。
- 今の配色がこの決まりに当たる場合は、作り直しを本人と相談してから行う（勝手に全面変更しない）。
- 共通の正本：本人の共通の作業標準（非公開のリポジトリ）§2.5。
