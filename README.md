# Kojima Pipeline — AI Game Studio Agent Skill

**Turn Claude Code, Codex, Cursor, OpenCode, or Lor into a full game studio modeled on Kojima Productions' real development pipeline — with YOU as the Director (`監督` / "Kojima").**

[![GitHub Stars](https://img.shields.io/github/stars/arthur-x88/kojima-pipeline?style=social)](https://github.com/arthur-x88/kojima-pipeline/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-agentskills.io-blue.svg)](https://agentskills.io)
[![Works With](https://img.shields.io/badge/Works%20with-Claude%20Code%20%7C%20Codex%20%7C%20Cursor%20%7C%20Lor-111111.svg)](#installation)
[![X](https://img.shields.io/badge/X-@arthur__hyper88-000000.svg)](https://x.com/arthur_hyper88)

```bash
npx skills add arthur-x88/kojima-pipeline
```

[![Star this repo](https://img.shields.io/github/stars/arthur-x88/kojima-pipeline?style=for-the-badge&logo=github&label=Star%20this%20repo&color=eab308&labelColor=111111)](https://github.com/arthur-x88/kojima-pipeline)

> Building a game with AI? Hit **★ Star** at the top right to bookmark this skill for your next project — and help other game devs discover it.

---

## Stop Vibecoding Slop. Direct a Studio.

Vibecoding a playable game demo with AI takes 20 minutes. Turning that prototype into a **real, shippable game** — without spaghetti architecture, generic AI UI, skipped playtests, and endless bug loops — is where 99% of AI-built games die.

**Kojima Pipeline** is an open [Agent Skill](https://agentskills.io) adapted directly from **Kojima Productions' internal game development flowchart** (exhibited at *KOJIMA PRODUCTIONS 10th ANNIVERSARY EXHIBITION: BEYOND THE STRAND*, Tokyo, 2026 — the production pipeline behind *Death Stranding* and *Death Stranding 2*).

Instead of micro-prompting one file at a time, **you step into the `監督` (Director / Kojima) chair**:
- You set the vision, taste, and creative direction (`企画書（監督）`).
- Your AI agents operate as a structured studio (**Lead Game Designer, Writer, Concept Artist, Art Director, Programmers, Artists, Sound, Cutscenes, Localization, QA, Bug-Check, and Focus Testers**).
- **No agent can ever self-approve a milestone.** Every stage stops at a hard **Black Diamond Gate** where you inspect a real playable build and reply **`OK`** (advance) or **`調整`** (adjust — loops back to stage Planning, never blind hotfixing).

| Ad-Hoc Vibecoding | Kojima Pipeline (Agent Skill) |
|---|---|
| Prompts drift into tangled features before the core loop is fun | **Stage 1 (`ゲーム性検証`)** proves the mechanic in greybox before spending effort on art or content |
| Agents silently rewrite your UI/art into generic AI slop | **Director stays inside every creative track** + fresh **Art Director (`アートディレクター`)** visual audits |
| Agents declare "done!" after fixing one symptom | **Hard Black Diamond Gates** require real build/perf evidence and your explicit `OK` |
| Bugs, text overflow, and balance break at launch | **Early Localization at Alpha**, **3 Cold Focus Tests**, and a **3-way Final Gate (`監督` + `Bug-Check` + `QA`)** |
| Lost context every new chat session | Full studio memory persisted cleanly in `docs/pipeline/` |

---

## Works With Any AI Coding Agent & Any Game Engine

- **AI Coding Agents & Harnesses:** Claude Code, OpenAI Codex CLI, Cursor, OpenCode, Windsurf, Lor, and any [Agent Skills](https://agentskills.io)-compatible tool.
- **Game Engines & Stacks:** Unity, Unreal Engine, Godot, s&box, Bevy (Rust), Three.js / WebGL, Phaser, HTML5/Canvas, Love2D, or custom engines.
- **Any Project Scale:** Toggle optional AAA tracks (`4D Scan`, `Field Research`, `Cutscenes`, `Performance Capture`, `Localization`, `Voice Recording`, `External Studios`) to `active`, `lightweight`, or `n/a` at Stage 0 — built to scale from a weekend vibecoded indie game to a full commercial release.

---

## The Pipeline at a Glance

```mermaid
flowchart LR
    P0(["企画書<br/>Director's Pitch"]) --> S0["Pre-Prod Tracks<br/>Scenario · Concept Art<br/>Tech Verify · 4D Scan"]
    S0 --> S1["1. Gameplay<br/>Verification"] --> G1{"Gate 1<br/>監督 / AD"}
    G1 -- "OK" --> S2["2. Prototype →<br/>Vertical Slice<br/>+ Field Research"] --> G2{"Gate 2<br/>監督 / AD"}
    G2 -- "OK" --> S3["3. Alpha<br/>+ Localization & QA"] --> G3{"Gate 3<br/>監督 / AD"}
    G3 -- "OK" --> FT1["Focus Test #1"] --> S4["4. Beta<br/>+ VO & Assets"] --> G4{"Gate 4<br/>監督 / AD"}
    G4 -- "OK" --> FT2["Focus Test #2"] --> S5["5. Final<br/>Impl & Debug<br/>+ Music & MA Mix"] --> FT3["Focus Test #3"] --> G5{"Final Gate<br/>監督 + Bug-Check + QA"}
    G5 -- "OK" --> DONE(["完成 Ship"])
```

Every gate's **`調整` (Adjust)** path loops back to that stage's **Planning (`企画`)** block — never blind patching. See [skills/kojima-pipeline/references/pipeline-map.md](skills/kojima-pipeline/references/pipeline-map.md) for the complete flowchart and Japanese → English glossary.

---

## What It Feels Like to Use

1. **You drop your raw pitch** (even 3 rough sentences + game/film references) in your game repo.
2. **Stage 0 (`企画書（監督）`):** The orchestrating agent (`Lead Game Designer`) writes `docs/pipeline/00-proposal.md`, confirms track scaling with you, and launches parallel pre-production tracks (`Scenario`, `Concept Art`, and runnable `Tech Verification` spikes).
3. **Stage 1 (`ゲーム性検証` — Gameplay Verification):** Agents build a tunable greybox of your core mechanic with feedback audio and automated smoke/FPS checks — no wasted art polish yet.
4. **Black Diamond Gate 1 (`監督 / アートディレクター`):** The studio hands you a concrete review dossier (`docs/pipeline/gates/gate-1-gameplay.md`) with the exact launch command, metrics, and honest gaps:
   - Reply **`調整` + your notes** (e.g. *"movement feels floaty, dash cooldown too long"*) → studio loops back to Stage 1 Planning, revises, rebuilds, and re-submits.
   - Reply **`OK`** → studio unlocks **Stage 2 (`Prototype → Vertical Slice`)** starting with **Field Research (`取材`)**.
5. **Alpha → Beta → Final (`完成`):** Localization starts early at Alpha, independent **QA** and **Focus Tests #1–#3** catch friction cold, and shipping requires a **3-way Final Gate** (`監督` + adversarial `バグチェック部` Bug-Check + `QA`).

---

## Installation

### Universal (`skills` CLI — Claude Code, Codex, Cursor, OpenCode, Windsurf)

```bash
npx skills add arthur-x88/kojima-pipeline
```

### Claude Code (Manual)

```bash
git clone https://github.com/arthur-x88/kojima-pipeline.git /tmp/kojima-pipeline
mkdir -p ~/.claude/skills
cp -r /tmp/kojima-pipeline/skills/kojima-pipeline ~/.claude/skills/kojima-pipeline
```

*(For a single project only, copy into `.claude/skills/kojima-pipeline` inside your game repo.)*

### Lor

```bash
git clone https://github.com/arthur-x88/kojima-pipeline.git /tmp/kojima-pipeline
cp -r /tmp/kojima-pipeline/skills/kojima-pipeline ~/.lor/skills/kojima-pipeline
```

Then start a new chat or run `/skill:kojima-pipeline`.

### Manual / Any Agent Prompt

Point your agent directly at [`skills/kojima-pipeline/SKILL.md`](skills/kojima-pipeline/SKILL.md) and say:

> *"Use the `kojima-pipeline` skill. I'm the Director (`監督`). Here is my pitch for the game: ..."*

---

## The 6 Stages & 13 Studio Roles

| Stage | Japanese | Objective | Gate |
|---|---|---|---|
| **Stage 0** | `企画書（監督）` + Pre-Prod | Lock Director's Pitch + run Scenario, Concept Art, Tech Verification spikes | Director approves pitch & spikes |
| **Stage 1** | `ゲーム性検証` | Prove the core mechanic feels great in greybox | **Gate 1:** `監督 / アートディレクター` |
| **Stage 2** | `プロトタイプ → バーティカルスライス` | Field research (`取材`) + one representative slice at target quality | **Gate 2:** `監督 / アートディレクター` |
| **Stage 3** | `α版制作` | Feature complete, full playable loop, early Localization, independent QA | **Gate 3** → **Focus Test #1** |
| **Stage 4** | `β版制作` | Content complete, Focus Test #1 fixes, Voice Recording & Asset Production | **Gate 4** → **Focus Test #2** |
| **Stage 5** | `製品版制作` | Unified `実装＆デバッグ`, Focus Test #3, Music & MA/Audio Post-Production | **Gate 5 (`評価＆デバッグ`):** `監督` + `Bug-Check` + `QA` → **`完成`** |

All 13 studio subagent contracts (`Lead Game Designer`, `Art Director`, `Writer`, `Concept Artist`, `Programmer`, `Artist`, `Sound`, `Cutscene Pod`, `Localization`, `Music Artist`, `External Studio`, `QA`, `Bug-Check`, and `Focus Tester`) live in [`skills/kojima-pipeline/references/roles.md`](skills/kojima-pipeline/references/roles.md).

---

## Repository Structure

```text
skills/kojima-pipeline/
├── SKILL.md                           # Core Agent Skill instructions (agentskills.io spec)
├── references/
│   ├── pipeline-map.md                # Full translated Kojima Productions flowchart + glossary
│   ├── roles.md                       # Subagent briefs & exclusive file-ownership contracts
│   └── gate-checklists.md             # Exit evidence for Gates 1–5 & Focus Tests 1–3
└── assets/templates/
    ├── proposal-brief.md              # 企画書（監督）— Director's Pitch template
    ├── stage-state.json               # Machine-readable pipeline & gate state tracker
    └── director-review.md             # Black-diamond review dossier presented to the Director
```

When you run the skill on a game project, it creates and maintains `docs/pipeline/` inside your repository so every session and subagent resumes cleanly without losing state.

---

## FAQ

### Can I use this for solo indie games or weekend vibecoding?
Yes. At Stage 0 you mark heavy AAA tracks (`4D Scan`, `Performance Capture`, `Cutscenes`, `Voice Recording`, `External Studios`) as `lightweight` or `n/a`. What stays intact is the part that saves solo and AI-assisted projects from stalling: **prove tech first, prove gameplay in greybox second, build one true vertical slice third, playtest cold, and never ship without independent QA and Director sign-off.**

### Does this work with Unity, Unreal Engine, Godot, or browser/Three.js games?
Yes — the skill is completely engine-agnostic. In Stage 0 (`技術検証`), the Programmer agent validates your specific engine's build loop, frame budget, and tooling before Stage 1 begins.

### How is this different from generic coding-agent workflows?
General software workflows assume specs are static and "tests pass = done." Games fail when **feel, readability, pacing, audio feedback, or art coherence** are off even while code compiles. Kojima Pipeline enforces game-specific production discipline: greybox gameplay validation before art, field research before vertical slice, early localization at Alpha, independent Art Director visual audits, three cold Focus Tests, and a separate adversarial Bug-Check sweep before Gold Master.

### Where does the pipeline come from?
Every stage, track, focus test, and decision diamond is faithfully adapted from the wall flowchart displayed at **KOJIMA PRODUCTIONS 10th ANNIVERSARY EXHIBITION: *BEYOND THE STRAND*** (Azabudai Hills Gallery, Tokyo, 2026).

---

## Like This Skill?

[![Star this repo](https://img.shields.io/github/stars/arthur-x88/kojima-pipeline?style=for-the-badge&logo=github&label=Star%20this%20repo&color=eab308&labelColor=111111)](https://github.com/arthur-x88/kojima-pipeline)

If **Kojima Pipeline** helps you ship a real game instead of stalling in vibecode limbo, drop a **★ Star** on GitHub and share what you're building with [@arthur_hyper88](https://x.com/arthur_hyper88) on X.

---

## License & Contact

MIT — see [LICENSE](LICENSE). Built by [@arthur_hyper88](https://x.com/arthur_hyper88).

