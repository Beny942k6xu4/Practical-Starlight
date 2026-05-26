# Note Lifecycle — 從草稿到穩定的促升流程

> 筆記從「想到」到「穩定」之間經過五個狀態。這份文件講狀態怎麼轉換、轉換時要做什麼。

## 狀態機

```
   draft  →  review  →  stable  →  (refactor 後可降為 draft 再循環)
     ↑          ↓
     └─ promote/merge ──── promote (整段位置改變時)
```

| 狀態 | 標示 | 意義 |
|---|---|---|
| **draft** | 沒進 sidebar；或 sidebar 有但 frontmatter `draft: true` | 還在思考、可能拆 / 改名 / 廢棄 |
| **review** | 在 sidebar 內，但 description 標 `[review]` 前綴 | 結構穩定，內容待自我審視 |
| **stable** | 正常出現於 sidebar、無 `[review]` 前綴 | 可以引用、可以對外分享 |

> 目前 Starlight frontmatter 沒有 `status` 欄位；用「是否在 sidebar」+「description 前綴」表示狀態，足夠輕量。要嚴格化的話再加 schema。

## Promote 流程（draft → review）

觸發條件：
- 內容寫完
- 已有 Summary、Related、External references 三節

執行步驟：
1. 把 frontmatter `draft: true` 拿掉（若有）。
2. 在 `astro.config.mjs` sidebar 加入此頁。
3. 給 `sidebar.order` 一個暫定值（看周邊 concept 怎麼排）。
4. 在 description 開頭加 `[review]` 前綴。
5. `pnpm build` 確認 sidebar 沒壞。
6. commit：`docs(<skill>): promote <concept> to review`

## Promote 流程（review → stable）

觸發條件（任一即可）：
- 寫完三天內再讀一遍，沒想要動的地方
- 真的去查資料時用到了這頁，順手沒大改

執行步驟：
1. 拿掉 description 的 `[review]` 前綴。
2. 必要時微調 sidebar.order。
3. commit：`docs(<skill>): mark <concept> stable`

## Promote 流程（concept → skill / skill → topic）

當一個原本以為是 concept 的東西，發現可以拆成多個 concept：

1. 在原本位置建一個資料夾，把原檔改成資料夾的 `index.md`。
2. 在 `index.md` 內把內容改成 skill landing 樣板（見 `coding/Note_templates.md`）。
3. 把原內容拆到新建的 concept 檔案中。
4. 更新 sidebar：把原本一條連結改成巢狀。
5. 更新所有指向舊 URL 的內部連結。
6. commit：`refactor(docs): promote <name> from concept to skill`

> ⚠️ URL 會變。如果該頁已經被外部引用，提交時在 commit message 註明 URL 變動。

## Refactor 流程（stable → draft）

觸發條件：發現結構錯誤、與新內容衝突、發現更好的組織方式。

執行步驟：
1. 在 frontmatter 加 `draft: true` 暫時隱藏 build（可選）。
2. 修改內容 / 移動位置。
3. 修改後重新走 promote 流程。
4. commit：`refactor(docs): rework <concept>`

## Sidebar.order 的指派慣例

同一 skill 下的 concept 排序原則（依優先序）：
1. **學習順序**：新手會先用到的在前
2. **依賴順序**：A 解釋的東西被 B 引用 → A 在前
3. **頻率**：日常使用頻率高的在前

不確定就先給 `99`，等同 skill 下有兩三個 concept 後一次重新編號。

## Status 標示在 skill landing

在 skill landing 的 Concepts 表格用：
- `✅ stable`
- `_review_`
- `_規劃中_`（這個 concept 還沒開檔）

範例見 `rename/index.md`。
