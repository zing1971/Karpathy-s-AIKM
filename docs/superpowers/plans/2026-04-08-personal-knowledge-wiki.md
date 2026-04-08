# 個人AI知識庫 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立一套本地 Markdown + Notion 雙軌個人工作知識庫，支援 `/ingest`、`/query`、`/lint` 三個 Claude Code 自訂指令，聚焦資通安全、數位轉型、資料治理、人工智慧四大主題。

**Architecture:** 本地 Markdown 檔案為 source of truth，存放於 `wiki/` 目錄；`raw/` 存放原始文章（immutable）；Claude Code 自訂指令定義於 `.claude/commands/`，讀取 `CLAUDE.md` 中的 schema 與規則來維護 wiki；每次 `/ingest` 後透過 Notion MCP 同步至 Notion。

**Tech Stack:** Claude Code（自訂指令）、Notion MCP、本地 Markdown 檔案系統、Python urllib（圖片下載）

---

## 檔案清單

| 動作 | 路徑 | 說明 |
|------|------|------|
| 建立 | `CLAUDE.md` | Wiki schema、指令規則、Notion 設定 |
| 建立 | `.claude/commands/ingest.md` | `/ingest` 指令定義 |
| 建立 | `.claude/commands/query.md` | `/query` 指令定義 |
| 建立 | `.claude/commands/lint.md` | `/lint` 指令定義 |
| 建立 | `raw/assets/.gitkeep` | 確保圖片目錄存在 |
| 建立 | `wiki/articles/.gitkeep` | 確保文章目錄存在 |
| 建立 | `wiki/topics/資通安全.md` | 初始主題頁 |
| 建立 | `wiki/topics/數位轉型.md` | 初始主題頁 |
| 建立 | `wiki/topics/資料治理.md` | 初始主題頁 |
| 建立 | `wiki/topics/人工智慧.md` | 初始主題頁 |
| 建立 | `wiki/index.md` | 全站索引（初始空白） |
| 建立 | `wiki/log.md` | 處理紀錄（初始空白） |

---

## Task 1：建立目錄結構

**Files:**
- 建立：`raw/assets/.gitkeep`
- 建立：`wiki/articles/.gitkeep`
- 建立：`.claude/commands/`（目錄）

- [ ] **Step 1：建立所有必要目錄**

```bash
mkdir -p raw/assets wiki/articles wiki/topics .claude/commands docs/superpowers/plans
```

- [ ] **Step 2：建立 .gitkeep 佔位檔，確保空目錄可追蹤**

```bash
touch raw/assets/.gitkeep wiki/articles/.gitkeep
```

- [ ] **Step 3：確認目錄結構**

```bash
find . -type d | sort
```

預期輸出包含：
```
./raw
./raw/assets
./wiki
./wiki/articles
./wiki/topics
./.claude
./.claude/commands
```

---

## Task 2：建立 wiki/log.md 與 wiki/index.md 初始檔案

**Files:**
- 建立：`wiki/log.md`
- 建立：`wiki/index.md`

- [ ] **Step 1：建立 log.md**

建立 `wiki/log.md`，內容如下：

```markdown
# 處理紀錄

本檔案為 append-only，記錄每次 `/ingest` 的處理結果。

<!-- 紀錄格式：
## [YYYY-MM-DD] ingest | 檔名
- 生成文章頁：wiki/articles/...
- 更新主題頁：資通安全、人工智慧
-->
```

- [ ] **Step 2：建立 index.md**

建立 `wiki/index.md`，內容如下：

```markdown
# 個人AI知識庫 索引

**更新時間：** 初始化

---

## 主題頁面

| 主題 | 說明 | 文章數 |
|------|------|--------|
| [資通安全](topics/資通安全.md) | 資安威脅、防禦機制、法規合規、攻防演練 | 0 |
| [數位轉型](topics/數位轉型.md) | 電子化作業、服務平台整合、組織變革 | 0 |
| [資料治理](topics/資料治理.md) | 資料分類、資料中臺、隱私保護、儀表板 | 0 |
| [人工智慧](topics/人工智慧.md) | LLM、RAG、生成式AI、AI平台導入 | 0 |

---

## 文章摘要頁

（尚無文章，請執行 `/ingest` 後自動更新）

---

## 統計

- 文章總數：0
- 最後更新：—
```

