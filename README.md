# ARDGE — 共同供應契約專區

ARDGE 電腦軟體共同供應契約上架品項的規格公告頁，以 **Astro** 建置，部署於 **GitHub Pages**。

- 網址：https://ardge-field.github.io/ardge-procure-supply/
- 頁首／頁尾與 ardge.com 官網一致（含頂層「共同供應契約專區」），設計 tokens 取自官網。
- 只寫事實，不放價格與行銷文案。

## 本地開發

```bash
npm install
npm run dev      # http://localhost:4321/ardge-procure-supply/
npm run build    # 正式建置（GitHub Pages 路徑），輸出至 dist/
npm run preview  # 預覽 build 結果

# 審查用預覽：dist/index.html 可直接雙擊開啟（file://）
npx astro build --config astro.review.config.mjs
```

- `astro.config.mjs` 維持正式部署設定（`site: https://ardge-field.github.io`、`base: /ardge-procure-supply`），不要改成審查模式。
- 審查用預覽一律用 `astro.review.config.mjs`。

## 部署到 GitHub Pages

repo：`ardge-field/ardge-procure-supply`（Settings → Pages → Source 為 **GitHub Actions**）。

推送到 `main` 分支後，`.github/workflows/deploy.yml` 會自動 build 並部署，**push main 即上線**。

### 綁定自訂網域（選用）

若要掛到 `ardge.com` 子網域（例如 `procure.ardge.com`）：

- 把 `astro.config.mjs` 的 `base` 改為 `'/'`、`site` 改為正式網域。
- 在 `public/` 放一個 `CNAME` 檔，內容為你的網域。
- 於 DNS 設定 CNAME 指向 `ardge-field.github.io`。

## 建立正式 Release（自動打包）

`.github/workflows/release.yml` 會在推送符合 `v*.*.*` 的 git tag 時自動觸發：build 網站、打包原始碼與 `dist/` 建置產物成兩個 zip，並建立 GitHub Release 附上這兩個檔案。

發新版本：

```bash
git tag -a v1.6.0 -m "v1.6 <說明>"
git push origin v1.6.0
```

完成後到 repo 的 **Releases** 分頁即可看到 `ardge-procure-supply-src-vX.Y.Z.zip` 與 `ardge-procure-supply-site-vX.Y.Z.zip`。

- 已使用的 tag：v1.0.0（v0.9 單品頁內容）、v1.1.0 ~ v1.5.0。發版前先 `git ls-remote --tags origin` 確認不撞名。
- tag `vN.N.0` 對應交付檔版本 `vN.N`。

## 內容來源與維護

資料來源為共契「公開徵求輸入資料欄位」BOM（輸入欄位工作表）。

| 內容 | 位置 |
|---|---|
| 上架品項（料號、品項名稱、計費方式、產品功能規格、須搭配軟體品項；可選 `points` 條列） | `src/pages/index.astro` 的 `items` 陣列 |
| 建議硬體規格（ARX-100 基礎版，GB10） | 同檔 `hardware` 陣列 |
| 分頁列段落 | 同檔 `tabs` 陣列 |
| 供應商資格、橫幅文字 | 同檔頁面區塊 |
| 頁首選單（產品／解決方案／支援／關於我們） | `src/components/Header.astro` |
| 頁尾連結 | `src/components/Footer.astro` |
| 設計 tokens、`title`、`description` | `src/layouts/BaseLayout.astro` |

- 頁面不放 BOM 的價格、獨特性、需求規格、驗收交付文件與交付軟體及數量。
- 段落內文字（含標籤、欄名、小標）一律 15px。
- 圖片（logo 等）以 `www.ardge.com` 絕對網址引用，不隨專案打包。
- 官網導覽會無預警改版，每次發版前重新比對頁首／頁尾。

## 結構

```
ardge-procure-supply/
├─ astro.config.mjs               # 正式部署設定
├─ astro.review.config.mjs        # 審查用預覽（file://）
├─ package.json
├─ .github/workflows/deploy.yml   # push main → GitHub Pages
├─ .github/workflows/release.yml  # tag v*.*.* → GitHub Release
├─ public/favicon.svg
└─ src/
   ├─ layouts/BaseLayout.astro
   ├─ components/Header.astro
   ├─ components/Footer.astro
   └─ pages/index.astro
```
