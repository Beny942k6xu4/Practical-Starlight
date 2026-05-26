# Note Templates — 寫新 concept / skill / topic 頁時直接 copy

> 這份是寫筆記的「樣板倉庫」。每次新增頁面時，從這裡複製對應樣板，填空即可。樣板的欄位順序與 `product-business/Knowledge_model.md`、`coding/Content_authoring.md` 對齊。

---

## Concept Page Template（最常用）

放在 `src/content/docs/domains/<domain>/<subdomain>/<topic>/<skill>/<concept>.md`。

```md
---
title: <Concept 名稱，例：Path>
description: <一句話說明，會出現在 <meta> 與 sidebar tooltip>
sidebar:
  order: <skill 內排序，1 起算>
---

## 定位

```
<Domain> > <Subdomain> > <Topic> > <Skill> > <Concept>
```

## Summary

<一句話結論。讀者只看這行也要能拿到核心訊息。>

## 屬性表

| 項目 | 值 |
|---|---|
| 名稱 | `<...>` |
| 型別 | `<...>` |
| 預設值 | `<...>` |
| Mandatory | `<...>` |
| Position | `<...>` |
| Pipeline (by value) | `<...>` |
| Pipeline (by property name) | `<...>` |

> 不是 Cmdlet 參數的內容（例如概念性 concept）可以把這節改成「核心要點」項目清單。

## 典型用法

### 1. <用法 1>
```powershell
<可複製執行的範例>
```
<一句話解釋這個用法的場景與限制。>

### 2. <用法 2>
```powershell
<...>
```

### 3. <用法 3>
```powershell
<...>
```

## 與相鄰 concept 的對照

<說明這個 concept 與同 skill 內其他 concept 的角色差異。用 code block 對比最直觀。>

## 常見錯誤

- <錯誤 1>
- <錯誤 2>
- <錯誤 3>

## 觀察

<自己的洞見。為什麼設計成這樣？這個設計揭露了什麼模式？>

## Related

- [<Skill 總覽>](../)
- [<Topic 總覽>](../../)
- [<Subdomain 總覽>](../../../)
- _<相鄰 concept，例 NewName>（規劃中）_

## External references

- [<官方文件標題>](<url>)
- [<延伸文件>](<url>)
```

---

## Skill Landing Template

放在 `<skill>/index.md`。

```md
---
title: <skill 名稱，例：rename>
description: <說明這個 skill 是什麼能力，與哪些 Cmdlet/工具相關>
---

## 是什麼

<這個 skill 聚焦哪件事？它對應到哪個或哪些 Cmdlet？>

## 何時用、何時不用

- ✅ <典型場景 1>
- ✅ <典型場景 2>
- ❌ <反例 1，含建議的替代方案>
- ❌ <反例 2，含建議的替代方案>

## Concepts（依學習順序）

| 順序 | Concept | 對應參數 / 對應觀念 | 狀態 |
|---|---|---|---|
| 1 | **[<Concept A>](./<concept-a>/)** | `-<Param>` | ✅ stable |
| 2 | <Concept B> | `-<Param>` | _規劃中_ |
| 3 | <Concept C> | `-<Param>` | _規劃中_ |

## 重點觀察

- <跨 concept 的洞見 1>
- <跨 concept 的洞見 2>

## 外部參考

- [<Cmdlet 官方文件>](<url>)
- [<相關 about_ 主題>](<url>)
```

---

## Topic Landing Template

放在 `<topic>/index.md`。

```md
---
title: <topic 名稱>
description: <說明這個 topic 為什麼成為一個學習單位>
---

## 範圍

<這個 topic 收錄什麼？想培養什麼直覺？>

## Skills

- **[<Skill A>](./<skill-a>/)** — <一句話描述>
- **[<Skill B>](./<skill-b>/)** — <一句話描述>

> 之後預期擴充：<尚未寫但已預想的 skill 名稱>。

## 學習順序

<順序怎麼決定？讀者應該怎麼進場？>
```

---

## Subdomain / Domain Landing Template

放在 `<subdomain>/index.md` 或 `<domain>/index.md`。

```md
---
title: <名稱>
description: <一句話定位>
---

## 範圍

<這個 (sub)domain 涵蓋哪些技術或場景？邊界在哪？>

## Topics（或 Subdomains）

- **[<X>](./<x>/)** — <一句話描述>

> 之後預期擴充：<...>。

## 外部參考

- [<官方入口>](<url>)
```

---

## Frontmatter Quick Reference

Starlight 接受的 frontmatter 欄位（最常用）：

| 欄位 | 用途 |
|---|---|
| `title` | **必填**。頁面 H1 與 sidebar 顯示。 |
| `description` | `<meta>` 與搜尋結果。 |
| `sidebar.order` | 同階層排序，小到大。 |
| `sidebar.label` | sidebar 顯示文字，覆蓋 `title`。 |
| `sidebar.badge` | `{ text: 'New', variant: 'tip' \| 'note' \| 'success' \| 'caution' \| 'danger' }` |
| `sidebar.hidden` | `true` 不顯示在 sidebar（但頁面仍存在）。 |
| `template` | `'doc'`（預設）或 `'splash'`（hero 首頁）。 |
| `hero` | `template: splash` 才會生效。 |
| `tableOfContents` | `{ minHeadingLevel: 2, maxHeadingLevel: 3 }` |
| `lastUpdated` | `true` 顯示 git 最後更新時間。 |
| `draft` | `true` 在 production build 時跳過此頁。 |
