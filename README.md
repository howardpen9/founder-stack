# founder-stack

> Battle-tested frameworks from the world's top founders, packaged as Claude Code skills.

**English** · [繁體中文](#繁體中文)

---

## What is this?

`founder-stack` turns proven entrepreneurial frameworks into interactive Q&A sessions you can run from Claude Code. Instead of re-watching a 3-hour masterclass, you load a skill and it walks you through the framework — scoring your idea, rehearsing your pitch, or drafting your investor memo.

Source material: the *Entrepreneur Avengers Masterclass* on **The Diary Of A CEO**, featuring Daniel Priestley, Cody Sanchez, Alex Hormozi, and Steven Bartlett. ([video](https://www.youtube.com/watch?v=hVlAOIUA71Y))

## Who is this for?

- Founders validating a new idea before committing months of work
- Indie hackers designing an offer or pricing structure
- Anyone preparing a pitch, investor deck, or sales call
- Claude Code users who want structured business reasoning, not vibes

## Skills (v0.1)

| Skill | Command | Based on | What it does |
|---|---|---|---|
| **MOAT** | `/moat` | Cody Sanchez | Scores an idea on **M**argin · **O**perations · **A**dvantage · **T**AM. Verdict: Fund it · Fix it · Flee it. |
| **CLOSER** | `/closer` | Alex Hormozi | Coaches you through a sales call: **C**larify · **L**abel · **O**verview · **S**ell · **E**xplain · **R**einforce. |
| **CAPSTONE** | `/capstone` | Daniel Priestley | Builds an 8-section pitch document: **C**larity · **A**uthority · **P**roblem · **S**olution · **T**raction · **O**pportunity · **N**ext steps · **E**motional ending. |

Every skill asks your preferred language at the start — conversation runs in English **or** 繁體中文. Skill definitions themselves stay in English so they're portable.

## Installation

Clone, then symlink or copy the skill folders into `~/.claude/skills/`:

```bash
git clone https://github.com/<you>/founder-stack.git ~/Projects/founder-stack
ln -s ~/Projects/founder-stack/skills/moat ~/.claude/skills/moat
ln -s ~/Projects/founder-stack/skills/closer ~/.claude/skills/closer
ln -s ~/Projects/founder-stack/skills/capstone ~/.claude/skills/capstone
```

(Claude Code picks up skills on next session start.)

## Usage

From any Claude Code session:

```
/moat           # evaluate an idea
/closer         # rehearse or review a sales call
/capstone       # draft a pitch document
```

Skills write their outputs to `projects/<your-idea>/` inside whatever repo you run them in, so you accumulate a living archive of evaluated ideas and drafted pitches.

## Roadmap

- `v0.1` — MOAT, CLOSER, CAPSTONE *(current)*
- `v0.2` — SPCL (influence scorecard), Midas Touch (fundraising checklist)
- `v0.3` — Niche-9 (find your 9% affluent niche), Offer Gym (pricing rehearsal), 1K/10K/100K experiments

## License

MIT — see [LICENSE](LICENSE).

## Credits

All frameworks belong to their originators. This project is a structured, interactive wrapper around their public teaching — not a replacement for it. Go watch the [original masterclass](https://www.youtube.com/watch?v=hVlAOIUA71Y).

---

## 繁體中文

> **一套來自世界頂尖創業家的實戰框架，打包成 Claude Code skills。**

### 這是什麼？

`founder-stack` 把世界級創業家驗證過的商業框架做成互動式 Q&A。與其重看三小時的大師班，不如直接在 Claude Code 裡呼叫一個 skill —— 它會帶你走完框架、為你的點子評分、演練 pitch、或草擬一份投資人提案。

素材來源：**The Diary Of A CEO** 的《創業家復仇者聯盟大師班》，由 Daniel Priestley、Cody Sanchez、Alex Hormozi、Steven Bartlett 共同演出。([影片連結](https://www.youtube.com/watch?v=hVlAOIUA71Y))

### 適合誰用？

- 想在投入數月之前先驗證點子的創辦人
- 設計報價方案或定價策略的獨立開發者
- 正在準備 pitch、募資簡報或銷售對話的人
- 想要結構化商業推理、而不是靠感覺的 Claude Code 使用者

### Skills（v0.1）

| Skill | 指令 | 出處 | 作用 |
|---|---|---|---|
| **MOAT** | `/moat` | Cody Sanchez | 從 **M**argin（利潤）/ **O**perations（營運）/ **A**dvantage（優勢）/ **T**AM（市場）四個維度評分，產出 Fund / Fix / Flee 判定 |
| **CLOSER** | `/closer` | Alex Hormozi | 引導你走完一次銷售對話：**C**larify / **L**abel / **O**verview / **S**ell / **E**xplain / **R**einforce |
| **CAPSTONE** | `/capstone` | Daniel Priestley | 產出 8 段式提案文件：**C**larity / **A**uthority / **P**roblem / **S**olution / **T**raction / **O**pportunity / **N**ext steps / **E**motional ending |

每個 skill 啟動時都會先問你偏好的對話語言（English / 繁體中文）。Skill 定義本身維持英文以利跨語境使用，但對話過程可以全程用中文。

### 安裝

```bash
git clone https://github.com/<你>/founder-stack.git ~/Projects/founder-stack
ln -s ~/Projects/founder-stack/skills/moat ~/.claude/skills/moat
ln -s ~/Projects/founder-stack/skills/closer ~/.claude/skills/closer
ln -s ~/Projects/founder-stack/skills/capstone ~/.claude/skills/capstone
```

### 使用

在 Claude Code 中：

```
/moat           # 評估一個點子
/closer         # 演練或檢討一次銷售對話
/capstone       # 草擬一份提案
```

Skill 會把產出寫到當前 repo 的 `projects/<你的點子>/` 下，慢慢累積成一個屬於你的「創業思考檔案庫」。

### Roadmap

- `v0.1` — MOAT、CLOSER、CAPSTONE *(目前)*
- `v0.2` — SPCL（影響力檢視）、Midas Touch（募資體檢清單）
- `v0.3` — Niche-9（找出 9% 富裕利基）、Offer Gym（定價演練）、1K/10K/100K 實驗路徑

### 授權

MIT。詳見 [LICENSE](LICENSE)。

### 致謝

所有框架皆屬於其原創者，本專案只是一個結構化的互動包裝，不能取代原始教學內容。請務必去看[原始大師班影片](https://www.youtube.com/watch?v=hVlAOIUA71Y)。