---

## Task 3：建立四大主題初始頁面

**Files:**
- 建立：`wiki/topics/資通安全.md`
- 建立：`wiki/topics/數位轉型.md`
- 建立：`wiki/topics/資料治理.md`
- 建立：`wiki/topics/人工智慧.md`

- [ ] **Step 1：建立 wiki/topics/資通安全.md**

```markdown
---
title: 資通安全
updated: 初始化
article_count: 0
---

## 概述

資通安全涵蓋組織資訊系統的保護，包含威脅偵測、事件回應、法規合規、攻防演練等面向。

## 關鍵概念

- **零信任架構（Zero Trust）**：不預設任何內部網路信任，每次存取均需驗證
- **EASM（External Attack Surface Management）**：外部攻擊面管理
- **EDR（Endpoint Detection and Response）**：端點偵測與回應
- **IPS（Intrusion Prevention System）**：入侵防禦系統
- **EISAC**：資安情資分享與分析中心
- **ISMS**：資訊安全管理系統

## 相關文章

（尚無文章）

## 待釐清問題 / 矛盾點

（尚無）
```

- [ ] **Step 2：建立 wiki/topics/數位轉型.md**

```markdown
---
title: 數位轉型
updated: 初始化
article_count: 0
---

## 概述

數位轉型指透過資訊技術改造組織的服務模式、作業流程與決策方式，涵蓋電子化作業、服務平台整合與組織文化變革。

## 關鍵概念

- **E化（電子化）**：將人工作業轉為數位化流程
- **單一簽入（SSO）**：跨系統統一身份驗證
- **服務平台整合**：內外部入口網站統一
- **M365 / Copilot**：Microsoft 365 生產力工具與AI助理

## 相關文章

（尚無文章）

## 待釐清問題 / 矛盾點

（尚無）
```

- [ ] **Step 3：建立 wiki/topics/資料治理.md**

```markdown
---
title: 資料治理
updated: 初始化
article_count: 0
---

## 概述

資料治理涵蓋資料品質管理、分類分級、存取控制、資料中臺建置，以及儀表板與決策支援應用。

## 關鍵概念

- **資料中臺**：資料整合中介層，供儀表板與AI應用使用
- **資料分類分級**：依敏感性對資料進行分類管理
- **CRM（企業關係管理資料庫）**：跨機關企業輔導、課程、補助等紀錄
- **Spotfile**：多維度儀表板視覺化工具
- **Dataview**：Obsidian 插件，支援 YAML 前置資料查詢

## 相關文章

（尚無文章）

## 待釐清問題 / 矛盾點

（尚無）
```

- [ ] **Step 4：建立 wiki/topics/人工智慧.md**

```markdown
---
title: 人工智慧
updated: 初始化
article_count: 0
---

## 概述

人工智慧應用涵蓋大型語言模型（LLM）部署、RAG 架構設計、生成式AI工具導入，以及AI平台管理與治理。

## 關鍵概念

- **LLM（Large Language Model）**：大型語言模型，如 GPT、Claude
- **RAG（Retrieval-Augmented Generation）**：增強式檢索生成，結合知識庫的AI問答
- **生成式AI**：能產生文字、圖像、程式碼的AI系統
- **AI管理平台**：集中管理LLM應用的企業平台
- **容器管理平台**：AI服務彈性部署環境

## 相關文章

（尚無文章）

## 待釐清問題 / 矛盾點

（尚無）
```

---

## Task 4：建立 CLAUDE.md（Wiki Schema）

**Files:**
- 建立：`CLAUDE.md`

這是知識庫的核心設定檔，Claude 每次開啟工作階段時讀取。

- [ ] **Step 1：建立 CLAUDE.md**

建立 `CLAUDE.md`，內容如下：

