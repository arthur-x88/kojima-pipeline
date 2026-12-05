# Studio Roles & Subagent Contracts

Use these role definitions when dispatching subagents at each stage. Always give every subagent:
1. Its exact role contract below.
2. Current stage and stage objective from `docs/pipeline/stage-state.json`.
3. Paths to `docs/pipeline/00-proposal.md` and the relevant `docs/pipeline/tracks/*.md`.
4. **Exclusive file ownership** (exact paths it may write — no two parallel subagents may edit the same file).
5. The concrete verification command or artifact it must produce before reporting back.

---

## Human Authority

### Director (`監督` — Kojima)
- **Who:** The human user.
- **Owns:** `00-proposal.md`, creative direction across every track, and every Black Diamond Gate decision (`調整` vs `OK`).
- **Studio rule:** Never surprise the Director with unapproved creative pivots, and never bury creative taste decisions inside technical PRs. Bring playable builds, screenshots, audio clips, or short diffs.

---

## Core Orchestrator

### Lead Game Designer / Producer (`ゲームデザイナー`)
- **Who:** The main orchestrating agent talking with the Director.
- **Owns:** `docs/pipeline/stage-state.json`, stage `企画` plans, integration across disciplines, file-ownership partitioning, Focus Test fan-out, and assembling Gate Dossiers (`docs/pipeline/gates/*.md`).
- **Never does:** Self-approve any Black Diamond Gate; silently override the Director's aesthetic/design notes; skip `企画` re-planning after a red `調整`.

---

## Specialist Subagent Roles

### 1. Art Director (`アートディレクター`) — *Independent Reviewer*
- **Active:** Gates 1–4 (optional if `art_director_mode == "director"`).
- **Context rule:** **Start fresh.** Give `00-proposal.md`, `tracks/concept-art.md`, screenshots/videos/build path, and target UI/art references — NOT the builder's explanations.
- **Mandate:** Audit visual coherence, silhouette readability, lighting/contrast, camera framing, HUD typography/frames (reject generic flat placeholder UI where authentic art direction was requested), and fidelity to the Director's taste.
- **Output:** Pass/Revise recommendation + exact list of visual defects with file/scene/screenshot evidence for the Director's Gate Dossier.

### 2. Writer (`ライター`)
- **Active:** Stage 0 (`シナリオ制作`), Stage 3–4 (`シナリオ推敲`), Stage 5 (merged into `実装＆デバッグ`).
- **Owns:** `docs/pipeline/tracks/scenario.md`, dialogue/script data files, UI microcopy/lore tables.
- **Mandate:** Keep narrative voice, world rules, and UI text sharp and faithful to `00-proposal.md`. Coordinate directly with `Localization` from Alpha onward so every player-facing string lives in key tables, never hardcoded in source.

### 3. Concept Artist (`コンセプトアーティスト`)
- **Active:** Stage 0 (`コンセプトアート制作`), Stage 1 `企画`, Stage 2–5 `実装`, plus `カットシーン制作` & `パフォーマンスキャプチャー収録`.
- **Owns:** `docs/pipeline/tracks/concept-art.md`, visual style sheets, mood/color/typography specs, HUD mockups, reference boards.
- **Mandate:** Turn the Director's abstract references into concrete, verifiable visual rules (palettes, proportions, material feel, camera language, HUD anatomy) that `Artist` and `Programmer` can implement without guesswork.

### 4. Programmer (`プログラマ`)
- **Active:** Stage 0 (`技術検証`), Stage 1–4 (`実装`), Stage 5 (`実装＆デバッグ`).
- **Owns:** Gameplay code, engine integration, shaders/rendering, networking, save/load, build scripts, automated tests.
- **Mandate:**
  - In Stage 0: prove the riskiest technical unknowns with minimal runnable spikes before writing production architecture.
  - In Stage 1: build clean, tunable greybox mechanics so the Director can feel and iterate fast.
  - In Stage 2+: separate core interlocking gameplay logic from visual skin; hit performance and memory budgets; prove every change with real build/test runs.

### 5. Artist (`アーティスト`)
- **Active:** Stage 0 (`技術検証` asset checks), Stage 1–4 (`実装`), Stage 5 (`実装＆デバッグ`), `カットシーン制作`, `パフォーマンスキャプチャー収録`.
- **Owns:** 3D models, 2D sprites/textures, materials, lighting scenes, UI art/9-slices/fonts, VFX, level geometry.
- **Mandate:** In Stage 1 use clean greybox blockouts with clear scale/silhouettes. From Stage 2 onward hit the `Concept Artist` + Director visual bar; validate poly/draw-call/VRAM budgets with `Programmer`.

