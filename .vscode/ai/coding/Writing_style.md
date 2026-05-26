# Writing Style — 筆記語氣與風格規約

> 約定**怎麼寫**，不約定**寫什麼**。寫什麼由 `product-business/Knowledge_model.md` 與 `coding/Note_templates.md` 決定。

## 核心原則

1. **一頁一概念**。如果一頁要兩個 H2 才能講完兩件事，就拆兩頁。
2. **Summary 是契約**。讀者只看 Summary 也能拿到主要訊息。寫完整篇後回頭重寫 Summary。
3. **可複製可執行**。所有指令碼能不修改地貼到 PowerShell / Bash 跑出預期結果。
4. **解釋為什麼，不只是怎麼做**。「觀察」段是這份筆記與 Stack Overflow 的差別所在。

## 語氣

- 用**書面但口語化**的繁體中文。避免冗詞（「我們可以這樣做」→「這樣寫」）。
- 技術名詞用英文（PowerShell、Cmdlet、parameter set），不翻成中文。
- 第一人稱用「自己」或省略，少用「我」。讀者是未來的自己。
- 對讀者下指令時用中性祈使句（「先 `cd` 到目標目錄」），不用「請你」。

## 結構慣例

### Heading
- `title` 是 H1，由 Starlight 渲染，**body 不要再寫 `#`**。
- Body 從 `##` 起。`##` 之間語意要彼此正交。
- 同階 `##` 數量盡量壓在 7 以內，多了就拆頁。

### 列表
- 同一份清單只用一種符號。`-` 為預設。
- 條目超過 8 個改用表格。

### 表格
- 用於：屬性對照、優劣對照、版本對照、欄位定義。
- 不用於：流程（用編號清單）、長段落（用一般段落）。

### Code block
- 一定加語言 tag：` ```powershell `、` ```bash `、` ```yaml `。
- 範例輸入後若需要展示輸出，**用兩個獨立 block**，不要 inline 混合。
- 註解用該語言的註解符號（PowerShell 用 `#`），不要混 markdown 註解。

### 連結
- 內部：相對 markdown 路徑 `[label](../path/)`。
- 外部：用官方來源，避免 SEO 農場。
- 不裸貼 URL；至少加 `[label](url)`。

## 約定用語

| 中文 | 英文 / 寫法 | 不要寫 |
|---|---|---|
| 命令列指令 | command / cmdlet | 「指令」單獨用易混淆 |
| 參數 | parameter（API context） / argument（傳值 context） | 混用 |
| 旗標 | switch | 「flag」（口語 OK，文件正式名是 switch） |
| 預設 | default | 「預設值」反而冗，視場合 |
| 物件 | object | — |
| 管線 | pipeline | 「管道」 |

## 何時加觀察 / 何時不加

**加**：
- 揭露設計動機（為什麼參數是 Position 0？）
- 提供心智模型（pipeline 是物件不是字串）
- 把局部知識連到更大模式（pipeline binding 三規則）

**不加**：
- 重述 summary
- 沒實際體會的猜想
- 抱怨

## 規格 vs 解釋

官方文件存在的事實 → 簡短列出 + 連到官方頁面，不複製。
官方文件**沒寫清楚或要對照才懂**的部分 → 這才是這份筆記真正的價值。優先寫這部分。

## 何時用 MDX 元件

預設用 `.md`。換 `.mdx` 的條件：

| 需求 | 元件 |
|---|---|
| 多種等價寫法切換（PS / Bash） | `<Tabs>` / `<TabItem>` |
| 編號步驟 | `<Steps>` |
| 警告 / 提醒 | `<Aside type="caution">` |
| Landing 卡片 | `<Card>` / `<CardGrid>` |

```mdx
import { Tabs, TabItem, Aside, Steps } from '@astrojs/starlight/components';
```

## 不要

- 不要寫「日後補充」「TODO」「待研究」進正文。要列就放最後一節，並標 `status: draft` 在 frontmatter。
- 不要把對話紀錄 / 終端 transcript 整段貼進來。萃取結論。
- 不要堆疊 emoji。`✅`、`❌` 限用於對照清單；其他場合避免。