```markdown
# 個人AI知識庫 Schema

## 基本資訊

- **工作目錄：** `C:\Users\trlinx.J913250\Documents\個人AI知識庫`
- **語言：** 正體中文（所有 wiki 內容一律使用正體中文，英文原文亦翻譯）
- **術語格式：** 中英並列，例如 `零信任架構（Zero Trust）`

## Notion 設定

- **Notion 頂層頁面 ID：** `待設定`（初次執行 /ingest 前請先填入）
- **子頁面對應：**
  - 索引頁 ID：`待設定`
  - 文章摘要資料夾 ID：`待設定`
  - 主題頁面資料夾 ID：`待設定`
  - 處理紀錄頁 ID：`待設定`

## 目錄結構

```
個人AI知識庫/
├── raw/                  # 原始文章（immutable，Claude 唯讀）
│   ├── *.md              # Markdown 文章
│   ├── *.pdf             # PDF 文件
│   └── assets/           # 從文章下載的圖片（Claude 寫入）
├── wiki/                 # Claude 維護的知識庫
│   ├── articles/         # 文章摘要頁
│   ├── topics/           # 主題綜合頁
│   ├── index.md          # 全站索引
│   └── log.md            # 處理紀錄（append-only）
└── .claude/commands/     # 自訂指令定義
```

## 四大主題定義

| 主題 | 涵蓋範疇 | 檔案路徑 |
|------|----------|---------|
| 資通安全 | 威脅偵測、事件回應、法規合規、攻防演練、EASM、EDR、IPS、EISAC、ISMS | `wiki/topics/資通安全.md` |
| 數位轉型 | E化作業、服務平台整合、單一簽入、M365、組織變革 | `wiki/topics/數位轉型.md` |
| 資料治理 | 資料中臺、分類分級、CRM、儀表板、Spotfile | `wiki/topics/資料治理.md` |
| 人工智慧 | LLM、RAG、生成式AI、AI平台、容器部署 | `wiki/topics/人工智慧.md` |

一篇文章可同時歸屬多個主題。

## 頁面格式規範

### 文章摘要頁（wiki/articles/YYYY-MM-DD-標題.md）

```yaml
---
title: 文章標題（正體中文）
source: 原始檔名（含副檔名）
date: YYYY-MM-DD（處理日期）
topics: [主題一, 主題二]
---
```

內文段落：
- `## 摘要`：2-3 段，正體中文，涵蓋核心論點與結論
- `## 重點整理`：條列式，3-7 點
- `## 相關主題`：wikilink 格式，例如 `[[topics/資通安全]]`

### 主題綜合頁（wiki/topics/主題.md）

```yaml
---
title: 主題名稱
updated: YYYY-MM-DD
article_count: 數字
---
```

內文段落：
- `## 概述`：跨文章綜合理解，每次 ingest 後更新
- `## 關鍵概念`：條列，概念名稱加簡要說明
- `## 相關文章`：wikilink 清單
- `## 待釐清問題 / 矛盾點`：如有跨文章矛盾則記錄於此

## 圖片處理規則

1. 掃描文章中所有外部圖片連結（`![alt](https://...)` 格式）
2. 使用 Python 下載至 `raw/assets/`，檔名格式：`{來源檔名前綴}-{原始檔名}`
3. wiki 文章頁中以相對路徑 `../../raw/assets/檔名` 取代
4. **不修改** `raw/` 中的原始檔案

## 已處理判斷規則

- 唯一依據：`wiki/log.md` 中是否有該檔名的紀錄
- 原始檔案不移動、不刪除、不加標記
- 重新執行 /ingest 時，log.md 中已有紀錄的檔案跳過

## log.md 格式

```
## [YYYY-MM-DD] ingest | 原始檔名
- 生成文章頁：wiki/articles/YYYY-MM-DD-標題.md
- 更新主題頁：主題一、主題二
- 下載圖片：N 張
- Notion 同步：成功 / 失敗（原因）
```
```

---

## Task 5：建立 /ingest 自訂指令

**Files:**
- 建立：`.claude/commands/ingest.md`

- [ ] **Step 1：建立 .claude/commands/ingest.md**

建立 `.claude/commands/ingest.md`，內容如下：

```markdown
# /ingest 指令

掃描 `raw/` 資料夾，處理所有尚未收錄的文章或 PDF，更新 wiki，並同步至 Notion。