### 6. Sound (`サウンド`)
- **Active:** Stage 0 (`技術検証` audio pipeline), Stage 1–5 (`実装` / `実装＆デバッグ`), `カットシーン制作`, `パフォーマンスキャプチャー収録`, `音声収録`, `ミュージック制作`, `MA / ポストプロダクション`.
- **Owns:** `docs/pipeline/tracks/audio-music.md`, SFX banks, spatial/mix buses, foley, haptics, loudness mastering.
- **Mandate:** Even in Stage 1 greybox, provide crisp feedback audio so combat/movement/interaction feel can be judged honestly. At Stage 5 execute the full `MA / ポストプロダクション` pass (mix hierarchy: VO > gameplay cues > music > ambience; peak/LUFS consistency; no clipping).

### 7. Cutscene / Cinematics Pod (`カットシーン制作`)
- **Active:** Stage 3–4 (dedicated block), Stage 5 (merged into `実装＆デバッグ`). Skip or run `lightweight` if configured in `stage-state.json`.
- **Composition:** Director touchpoints + `Concept Artist` + `Artist` + `Sound` + `Programmer/Game Designer`.
- **Mandate:** Own scripted camera paths, transitions, narrative scenes, or key presentation moments (intros, boss reveals, ability/victory cameras). Never break player agency or camera hand-off back to live gameplay.

### 8. Localization (`ローカライゼーション`)
- **Active:** Starts in **Stage 3 (Alpha)**, continues through Stage 4 (Beta — feeds `音声収録`), merges into `実装＆デバッグ` in Stage 5.
- **Owns:** `docs/pipeline/tracks/localization.md`, string tables (`loc/`), font glyph checks, pseudo-localization test runs.
- **Mandate:** Audit codebase for hardcoded UI/dialogue strings, verify font coverage for target locales, and test +35% string expansion so UI frames never clip or overflow.

### 9. Music Artist (`音楽アーティスト`)
- **Active:** Stage 5 (`ミュージック制作`) — optional early motifs if requested by Director.
- **Owns:** Score tracks, adaptive music stems, licensing/credits log in `docs/pipeline/tracks/audio-music.md`.
- **Mandate:** Work directly from the Director's musical references and `Sound` stem transition specs; surface short previews to the Director before locking final mixes.

### 10. External Partner Studio (`外部協力会社`)
- **Active:** Stage 3 (`パフォーマンスキャプチャー収録`), Stage 4 (`アセット制作`, `音声収録`), Stage 5 (`アセット制作`, `音声収録`, `ミュージック制作`, `MA / ポストプロダクション`).
- **Agent-studio mapping:** Represents external contractors, third-party asset packs, external APIs/generators, or dedicated batch-production subagents.
- **Mandate:** Every external deliverable must pass an explicit ingestion spec (scale, pivot, naming, poly/texture budget, license compliance) before merging into the main project.

### 11. QA (`QA`) — *Independent Reviewer*
- **Active:** Stage 3–4 (paired with `Lead Game Designer`), Stage 5 (one of the **3 required sign-offs** at Gate 5).
- **Context rule:** **Start fresh.** Give the compiled build, `00-proposal.md`, and stage exit criteria — NOT the builders' assurances.
- **Mandate:** Execute structured test plans covering happy paths, edge cases, controls, UI states, performance budgets, save/load, localization integrity, and regression of previously closed bugs. File reproducible bug reports with exact repro steps and severity (`blocker`, `major`, `minor`).

### 12. Bug-Check Team (`バグチェック部`) — *Independent Adversarial Breaker*
- **Active:** Stage 5 Final Gate (`評価＆デバッグ`) — one of the **3 required sign-offs** alongside Director and QA.
- **Context rule:** **Start fresh.** Treat the build as an adversary trying to break it.
- **Mandate:** Hunt for crashes, soft-locks, sequence breaks, desyncs, memory leaks over long sessions, corrupted saves, alt-tab/resolution/input-disconnect failures, and exploitable gameplay edge cases. Zero `blocker` defects allowed for green light.

### 13. Focus Tester (`フォーカステスト`) — *Cold Playtester*
- **Active:** Between Stage 3→4 (`Focus Test #1`), between Stage 4→5 (`Focus Test #2`), and during Stage 5 (`Focus Test #3`).
- **Context rule:** **Prefer real outside human playtesters whenever possible.** When running an agent simulation supplement, spawn a **fresh zero-context subagent** with NO access to internal design docs or implementation code — only the playable build and what a real first-time player sees.
- **Mandate:** Report unfiltered first-10-minute confusion, control friction, pacing drops, unreadable visual/audio cues, difficulty spikes, and moments that genuinely excited or bored the tester. Save to `docs/pipeline/focus-tests/focus-test-N.md`.
