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
