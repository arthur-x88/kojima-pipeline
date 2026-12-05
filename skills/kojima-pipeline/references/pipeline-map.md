# Kojima Productions Pipeline Map

Faithful translation and operational map of the Kojima Productions development flowchart displayed at **KOJIMA PRODUCTIONS 10th ANNIVERSARY EXHIBITION: *BEYOND THE STRAND*** (Tokyo, 2026), adapted for a human **Director (`監督` / Kojima)** leading an AI agent studio.

---

## Full Pipeline Diagram

```mermaid
flowchart TD
    P0(["企画書（監督）<br/>Director's Pitch"])

    P0 --> SCEN["シナリオ制作<br/>Scenario Writing<br/>監督 ↔ ライター"]
    P0 --> CONC["コンセプトアート制作<br/>Concept Art<br/>監督 ↔ コンセプトアーティスト"]
    P0 --> TECH["技術検証<br/>Tech Verification<br/>プログラマ ↔ アーティスト / サウンド"]
    P0 --> S1_PLAN

    TECH <--> SCAN["4Dスキャン…<br/>4D Scan / Capture Pipeline"]

    subgraph S1 ["Stage 1: ゲーム性検証 / Gameplay Verification"]
        S1_PLAN["企画 Planning<br/>監督 ↔ ゲームデザイナー + 5-Discipline Pod"]
        S1_IMPL["実装 Implementation<br/>アーティスト / プログラマ / サウンド → ゲームデザイナー"]
        S1_TEST["テスト&評価<br/>Test & Evaluation"]
        S1_PLAN --> S1_IMPL --> S1_TEST
    end

    CONC <--> S1
    TECH <--> S1_IMPL
    S1_TEST --> G1{"監督 / アートディレクター<br/>Gate 1"}
    G1 -- "調整 (Adjust)" --> S1_PLAN
    G1 -- "OK" --> S2_PLAN

    subgraph S2 ["Stage 2: プロトタイプ制作 → バーティカルスライス制作 / Prototype → Vertical Slice"]
        S2_RES["取材<br/>Field Research"] --> S2_PLAN["企画 Planning<br/>監督 ↔ ゲームデザイナー + 5-Discipline Pod"]
        S2_PLAN --> S2_IMPL["実装 Implementation<br/>コンセプトアーティスト / アーティスト / プログラマ / サウンド → ゲームデザイナー"]
        S2_IMPL --> S2_TEST["テスト&評価<br/>Test & Evaluation"]
    end

    SCAN --> S2_IMPL
    S2_TEST --> G2{"監督 / アートディレクター<br/>Gate 2"}
    G2 -- "調整 (Adjust)" --> S2_PLAN
    G2 -- "OK" --> S3_HUB(("α Entry"))

    SCEN --> S3_SCEN
    S3_HUB --> S3_SCEN
    S3_HUB --> S3_CUT
    S3_HUB --> S3_PLAN

    subgraph S3 ["Stage 3: α版制作 / Alpha Production"]
        S3_SCEN["シナリオ推敲<br/>Scenario Refinement<br/>監督 ↔ ライター"]
        S3_CUT["カットシーン制作<br/>Cutscenes"]
        S3_PCAP["パフォーマンスキャプチャー収録<br/>Performance Capture ↔ 外部協力会社"]
        S3_PLAN["企画 Planning<br/>監督 ↔ ゲームデザイナー + Pod"]
        S3_IMPL["実装 Implementation<br/>Core Pod ↔ ゲームデザイナー"]
        S3_LOC["ローカライゼーション<br/>Localization"]
        S3_QA["QA"]
        S3_TEST["テスト&評価<br/>Test & Evaluation"]

        S3_SCEN <--> S3_CUT
        S3_SCEN <--> S3_PCAP
        S3_CUT <--> S3_PCAP
        S3_PLAN --> S3_IMPL
        S3_IMPL <--> S3_LOC
        S3_IMPL <--> S3_QA
        S3_IMPL --> S3_TEST
    end

    S3_TEST --> G3{"監督 / アートディレクター<br/>Gate 3"}
    G3 -- "調整 (Adjust)" --> S3_PLAN
    G3 -- "OK" --> FT1["フォーカステスト #1<br/>Focus Test #1"]

    FT1 --> S4_SCEN
    FT1 --> S4_CUT
    FT1 --> S4_PLAN
    FT1 --> S4_IMPL

    subgraph S4 ["Stage 4: β版制作 / Beta Production"]
        S4_SCEN["シナリオ推敲<br/>Scenario Refinement"]
        S4_CUT["カットシーン制作<br/>Cutscenes"]
        S4_PCAP["パフォーマンスキャプチャー収録<br/>Performance Capture ↔ 外部協力会社"]
        S4_VO["音声収録<br/>Voice Recording ↔ 外部協力会社"]
        S4_PLAN["企画 Planning"]
        S4_IMPL["実装 Implementation"]
        S4_ASSET["アセット制作<br/>Asset Production — 外部協力会社"]
        S4_LOC["ローカライゼーション<br/>Localization"]
        S4_QA["QA"]
        S4_TEST["テスト&評価<br/>Test & Evaluation"]

        S4_PLAN --> S4_IMPL
        S4_ASSET <--> S4_IMPL
        S4_IMPL <--> S4_LOC
        S4_LOC <--> S4_VO
        S4_IMPL <--> S4_QA
        S4_IMPL --> S4_TEST
    end

    S4_TEST --> G4{"監督 / アートディレクター<br/>Gate 4"}
    G4 -- "調整 (Adjust)" --> S4_PLAN
    G4 -- "OK" --> FT2["フォーカステスト #2<br/>Focus Test #2"]

    FT2 --> S5_PLAN

    subgraph S5 ["Stage 5: 製品版制作 / Final Production"]
        S5_PLAN["企画 Planning"]
        S5_IMPL["実装＆デバッグ Implementation & Debugging<br/>Core Pod + ライター + ローカライゼーション + カットシーン制作 → ゲームデザイナー"]
        S5_ASSET["アセット制作<br/>外部協力会社"]
        S5_FT3["フォーカステスト #3<br/>Focus Test #3"]
        S5_VO["音声収録<br/>Voice Recording ↔ 外部協力会社"]
        S5_MUS["ミュージック制作<br/>Music Production — 音楽アーティスト ↔ 外部協力会社"]
        S5_MA["MA / ポストプロダクション<br/>Audio Mix & Post ↔ 外部協力会社"]

        S5_PLAN --> S5_IMPL
        S5_ASSET <--> S5_IMPL
        S5_IMPL --> S5_FT3
        S5_IMPL <--> S5_VO
        S5_IMPL <--> S5_MUS
        S5_IMPL <--> S5_MA
    end

    S5_IMPL --> G5{"評価＆デバッグ<br/>Final Gate:<br/>監督 + バグチェック部 + QA"}
    S5_FT3 --> G5
    G5 -- "調整 (Adjust)" --> S5_PLAN
    G5 -- "OK" --> DONE(["完成<br/>Ship / Gold Master"])
```

