# 個人AI知識庫設計規格

**日期：** 2026-04-08
**狀態：** 已核准

---

## 一、背景與目標

建立一套以 LLM Wiki 模式運作的個人工作知識庫，聚焦四大主題：**資通安全、數位轉型、資料治理、人工智慧**。

知識庫以本地 Markdown 檔案為 source of truth，Notion 作為閱覽介面，兩者內容保持一致。使用者將網路文章（Markdown 格式）存入原始資料夾後，執行 `/ingest` 指令即可完成全部處理流程。

---

## 二、目錄結構

```
個人AI知識庫/
├── raw/                        # 原始文章（使用者存入，Claude 唯讀）
│   ├── *.md
│   ├── *.pdf
│   └── assets/                 # 從文章下載的圖片（Claude 寫入）
├── wiki/                       # Claude 維護的知識庫
│   ├── articles/               # 文章摘要頁
│   │   └── YYYY-MM-DD-標題.md
│   ├── topics/                 # 主題綜合頁
│   │   ├── 資通安全.md
│   │   ├── 數位轉型.md
│   │   ├── 資料治理.md
│   │   └── 人工智慧.md
│   ├── index.md                # 全站索引
│   └── log.md                  # 處理紀錄（append-only）
├── docs/                       # 規格與設計文件
│   └── superpowers/specs/
└── CLAUDE.md                   # Wiki schema：規則、慣例、工作流程
```

---

## 三、頁面格式

### 文章摘要頁（`wiki/articles/YYYY-MM-DD-標題.md`）

```markdown
---
title: 文章標題
source: raw/ 原始檔名
date: YYYY-MM-DD
topics: [資通安全, 零信任]
---

## 摘要
2-3 段核心內容摘要（正體中文，即使原文為英文亦翻譯）

## 重點整理
- 要點一
- 要點二
- 要點三

## 相關主題
[[topics/資通安全]], [[topics/零信任架構]]
```

### 主題綜合頁（`wiki/topics/主題名稱.md`）

```markdown
---
title: 主題名稱
updated: YYYY-MM-DD
article_count: 數字
---

## 概述
跨文章的綜合理解與現況分析，每次 ingest 後更新

## 關鍵概念
- 概念一（附簡要說明）
- 概念二

## 相關文章
- [[articles/YYYY-MM-DD-文章A]]
- [[articles/YYYY-MM-DD-文章B]]

## 待釐清問題 / 矛盾點
- （如有跨文章矛盾或尚待補充的議題，記於此處）
```

### 索引（`wiki/index.md`）

每次 ingest 後自動更新，列出所有文章摘要頁與主題頁，附一行說明與更新日期。

### 處理紀錄（`wiki/log.md`）

Append-only，每筆格式：
```
## [YYYY-MM-DD] ingest | 檔名
- 生成文章頁：wiki/articles/...
- 更新主題頁：資通安全、人工智慧
```

---

## 四、指令設計

### `/ingest`
主要處理指令，執行步驟：

1. 掃描 `raw/` 找出 `log.md` 中未記錄的新 `.md` 與 `.pdf` 檔（原始檔案不移動、不刪除，保持 immutable；已處理與否完全以 `log.md` 為判斷依據）
2. 逐篇處理：
   - **Markdown 文章：** 直接讀取內容
   - **PDF 文件：** 使用 Claude 的 PDF 讀取能力擷取文字內容
   - 生成正體中文摘要與重點整理
   - 判斷所屬主題（可跨多個主題）
   - **圖片處理：** 掃描原始文章中的外部圖片連結，下載至 `raw/assets/`，在 wiki 文章頁中以本地路徑取代（不修改 `raw/` 原始檔）
   - 建立 `wiki/articles/` 文章摘要頁（圖片連結使用本地路徑）
   - 更新相關 `wiki/topics/` 主題頁
   - 更新 `wiki/index.md`
   - 透過 Notion MCP 建立或更新 Notion 對應頁面
3. 寫入 `log.md` 處理紀錄
4. 回報：本次處理篇數、更新主題頁清單

### `/query 問題`
針對 wiki 內容提問。Claude 讀取 `index.md` 找到相關頁面，讀取後回答，並標注引用來源。

### `/lint`
Wiki 健檢，檢查：
- 孤立頁面（無任何主題頁連結）
- 主題頁間的矛盾敘述
- 重要概念已提及但缺少獨立頁面
- `log.md` 與 `articles/` 的一致性

---

## 五、Notion 同步結構

Notion 端頂層頁面「**個人AI知識庫**」，結構如下：

```
個人AI知識庫
├── 📋 索引
├── 📁 文章摘要
│   └── （每篇文章一個子頁面）
├── 📁 主題頁面
│   ├── 資通安全
│   ├── 數位轉型
│   ├── 資料治理
│   └── 人工智慧
└── 📄 處理紀錄
```

- 本地 Markdown 為 source of truth
- Notion 為閱覽介面，每次 `/ingest` 後自動同步
- 頁面已存在則覆寫內容
- 初次建置時引導使用者提供 Notion 目標頁面 ID

---

## 六、語言規範

- 所有 wiki 內容（摘要、重點、概述）一律使用**正體中文**
- 原文為英文的文章，摘要翻譯為正體中文，保留關鍵英文術語（如 Zero Trust、EASM）
- 專業術語可中英並列，格式：`零信任架構（Zero Trust）`

---

## 七、CLAUDE.md 角色

`CLAUDE.md` 是 wiki 的 schema 文件，記載：
- 目錄結構慣例
- 頁面格式規範
- 四大主題定義與分類規則
- `/ingest`、`/query`、`/lint` 的詳細執行步驟
- Notion 頁面 ID 設定

Claude 每次開啟工作階段時讀取此檔案，確保跨對話行為一致。

---

## 八、技術依賴

| 元件 | 用途 |
|------|------|
| Claude Code | 主要執行環境 |
| Notion MCP | Notion 頁面建立與更新 |
| 本地檔案系統 | Markdown 儲存 |
| Obsidian Web Clipper（建議） | 網路文章轉 Markdown |

---

## 九、範圍外（本次不實作）

- File Watcher 自動觸發（方案 A/B）
- 向量搜尋引擎（qmd 等）
