# Gate Checklists & Focus Test Protocols

No Black Diamond Gate may be passed without meeting every checklist item below and receiving an explicit **`OK`** from the Director (`監督`). If the Director returns **`調整` (Adjust)**, log the verdict in `stage-state.json`, loop back to **`企画` (Planning)** of the *current* stage, revise the plan, re-implement, re-verify, and increment the gate iteration counter.

---

## Stage 0 Readiness (Entry to Stage 1)
- [ ] `docs/pipeline/00-proposal.md` captures the Director's core thesis, player loop, non-goals, and aesthetic references — confirmed by Director.
- [ ] `docs/pipeline/stage-state.json` initialized with track scaling (`active` / `lightweight` / `n/a`) and `art_director_mode`.
- [ ] `tracks/scenario.md` (initial world/tone seed) and `tracks/concept-art.md` (initial visual pillars) drafted.
- [ ] `tracks/tech-verification.md` proves all critical engine/rendering/physics/network risks with runnable spikes (no unverified assumptions left as "we'll figure it out later").
- [ ] `tracks/capture-4d.md` verified (if `4d_scan` is `active` or `lightweight`).

---

## Gate 1 — Gameplay Verification (`ゲーム性検証`)
**Decision Diamond:** `監督 / アートディレクター`
**Question being answered:** *"Is the core mechanic genuinely fun and responsive in greybox, before we spend effort on content and polish?"*

### Required Evidence
- [ ] Playable greybox build compiles cleanly and launches with one documented command.
- [ ] Core mechanic loop is playable end-to-end with real inputs and placeholder audio feedback.
- [ ] Automated smoke test / frame-time measurement recorded (target FPS & input latency checked).
- [ ] Zero crash-on-launch or soft-lock defects in the core loop.
- [ ] Tunable gameplay parameters exposed cleanly so Director feedback can be iterated quickly.
- [ ] Independent `Art Director` check (if `art_director_mode == "agent"`): readability & silhouette/camera clarity in greybox only (no premature art polish expected).
- [ ] Director Review Dossier saved at `docs/pipeline/gates/gate-1-gameplay.md`.

---

## Gate 2 — Prototype → Vertical Slice (`プロトタイプ制作 → バーティカルスライス制作`)
**Decision Diamond:** `監督 / アートディレクター`
**Question being answered:** *"Does one complete slice feel, look, and sound like the real shipped game?"*

### Required Evidence
- [ ] `tracks/field-research.md` completed and its findings visibly reflected in the slice (if `field_research` enabled).
- [ ] One representative slice runs end-to-end (entry → core loop → resolution/reward/restart) at target visual, HUD, and audio quality.
- [ ] Core interlocking gameplay logic is cleanly decoupled from visual skin/content data.
- [ ] Visual bar matches `tracks/concept-art.md` (authentic HUD/typography, lighting, silhouettes — no accidental generic placeholder UI).
- [ ] Performance budget verified at target resolution/hardware with real measurements.
- [ ] Independent `Art Director` visual audit attached (if `art_director_mode == "agent"`).
- [ ] Director Review Dossier saved at `docs/pipeline/gates/gate-2-vertical-slice.md`.

---

## Gate 3 — Alpha Production (`α版制作`)
**Decision Diamond:** `監督 / アートディレクター`
**Question being answered:** *"Are all core systems in place and playable from start to finish?"*

### Required Evidence
- [ ] Feature complete: every core gameplay system in `00-proposal.md` works and interlocks.
- [ ] Full playable path from start to end exists (placeholder final assets acceptable only where explicitly logged).
- [ ] `tracks/scenario.md` updated through `シナリオ推敲` (Alpha script pass).
- [ ] `tracks/localization.md`: all player-facing strings externalized to key tables (zero hardcoded gameplay/UI strings); pseudo-localization / text-overflow check run (if `localization` enabled).
- [ ] Cutscene and Performance Capture / Animation pipelines integrated and verified (if enabled).
- [ ] Fresh `QA` subagent pass completed with severity-triaged bug list; zero `blocker` defects open.
- [ ] Independent `Art Director` audit attached (if `art_director_mode == "agent"`).
- [ ] Director Review Dossier saved at `docs/pipeline/gates/gate-3-alpha.md`.

