# adcom-sop-reviewer

An Agent Skill (`SKILL.md`) that turns your AI coding/writing agent into a **strict Admissions Committee (AdCom) reviewer** for **2026–2027 US/UK graduate Statements of Purpose (SOP / Personal Statement)**, tailored for STEM, AI, ML, ECE, Data Science, CS, and IE master's programs.

> **核心特色**：先以名校招生委員視角抓「拒錄紅旗、誠信疑慮、技術因果與 Program Fit」，再看語言與可掃讀性；**嚴格遵守名校 AI 政策底線，只做結構診斷、給修改方向與單句修潤，不整段代寫。**

---

## What It Audits（審查內容）

1. **4 大核心評分標準**
   - 學術準備度與技術深度（目標佔全文 70%–75%，含跨領域先修防禦與技術因果檢查）
   - 系所契合度（Program Fit 與「換校名測試」）
   - 可掃讀性與 4–5 段主骨架
   - 研究與職涯範圍的寬窄拿捏（禁提 OPT／簽證／移民動機）
2. **6 大扣分地雷健檢表**
   - 開頭重複學歷、校名與 CV 條目
   - 空泛誇飾詞與「AI 腔」（高頻詞、Rule of Three、否定排比、浮面 `-ing` 收尾）
   - 研究興趣過窄鎖死單一教授，或前後發散矛盾
   - 泛泛稱讚名氣／排名、套用海投模板或殘留佔位符
   - 過多高中經歷或無關社團
   - 超字數／頁數、漏答系所專屬題目、排版錯字或學術誠信紅旗（如未投稿論文）
3. **AI 腔與官方 AI 政策合規檢查（2026–2027）**
   - 涵蓋 CMU ECE、UW／UW–Madison、Cornell、Harvard GSAS、UMich Rackham、Northwestern TGS 等校之原創性與 AI 規範，以及英校／UCL 專屬字數格式限制（3,000 字元 vs. 2 頁 A4）。
4. **10 點審稿檢核表逐項結果 + P0 / P1 / P2 修改優先順序**
   - 固定輸出結構化表格與可執行修改方向（保留申請者原創聲音，不代寫整段）。

---

## Installation（安裝給你的 Agent 使用）

本 repo 遵循開放的 `SKILL.md` Agent Skill 格式，可直接匯入各大 Agent 平台：

### 1. OpenMausBot / 支援 GitHub URL 匯入的 Agent
直接貼上本 repo 網址匯入技能：
```text
https://github.com/yuheng-66/adcom-sop-reviewer
```

### 2. Claude Code / Cursor / Codex / Antigravity（手動或 CLI 安裝）
將 `SKILL.md` 放到你的專案或全域 skills 目錄下：
```bash
git clone https://github.com/yuheng-66/adcom-sop-reviewer.git ~/.claude/skills/adcom-sop-reviewer
```
或使用通用 skills CLI：
```bash
npx skills add yuheng-66/adcom-sop-reviewer
```

---

## Usage（使用方式）

安裝後，直接貼上你的 SOP 草稿並指定目標校系即可：

```text
請用 adcom-sop-reviewer 技能，以招生委員視角嚴格審查這份 CMU MS AIE-ECE SOP 草稿，跑完 6 大扣分地雷與 10 點檢核表，並給我 P0/P1/P2 修改方向（不要幫我整段重寫）。
```

---

## Sources & Provenance
- Compiled from 2026-11 to 2026-12 graduate admissions review discussions (`r/StatementOfPurpose`, `r/gradadmissions`, `r/UCL`) and public institutional guidelines (CMU ECE, UCL, UW, UW–Madison Policy 3.1.3, Cornell, Harvard GSAS, UMich Rackham, Northwestern TGS).

## License
MIT
