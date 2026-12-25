# 數據視覺化 Data Visualization

揀啱圖表類型同製作清晰數據圖，適用於研究分析、公共資訊數據呈現、報告同儀表板。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 揀啱圖表類型同製作清晰數據圖，適用於研究分析、公共資訊數據呈現、報告同儀表板。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/data_visualization/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「呢組數據用咩圖最清楚？幫我出圖連來源同日期。」
- 「Turn this table into an accessible chart with alt text.」

## 限制同安全邊界
- 數據來源、日期、延遲要標明，取唔到就明示，唔填假數字、唔扮即時。
- 涉及投資嘅圖表只作研究，唔保證盈利，風險提示齊全。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Choose the right chart type and produce clear, honest data graphics for research, public-data presentation, reports and dashboards.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Turn this table into an accessible chart with alt text.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
