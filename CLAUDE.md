# 個人AI知識庫 Schema

## 基本資訊

- **工作目錄：** `C:\Users\trlinx.J913250\Documents\個人AI知識庫`
- **語言：** 正體中文（所有 wiki 內容一律使用正體中文，英文原文亦翻譯）
- **術語格式：** 中英並列，例如 `零信任架構（Zero Trust）`

## Notion 設定

- **Notion 頂層頁面 ID：** `33c57ac64d7480c18b8cd36fde564609`
- **子頁面對應：**
  - 索引頁 ID：`33c57ac64d7481708a13e33443f0a1d7`
  - 文章摘要資料夾 ID：`33c57ac64d748189ae40c00df022dc08`
  - 主題頁面資料夾 ID：`33c57ac64d748110a22dcd48d984a4fe`
  - 處理紀錄頁 ID：`33c57ac64d74812cbd46fbd2105d4a26`
- **主題頁面 ID：**
  - 資通安全：`33c57ac64d74816d9c6ad0bd7cc30351`
  - 數位轉型：`33c57ac64d7481248cadf93288aaaa7f`
  - 資料治理：`33c57ac64d748140ba0bd47762f0d97f`
  - 人工智慧：`33c57ac64d74811ca6afe5cd593eb1ae`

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