## 執行步驟

### 1. 前置確認

讀取 `CLAUDE.md`，確認 Notion 頁面 ID 已設定（不是「待設定」字串）。

若 Notion ID 尚未設定：
- 暫停執行
- 提示使用者：「請先在 CLAUDE.md 中填入 Notion 頁面 ID，再執行 /ingest。步驟：在 Notion 中開啟目標頁面 → 複製頁面 URL 最後一段 32 碼字串即為頁面 ID。」

### 2. 找出未處理檔案

- 讀取 `wiki/log.md`，擷取所有已記錄的原始檔名
- 列出 `raw/` 中所有 `.md` 與 `.pdf` 檔（不含子目錄）
- 取差集，得到待處理清單
- 若清單為空，回報「沒有新的文章需要處理」並結束

### 3. 逐篇處理

對每個待處理檔案執行以下步驟：

#### 3a. 讀取內容

- **Markdown**：直接使用 Read 工具讀取
- **PDF**：使用 Read 工具讀取（Claude 原生支援 PDF 解析）

#### 3b. 生成摘要

分析文章內容，以正體中文產生：
- 標題（若原文為英文則翻譯）
- 摘要（2-3 段，涵蓋核心論點、關鍵數據、結論）
- 重點整理（3-7 條）
- 判斷所屬主題（從：資通安全、數位轉型、資料治理、人工智慧中選，可複選）

#### 3c. 圖片下載（僅 Markdown 來源）

1. 以正則表達式找出所有 `![alt](https://...)` 格式的外部圖片連結
2. 對每張圖片：
   - 執行以下 Python 腳本下載（存入 `raw/assets/`）：
   ```python
   import urllib.request, os, re
   url = "圖片URL"
   src_prefix = "來源檔名前綴"
   filename = src_prefix + "-" + os.path.basename(url.split("?")[0])
   dest = os.path.join("raw", "assets", filename)
   urllib.request.urlretrieve(url, dest)
   print(dest)
   ```
   - 記錄下載成功的本地路徑

#### 3d. 建立文章摘要頁

- 檔名格式：`wiki/articles/YYYY-MM-DD-{正體中文標題}.md`（日期為處理當天）
- 依 CLAUDE.md 中的頁面格式規範撰寫
- 圖片連結使用 `../../raw/assets/檔名` 相對路徑
- 使用 Write 工具建立檔案

#### 3e. 更新主題頁

對每個所屬主題的 `wiki/topics/主題.md`：
1. 讀取現有內容
2. 在 `## 相關文章` 區塊新增 wikilink：`- [[articles/YYYY-MM-DD-標題]]`
3. 更新 `## 概述` — 整合新文章的關鍵觀點至現有概述（若概述需修訂）
4. 更新 `article_count` frontmatter 數字
5. 更新 `updated` frontmatter 為今日日期
6. 若有跨文章矛盾，在 `## 待釐清問題 / 矛盾點` 追加紀錄
7. 使用 Write 工具覆寫檔案

#### 3f. 更新 wiki/index.md

1. 讀取現有 index.md
2. 在「文章摘要頁」區塊新增一列：`- [正體中文標題](articles/YYYY-MM-DD-標題.md) — 一句話摘要`
3. 更新各主題的 `文章數` 欄位
4. 更新「最後更新」與「文章總數」
5. 使用 Write 工具覆寫

#### 3g. 同步至 Notion

使用 Notion MCP 工具：
1. 在「文章摘要」子頁面下建立新頁面，標題為正體中文文章標題，內容貼入文章摘要頁的 Markdown 內容
2. 在各所屬主題的 Notion 頁面中更新「相關文章」段落（追加連結）
3. 若 Notion 同步失敗，記錄錯誤原因，繼續處理下一篇（不中斷整體流程）

#### 3h. 寫入 log.md

追加一筆紀錄至 `wiki/log.md`：

```
## [今日日期] ingest | 原始檔名
- 生成文章頁：wiki/articles/YYYY-MM-DD-標題.md
- 更新主題頁：主題一、主題二
- 下載圖片：N 張（或「無圖片」）
- Notion 同步：成功（或失敗原因）
```

