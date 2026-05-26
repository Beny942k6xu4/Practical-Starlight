# Practical-Starlight

長期維護的學習筆記網站，使用 **Astro + Starlight** 建置，部署於 GitHub Pages。

是兩個並行實作中的「**正式維護版**（source of truth）」。
副本實作：[Practical-Collections](https://github.com/Beny942k6xu4/Practical-Collections)。

- 線上網址：<https://Beny942k6xu4.github.io/Practical-Starlight/>
- 框架：Astro `6.3.7` + @astrojs/starlight `0.39.2`
- Node：`>=20`（CI 用 `22`）
- 套件管理：pnpm `11.0.8`

---

## 本機開發

```powershell
# 1. 進入專案
Set-Location "C:\project\server\sites\Practical-Starlight"

# 2. 安裝依賴（首次或 lockfile 變更後）
pnpm install

# 3. 啟動開發伺服器（http://localhost:4321/Practical-Starlight/）
pnpm dev

# 4. 產生靜態檔
pnpm build

# 5. 預覽 build 結果
pnpm preview
```

> 因為 `base = /Practical-Starlight/`，本機網址會帶這層前綴。**這是正確行為**。

---

## 內容組織

```text
src/content/docs/
├── index.md                                   # 首頁 (splash)
├── meta/principles.md                         # 知識組織原則
└── domains/
    └── powershell/
        ├── index.md                           # PowerShell 領域入口
        └── rename-item/
            ├── index.md                       # Rename-Item 主題總覽
            └── path.md                        # -Path 參數
```

新增頁面只要在 `src/content/docs/` 下放 `.md` / `.mdx`，並在 `astro.config.mjs` 的 `sidebar` 加入連結。

---

## 部署流程（GitHub Pages）

### 一次性設定（每個 repo 各做一次）

1. 在 GitHub 建立 repo `Practical-Starlight`（你已建立）。
2. 進入 **Settings → Pages**：
   - **Source** 選 **GitHub Actions**（**這步驟必須做**，否則 deploy job 會 403）。
3. 確認 **Settings → Actions → General → Workflow permissions** 為 **Read and write permissions**。

### 首次推送

```powershell
Set-Location "C:\project\server\sites\Practical-Starlight"

git init -b main
git add .
git commit -m "chore: initial scaffold (Astro + Starlight)"
git remote add origin git@github.com:Beny942k6xu4/Practical-Starlight.git
git push -u origin main
```

推送後 GitHub Actions 會自動執行 `.github/workflows/deploy.yml`：

1. `pnpm install --frozen-lockfile`
2. `pnpm build`
3. 上傳 `dist/` 為 Pages artifact
4. `actions/deploy-pages@v4` 發布

完成後可在 **Actions** 分頁查看狀態，並於 <https://Beny942k6xu4.github.io/Practical-Starlight/> 驗證。

### 後續更新

```powershell
git add .
git commit -m "docs: <你的更動>"
git push
```

Push 到 `main` 即觸發部署。

---

## 重要設定點

- `astro.config.mjs` 的 `site` + `base` 對應 GitHub Pages 的網址結構。**改 repo 名要同步改 `base`。**
- `trailingSlash: 'always'`：與 GitHub Pages 的預設導向一致，避免內部連結 404。
- `.npmrc` 設 `save-exact=true`：所有 `pnpm add` 都會 pin 精確版本，避免 latest 漂移。
- 內部連結用相對 markdown 路徑（如 `./path.md`、`../`），Starlight 會自動 resolve 並含 base path。

---

## 內容寫作規範

每篇 note 建議含：

- frontmatter：`title`、`description`
- Summary（一句話結論）
- 參數屬性 / 概念定位
- Practical commands
- Observations
- Common mistakes
- Related（內部相對連結）
- External references（官方文件）

不要直接貼 terminal transcript；整理成「指令 → 結果 → 觀察 → 結論」。

---

## 與 Practical-Collections 的關係

| 項目         | Practical-Starlight | Practical-Collections                     |
| ------------ | ------------------- | ----------------------------------------- |
| 角色         | 正式維護版          | 學習用副本                                |
| 框架         | Astro + Starlight   | Astro + Content Collections (自製 layout) |
| 內容變更流程 | **先在這裡改**      | 改完後同步過去                            |
| 長期承諾     | 持續維護            | 學完 Astro 後可凍結                       |