### Post-Gate 3: Focus Test #1 (`フォーカステスト #1`)
Triggered immediately after Director grants `OK` on Gate 3.
- Run with cold external players (and/or a fresh zero-context blind-player agent simulation).
- Capture: (1) first-10-minute confusion points, (2) control/UI friction, (3) pacing & balance outliers, (4) top 3 moments testers loved, (5) top 3 moments testers wanted to quit.
- Save to `docs/pipeline/focus-tests/focus-test-1.md`.
- **Mandatory fan-out:** Route every actionable item into Beta's `シナリオ推敲`, `カットシーン制作`, `企画`, and `実装` before building Beta features.

---

## Gate 4 — Beta Production (`β版制作`)
**Decision Diamond:** `監督 / アートディレクター`
**Question being answered:** *"Is all content in, Focus Test #1 feedback resolved, and the whole game coherent from start to credits?"*

### Required Evidence
- [ ] Every Priority-1 item from `focus-test-1.md` either resolved or explicitly deferred by the Director.
- [ ] Content complete: all planned levels/maps/characters/items/modes implemented.
- [ ] Asset Production (`アセット制作`) and external studio deliverables ingested and verified against budgets/licenses.
- [ ] Voice Recording (`音声収録`) hooked up against localized Alpha/Beta scripts (if enabled).
- [ ] Localization string coverage verified across all new Beta content (if enabled).
- [ ] Fresh `QA` subagent full-playthrough pass completed; zero `blocker` defects, all `major` defects triaged.
- [ ] Independent `Art Director` audit attached (if `art_director_mode == "agent"`).
- [ ] Director Review Dossier saved at `docs/pipeline/gates/gate-4-beta.md`.

### Post-Gate 4: Focus Test #2 (`フォーカステスト #2`)
Triggered immediately after Director grants `OK` on Gate 4.
- Test the full content-complete experience end-to-end with fresh testers.
- Focus on difficulty curve, mid/late-game pacing, visual/audio clarity under load, and edge-case friction.
- Save to `docs/pipeline/focus-tests/focus-test-2.md` and feed directly into Stage 5 Planning (`企画`).

---

## Gate 5 — Final Gate: Evaluation & Debugging (`評価＆デバッグ`)
**Decision Diamond:** **3-Way Sign-Off (`監督` + `バグチェック部` + `QA`)**
**Question being answered:** *"Is this build rock-solid, fully mixed, verified by cold players, and worthy of shipping (`完成`)?"*

### Pre-Gate Requirements (Stage 5 — `製品版制作`)
- [ ] `実装＆デバッグ` lockstep freeze: code, scripts (`ライター`), localization, and cutscenes verified together with zero unresolved regressions.
- [ ] `Focus Test #3` completed (`docs/pipeline/focus-tests/focus-test-3.md`) with zero ship-blocking UX/balance regressions.
- [ ] Finishing audio tracks complete (as enabled):
  - `音声収録` — final pick-ups & localized dubs clean and synced.
  - `ミュージック制作` — final score & adaptive stems integrated and license-verified.
  - `MA / ポストプロダクション` — full mix pass (loudness targets, spatial balance, zero clipping, haptics/mix verified).
- [ ] Clean release package builds reproducibly from a fresh checkout (no dev-only flags, debug overlays, or local-only asset paths).

### 3-Way Sign-Off Matrix (ALL THREE MUST BE `OK`)
1. **`QA` (Independent Subagent):** Full release checklist passed (install/launch, controls, save/load, perf targets across target hardware, localization completeness, credits/licenses). Zero `blocker` or unwaived `major` bugs.
2. **`バグチェック部` (Independent Adversarial Bug-Check Subagent):** Stress-tested crashes, soft-locks, long-session memory stability, input disconnects, alt-tab/resize, save corruption, and gameplay exploits. Zero `blocker` defects.
3. **`監督` (Director — Kojima):** Final hands-on creative & feel approval.

- If **any** of the three returns `調整` → loop back to Stage 5 `企画` (Planning) and re-run Gate 5 after fixes.
- If **all three** return `OK` → mark **`完成` (Completion)** in `docs/pipeline/stage-state.json`.