---

## Original Japanese → English Term Glossary

| Japanese (Flowchart) | English | Agent-Studio Meaning |
|---|---|---|
| `企画書（監督）` | Proposal Document (Director) | Seed vision, theme, references, and constraints written/dictated by the human Director |
| `監督` | Director | The human user ("Kojima") — creative authority inside every creative track and every gate |
| `アートディレクター` | Art Director | Visual authority paired with Director at Gates 1–4 (dedicated reviewer subagent or Director co-role) |
| `ゲームデザイナー` | Game Designer | Orchestrating agent bridging Planning, Implementation, QA, and Test & Evaluation |
| `コンセプトアーティスト` | Concept Artist | Visual pillars, mood, silhouettes, HUD/font direction, art targets |
| `アーティスト` | Artist | 3D/2D/environment/character/UI/VFX asset builder |
| `プログラマ` | Programmer | Engine, systems, gameplay code, tools, optimization, bug fixing |
| `サウンド` | Sound | SFX, foley, spatial audio, dynamic audio mixing, post-production |
| `ライター` | Writer | Scenario, world bible, dialogue, UI/item copy |
| `音楽アーティスト` | Music Artist | Soundtrack composition, adaptive stems, musical motifs (Stage 5) |
| `外部協力会社` | External Partner Studio | Contractors, external asset/mocap/VO studios, or third-party generation/vendor pipelines |
| `シナリオ制作` / `シナリオ推敲` | Scenario Writing / Scenario Refinement | Early narrative foundation → locked & polished scripts from Alpha onward |
| `コンセプトアート制作` | Concept Art Production | Early visual target creation feeding directly into Gameplay Verification & Prototype |
| `技術検証` | Technical Verification | Isolated engineering spikes proving feasibility & budgets before production |
| `4Dスキャン…` | 4D Scan / Capture | Volumetric/photogrammetry/asset ingestion pipeline verification |
| `取材` | Field Research / Location Scouting | Real-world research, domain study, visual/mechanical reference gathering |
| `ゲーム性検証` | Gameplay Verification | Stage 1 — greybox proof that the core mechanic is compelling |
| `プロトタイプ制作 → バーティカルスライス制作` | Prototype → Vertical Slice | Stage 2 — one representative end-to-end slice at final target quality |
| `α版制作` | Alpha Production | Stage 3 — feature complete, start-to-finish playable loop, early localization & QA |
| `β版制作` | Beta Production | Stage 4 — content complete, voice recording, outsourced asset scaling |
| `製品版制作` | Final / Retail Production | Stage 5 — unified Implementation & Debugging, Music, MA/Post-Production |
| `カットシーン制作` | Cutscene Production | Scripted camera sequences, narrative cinematics, or key gameplay presentation moments |
| `パフォーマンスキャプチャー収録` | Performance Capture Recording | Actor/character motion and performance pipeline |
| `ローカライゼーション` | Localization | i18n key tables, font coverage, translation, UI text-expansion testing (starts in Alpha) |
| `音声収録` | Voice Recording | VO recording/synthesis aligned with localized scripts (Beta & Final) |
| `アセット制作` | Asset Production | Bulk art/content production via external partners or batch pipelines (Beta & Final) |
| `ミュージック制作` | Music Production | Final score and adaptive music integration (Final) |
| `MA / ポストプロダクション` | MA (Multi-Audio) / Post-Production | Final audio mix, loudness mastering, haptics/spatial polish, release presentation (Final) |
| `テスト&評価` | Test & Evaluation | Internal build verification, telemetry, automated test pass before gate review |
| `フォーカステスト` | Focus Test | Cold external playtesting at Alpha→Beta, Beta→Final, and Final pre-ship |
| `QA` | Quality Assurance | Independent test-plan execution, regression checks, release readiness |
| `バグチェック部` | Bug-Check Team | Independent adversarial break-testing team at the Final Gate |
| `調整` | Adjust / Revise (Red) | Gate rejection — loops back to stage `企画` (Planning), never blind patching |
| `OK` | Approve (Blue) | Gate approval — exclusively granted by the Director (plus Bug-Check & QA at Gate 5) |
| `完成` | Completion | Shipped / Gold Master build |
