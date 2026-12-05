# Kojima Pipeline — Agent Skill

An [Agent Skill](https://agentskills.io) that turns **Kojima Productions' game development flowchart** (from *KOJIMA PRODUCTIONS 10th ANNIVERSARY EXHIBITION: BEYOND THE STRAND*) into an executable multi-agent game studio workflow — with **you as the Director (`監督` / Kojima)** and AI agents operating as the studio around you.

## How It Works

- **You are `監督` (Director / Kojima).** Everything starts from your raw pitch (`企画書（監督）`), you stay wired into every creative track (Scenario, Concept Art, Cutscenes, Voice, Music, Post-Production), and **no agent may ever self-approve a milestone gate**.
- **The orchestrating agent is `ゲームデザイナー` (Lead Game Designer / Producer).** It coordinates specialist subagents with exclusive file ownership (`Writer`, `Concept Artist`, `Programmer`, `Artist`, `Sound`, `Cutscenes`, `Localization`, `Music Artist`, `External Studio`) and maintains studio state on disk under `docs/pipeline/`.
- **Reviewers run fresh and independent.** `Art Director` (`アートディレクター`), `QA`, `Bug-Check` (`バグチェック部`), and `Focus Tester` (`フォーカステスト`) agents audit builds cold without the builder's narrative.
- **Black Diamond Gates are hard stops.** Every stage ends at a decision diamond:
  - **Red `調整` (Adjust):** Loops back to **Planning (`企画`)** of the current stage — never blind patching.
  - **Blue `OK`:** Explicitly granted by you to unlock the next stage or Focus Test.
  - **Gate 5 (`評価＆デバッグ`):** Requires 3-way sign-off (`監督` + `バグチェック部` + `QA`) to reach **`完成` (Ship)**.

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

*(Every gate's `調整` path loops back to that stage's `企画` Planning block — see [skills/kojima-pipeline/references/pipeline-map.md](skills/kojima-pipeline/references/pipeline-map.md) for the complete flowchart.)*

## Repository Structure

```text
skills/kojima-pipeline/
├── SKILL.md                           # Main Agent Skill instructions
├── references/
│   ├── pipeline-map.md                # Full translated flowchart + Japanese→English glossary
│   ├── roles.md                       # Subagent contracts for all studio roles
│   └── gate-checklists.md             # Exit criteria for Gates 1–5 and Focus Tests 1–3
└── assets/templates/
    ├── proposal-brief.md              # 企画書（監督）starter template
    ├── stage-state.json               # Machine-readable pipeline state tracker
    └── director-review.md             # Black-diamond gate dossier template
```

## Installation

### Lor
Copy `skills/kojima-pipeline` into `~/.lor/skills/kojima-pipeline`:
```bash
git clone https://github.com/arthur-x88/kojima-pipeline.git /tmp/kojima-pipeline
cp -r /tmp/kojima-pipeline/skills/kojima-pipeline ~/.lor/skills/kojima-pipeline
```
Then invoke `/skill:kojima-pipeline` in chat (or start a new chat where it loads automatically).

### Claude Code / Codex / Cursor / OpenCode (`skills` CLI)
```bash
npx skills add arthur-x88/kojima-pipeline
```
Or copy `skills/kojima-pipeline` into `.claude/skills/kojima-pipeline` (or `~/.claude/skills/kojima-pipeline`).

## Track Scaling

At Stage 0 you choose which AAA tracks (`4D Scan`, `Field Research`, `Cutscenes`, `Performance Capture`, `Localization`, `Voice Recording`, `External Studios`) are `active`, `lightweight`, or `n/a`, so the same pipeline fits a solo+agents prototype or a full multi-discipline production.

## License

MIT — see [LICENSE](LICENSE). Contact: [@arthur_hyper88](https://x.com/arthur_hyper88).
