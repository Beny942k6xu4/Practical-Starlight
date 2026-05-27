# Practical-Starlight

實作型學習筆記的部署站台，使用 **Astro + Starlight** 建置，發佈到 GitHub Pages。

- 上線網址：<https://Beny942k6xu4.github.io/Practical-Starlight/>
- 內容來源：[Practical-Notes](https://github.com/Beny942k6xu4/Practical-Notes)（**source of truth**）
- 技術：Astro `6.x` + `@astrojs/starlight` `0.39.x`
- Node：`>=20`
- 套件管理：`pnpm`

## 職責邊界

| 在哪維護                           | 維護什麼                                                             |
| ---------------------------------- | -------------------------------------------------------------------- |
| **Practical-Notes**                | 所有 concept 內容、知識結構、Markdown                                |
| **Practical-Starlight**（本 repo） | Astro / Starlight 設定、版面、sidebar 規則、主題、相依套件、CI、部署 |

> 內容**不要**寫在這裡。寫在 Practical-Notes，push 後 CI 會自動拉進來重建。

## 本地開發

```powershell
Set-Location 'C:\project\Practical-Starlight'

# 安裝依賴（首次或 lockfile 變動後）
pnpm install

# 拉最新 Practical-Notes 內容到 src/content/docs/（同步腳本）
pnpm run sync

# 開啟本地預覽 http://localhost:4321/Practical-Starlight/
pnpm dev

# 完整 build
pnpm build

# 預覽 build 結果
pnpm preview
```

> 路徑前綴是 `/Practical-Starlight/`（GitHub Pages 子路徑部署），所以 dev / preview 的 URL 都帶這層。

## 目錄結構

```
.
├── astro.config.mjs        Astro 與 Starlight 設定（site、base、sidebar、theme）
├── scripts/
│   └── sync-content.mjs    從 Practical-Notes 拉內容到 src/content/docs/
├── src/
│   ├── content.config.ts   Content Collections 設定（schema）
│   └── content/
│       └── docs/           build 時的內容（由 sync 腳本產生，不手動編輯）
└── .github/workflows/
    └── deploy.yml          repository_dispatch 觸發 → fetch Notes → build → 部署 Pages
```

## 何時需要動這個 repo

- 調整 sidebar 分組或排序規則
- 升級 Astro / Starlight 版本
- 修改 site title、social links、theme、首頁 hero
- 改 `sync-content.mjs` 的拉取規則
- 改部署 workflow

## 部署流程

```
Practical-Notes  --push-->  GitHub
                              │
                              ├── notify-starlight.yml
                              │     └── repository_dispatch 給 Practical-Starlight
                              ▼
                         deploy.yml
                              │
                              ├── checkout Practical-Notes
                              ├── pnpm install
                              ├── pnpm run sync
                              ├── pnpm build
                              └── 發佈到 gh-pages
```

cron 備援：即使 dispatch 沒觸發，每天 03:17 UTC 會自動 build 一次。

## 規則底線

- 內容寫在 Practical-Notes，本 repo 只管「怎麼長」。
- `src/content/docs/` 由同步腳本產出，**不要**手動 commit 內容檔。
- 升級框架版本前，先在本地 `pnpm build` 驗證再 push。
- `base = /Practical-Starlight/` 與 GitHub Pages 子路徑綁定，**不要**任意改。

## 相關專案

- [Practical-Notes](https://github.com/Beny942k6xu4/Practical-Notes) — 內容 source of truth