### 4. 完成回報

輸出處理摘要：
```
✅ 本次 /ingest 完成
- 處理文章：N 篇
- 更新主題頁：[列出更新的主題]
- 下載圖片：N 張
- Notion 同步：N 篇成功，N 篇失敗
```
```

---

## Task 6：建立 /query 自訂指令

**Files:**
- 建立：`.claude/commands/query.md`

- [ ] **Step 1：建立 .claude/commands/query.md**

建立 `.claude/commands/query.md`，內容如下：

```markdown
# /query 指令

根據使用者的問題，搜尋 wiki 相關頁面後以正體中文回答，標注引用來源。

## 執行步驟

### 1. 解析問題

讀取使用者輸入的問題（`$ARGUMENTS`）。

### 2. 搜尋相關頁面

1. 讀取 `wiki/index.md`，識別與問題相關的文章摘要頁與主題頁
2. 從 index.md 的描述判斷相關性，選出最多 5 個最相關頁面
3. 逐一讀取這些頁面的完整內容

### 3. 合成回答

- 整合所有相關頁面的資訊，撰寫正體中文回答
- 回答結構：
  - 直接回答問題（1-2 段）
  - 補充背景與細節（如有需要）
  - 引用來源清單

### 4. 引用格式

每個引用以以下格式標注：
```
> 來源：[文章標題](wiki/articles/YYYY-MM-DD-標題.md)
```

若問題無法從現有 wiki 內容回答，回覆：「目前 wiki 尚未收錄相關資料，建議新增相關來源後執行 /ingest。」
```

---

## Task 7：建立 /lint 自訂指令

**Files:**
- 建立：`.claude/commands/lint.md`

- [ ] **Step 1：建立 .claude/commands/lint.md**

建立 `.claude/commands/lint.md`，內容如下：

```markdown
# /lint 指令

健檢 wiki，找出結構問題、孤立頁面、矛盾點，提供改善建議。

## 執行步驟

### 1. 收集所有頁面清單

- 列出 `wiki/articles/` 下所有 `.md` 檔
- 列出 `wiki/topics/` 下所有 `.md` 檔
- 讀取 `wiki/index.md` 與 `wiki/log.md`

### 2. 孤立頁面檢查

- 對每篇 `wiki/articles/` 中的文章，確認是否至少有一個主題頁的「相關文章」區塊包含該文章的 wikilink
- 列出所有「沒有任何主題頁連結」的文章摘要頁

### 3. log.md 一致性檢查

- 比對 `log.md` 中的文章紀錄 vs `wiki/articles/` 中實際存在的檔案
- 列出：log.md 有紀錄但 articles/ 缺少檔案的項目（反之亦然）

### 4. 主題頁完整性檢查

- 確認四個主題頁（資通安全、數位轉型、資料治理、人工智慧）均存在
- 確認每個主題頁的 `article_count` 與實際「相關文章」清單數量一致

### 5. index.md 完整性檢查

- 確認 index.md 中的文章總數與 `wiki/articles/` 實際檔案數一致
- 列出在 articles/ 存在但 index.md 未收錄的文章

### 6. 輸出健檢報告

```
📋 Wiki 健檢報告 — [今日日期]

✅ 通過項目
- ...

⚠️ 問題項目
- 孤立文章：N 篇（列出檔名）
- log 不一致：N 項
- index 缺漏：N 篇
- 主題頁計數錯誤：N 個

💡 建議
- ...
```
```

---

## Task 8：Notion 初始結構建置

**Files:**
- 修改：`CLAUDE.md`（填入 Notion 頁面 ID）

此步驟為互動式，需要使用者提供 Notion 頁面 ID。

- [ ] **Step 1：引導使用者取得 Notion 頁面 ID**

向使用者說明：
```
請在 Notion 中建立一個名為「個人AI知識庫」的頂層頁面，
然後複製該頁面 URL 最後一段 32 碼的字串（即頁面 ID）。

範例 URL：https://www.notion.so/個人AI知識庫-abc123def456...
頁面 ID：abc123def456...（最後 32 碼）

請提供頁面 ID：
```

- [ ] **Step 2：使用 Notion MCP 建立子頁面結構**

取得頁面 ID 後，使用 `notion-create-pages` 工具在頂層頁面下建立：
1. 「📋 索引」子頁面 — 貼入 `wiki/index.md` 的內容
2. 「📁 文章摘要」子頁面 — 空白容器頁
3. 「📁 主題頁面」子頁面 — 空白容器頁，再在其下建立四個主題子頁面（資通安全、數位轉型、資料治理、人工智慧），各貼入對應 `wiki/topics/` 的內容
4. 「📄 處理紀錄」子頁面 — 貼入 `wiki/log.md` 的內容

- [ ] **Step 3：將所有 Notion 頁面 ID 填入 CLAUDE.md**

取得各子頁面建立後回傳的 ID，更新 `CLAUDE.md` 的「Notion 設定」區塊：

```markdown
## Notion 設定

- **Notion 頂層頁面 ID：** `{32碼ID}`
- **子頁面對應：**
  - 索引頁 ID：`{32碼ID}`
  - 文章摘要資料夾 ID：`{32碼ID}`
  - 主題頁面資料夾 ID：`{32碼ID}`
  - 處理紀錄頁 ID：`{32碼ID}`
```

---

## Task 9：冒煙測試

以一篇樣本文章驗證完整流程。

- [ ] **Step 1：建立測試用樣本文章**

在 `raw/` 建立 `test-sample.md`，內容如下：

```markdown
# 零信任架構在政府機關的導入挑戰

本文探討政府機關導入零信任架構（Zero Trust Architecture）時面臨的三大挑戰：
身份驗證整合、現有系統改造成本，以及跨機關協調機制的建立。

零信任架構的核心原則是「永不信任，永遠驗證」（Never Trust, Always Verify），
要求每次存取均需完整身份驗證，不論來自內部或外部網路。

根據NIST SP 800-207標準，政府機關應建立微分段（Micro-segmentation）機制，
並配合EDR工具強化端點安全性。
```

- [ ] **Step 2：執行 /ingest**

在 Claude Code 中執行 `/ingest`，確認：
- 偵測到 `test-sample.md` 為未處理檔案
- 生成 `wiki/articles/2026-04-08-零信任架構在政府機關的導入挑戰.md`（或類似檔名）
- 更新 `wiki/topics/資通安全.md`（article_count 變為 1）
- 更新 `wiki/index.md`（文章總數變為 1）
- `wiki/log.md` 新增一筆紀錄
- Notion 同步成功（或回報具體錯誤）

- [ ] **Step 3：確認文章摘要頁格式正確**

讀取生成的文章摘要頁，確認包含：
- YAML frontmatter（title、source、date、topics）
- `## 摘要` 區塊（正體中文）
- `## 重點整理` 區塊（條列式）
- `## 相關主題` 區塊（包含 `[[topics/資通安全]]`）

- [ ] **Step 4：執行 /lint 確認健檢通過**

執行 `/lint`，預期：
- 無孤立文章
- log.md 與 articles/ 一致
- 主題頁計數正確
- index.md 完整

- [ ] **Step 5：刪除測試樣本（可選）**

若冒煙測試通過，可刪除 `raw/test-sample.md` 與對應的 wiki 頁面，或保留作為範例。

---

## 自我審查

**規格覆蓋度：**
- ✅ 目錄結構（Task 1）
- ✅ 文章摘要頁格式（Task 5 Step 3d）
- ✅ 主題綜合頁格式（Task 3）
- ✅ 索引與 log（Task 2）
- ✅ /ingest 完整流程（Task 5）
- ✅ PDF 處理（Task 5 Step 3a）
- ✅ 圖片下載與本地化（Task 5 Step 3c、3d）
- ✅ /query 指令（Task 6）
- ✅ /lint 指令（Task 7）
- ✅ Notion 同步結構（Task 8）
- ✅ CLAUDE.md schema（Task 4）
- ✅ 正體中文語言規範（CLAUDE.md 與各指令）
- ✅ immutable raw/ 原則（CLAUDE.md 與 /ingest）
- ✅ log.md append-only（/ingest Step 3h）
