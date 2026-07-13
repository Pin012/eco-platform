# 生態檢核資訊系統整合平台｜README 開發筆記

本專案是一個以 React + Vite 建置的前端工具平台，目標是整合生態檢核作業常用資訊入口，提供工程關注議題查詢、數位地圖疊圖、FAQ 知識庫與植栽建議等模組。

> 目前狀態：前端原型／資料查詢工具。部分資料為前端靜態資料或外嵌地圖；若要接正式後端、資料庫或 AI API，需另行確認介面規格與部署環境。

---

## 1. 專案功能範圍

| 模組 | 路由 | 說明 | 主要檔案 |
| --- | --- | --- | --- |
| 首頁儀表板 | `/` | 顯示各工具入口卡片 | `src/pages/Dashboard.tsx` |
| 工程關注議題工具 | `/issues` | 依「設施」與「類型」篩選關注議題資料 | `src/pages/FocusedIssues.tsx`, `src/data/issuesData.ts` |
| 數位地圖工具 | `/map` | 輸入經緯度後更新外嵌 Google My Maps 顯示中心 | `src/pages/DigitalMap.tsx` |
| FAQ 知識庫 | `/faq` | 依分類顯示常見問題，支援展開／收合 | `src/pages/FAQList.tsx`, `src/data/faqData.ts` |
| 植栽建議工具 | `/plants` | 植栽推薦模組 UI，尚待接正式資料來源或 API | `src/pages/PlantingSuggestion.tsx` |

---

## 2. 技術架構

### 2.1 前端技術

- React `19.0.1`
- React DOM `19.0.1`
- React Router DOM `7.16.0`
- Vite `6.2.3`
- TypeScript `~5.8.2`
- Tailwind CSS `4.1.14`，透過 `@tailwindcss/vite` 載入
- UI icon：`lucide-react`
- 動畫：`motion`

### 2.2 專案型態

- 目前是 SPA（Single Page Application）前端專案。
- 路由定義集中於 `src/App.tsx`。
- 頁面元件集中於 `src/pages/`。
- 共用元件集中於 `src/components/`。
- 靜態資料集中於 `src/data/`。
- 目前沒有 Supabase、Cloudflare Workers、後端 API 或資料庫設定檔。

### 2.3 需確認事項

以下項目目前在程式碼中尚未形成完整功能，請在開發前先確認：

- `@google/genai` 已列於 dependencies，但目前前端程式未直接呼叫 Gemini API。
- `.env.example` 保留 `GEMINI_API_KEY` 與 `APP_URL`，但目前主要 source code 未讀取這兩個環境變數。
- `metadata.json` 宣告 AI Studio server-side Gemini capability；若部署目標不是 Google AI Studio，需確認是否仍需要。
- `index.html` 標題仍為 `My Google AI Studio App`；若要正式上線，建議另開任務調整頁面 title 與 SEO metadata。

---

## 3. 目錄結構

```text
.
├── README.md
├── package.json
├── package-lock.json
├── index.html
├── metadata.json
├── vite.config.ts
├── tsconfig.json
├── .env.example
└── src
    ├── App.tsx
    ├── main.tsx
    ├── index.css
    ├── types.ts
    ├── components
    │   ├── ContourOverlay.tsx
    │   └── Layout.tsx
    ├── data
    │   ├── faqData.ts
    │   └── issuesData.ts
    └── pages
        ├── Dashboard.tsx
        ├── DigitalMap.tsx
        ├── FAQList.tsx
        ├── FocusedIssues.tsx
        └── PlantingSuggestion.tsx
```

---

## 4. 本機開發環境設定

以下步驟假設使用者尚未完成任何設定，請依序執行。

### 4.1 安裝 Node.js

1. 到 Node.js 官方網站下載安裝檔：<https://nodejs.org/>
2. 建議安裝 Node.js LTS 版本。
3. 安裝完成後，打開終端機執行：

```bash
node -v
npm -v
```

確認兩個指令都有輸出版本號後再繼續。

### 4.2 取得專案原始碼

若你使用 GitHub：

1. 登入 GitHub。
2. 進入本專案 repository 頁面。
3. 點選 `Code`，複製 HTTPS 或 SSH clone URL。
4. 在本機終端機執行：

```bash
git clone <請貼上你的 repository URL>
cd eco-platform
```

若已經在專案資料夾內，直接確認目前路徑：

```bash
pwd
```

### 4.3 安裝套件

```bash
npm install
```

> 本專案已包含 `package-lock.json`。若在 CI 或乾淨環境中安裝，建議使用 `npm ci` 以鎖定相同依賴版本。

### 4.4 建立本機環境變數檔

目前程式碼未直接讀取 `GEMINI_API_KEY` 或 `APP_URL`，但專案保留 `.env.example` 作為 AI Studio／未來 API 串接參考。

若需要建立本機環境變數檔，請執行：

```bash
cp .env.example .env.local
```

接著打開 `.env.local`，依實際情況修改：

```env
GEMINI_API_KEY="MY_GEMINI_API_KEY"
APP_URL="MY_APP_URL"
```

> 需確認：目前 source code 沒有使用這兩個變數；不要把正式 token、API key 或密碼提交到 Git。

### 4.5 啟動開發伺服器

```bash
npm run dev
```

預設會啟動 Vite dev server：

```text
http://localhost:3000
```

若終端機顯示不同網址，請以終端機輸出為準。

---

## 5. 可用指令

| 指令 | 用途 | 備註 |
| --- | --- | --- |
| `npm run dev` | 啟動本機開發伺服器 | Vite，port `3000`，host `0.0.0.0` |
| `npm run build` | 建立 production build | 輸出至 `dist/` |
| `npm run preview` | 預覽 build 結果 | 需先執行 `npm run build` |
| `npm run lint` | TypeScript 型別檢查 | 實際執行 `tsc --noEmit` |
| `npm run clean` | 清除 build 產物與 `server.js` | 執行 `rm -rf dist server.js` |

---

## 6. 開發流程建議

### 6.1 修改前先確認架構

每次修改前，請先確認：

1. 要改的是頁面、資料、共用元件還是設定檔。
2. 是否會影響既有路由命名。
3. 是否會影響靜態資料格式。
4. 是否需要新增環境變數。
5. 是否需要更新 README 或 `.env.example`。

### 6.2 最小化修改原則

- 優先 patch 現有檔案，不任意改目錄結構。
- 不擅自更改 API 命名、路由命名或資料欄位名稱。
- 不新增大型框架依賴，除非已確認必要性與維護成本。
- 修改後至少執行：

```bash
npm run lint
npm run build
```

### 6.3 建議 PR 說明格式

每次 PR 建議包含：

```markdown
## 變更摘要
- 說明這次改了什麼。

## 修改原因
- 說明為什麼需要修改。

## 修改檔案
- `path/to/file`

## 測試方式
- `npm run lint`
- `npm run build`

## 尚未解決問題
- 若沒有，填「無」。
- 若不確定，明確標示「需確認」。

## 是否影響 production
- 是／否。
- 若是，說明影響範圍。

## 可能風險
- 說明可能造成的問題。

## 回滾方式
- revert 此 PR，或還原指定檔案。
```

---

## 7. 資料與內容維護

### 7.1 FAQ 內容

FAQ 資料位於：

```text
src/data/faqData.ts
```

修改 FAQ 時請注意：

- 分類 ID 不要任意更名，避免影響錨點與展開狀態 key。
- 新增問題時，請同步確認分類題數是否正確。
- 若內容來自法規或正式文件，請保留來源與更新日期；目前資料來源完整性需確認。

### 7.2 工程關注議題資料

工程關注議題資料位於：

```text
src/data/issuesData.ts
```

修改時請注意：

- `facilities` 與 `type` 會影響篩選選項。
- `issues` 陣列會被頁面彙整與去重。
- 若欄位格式改變，需同步更新 `src/pages/FocusedIssues.tsx`。

### 7.3 數位地圖

地圖外嵌設定位於：

```text
src/pages/DigitalMap.tsx
```

目前使用 Google My Maps embed URL。若要換圖層：

1. 登入 Google 帳號。
2. 進入 Google My Maps。
3. 開啟目標地圖。
4. 確認分享權限允許被目標使用者查看。
5. 取得 embed URL。
6. 更新 `MAP1_BASE` 或 `MAP2_BASE`。
7. 執行 `npm run lint` 與 `npm run build`。

> 需確認：正式環境是否允許載入 Google My Maps iframe，以及目標使用者是否有權限查看地圖。

---

## 8. 建置與部署

### 8.1 建立 production build

```bash
npm run build
```

成功後會產生：

```text
dist/
```

### 8.2 本機預覽 production build

```bash
npm run preview
```

### 8.3 部署平台

目前 repo 沒有特定部署平台設定檔，例如：

- 沒有 `wrangler.toml`，因此尚未設定 Cloudflare Pages／Workers。
- 沒有 Supabase migration 或 client 設定。
- 沒有 GitHub Actions workflow。

可部署至支援 Vite SPA 的平台，例如 Vercel、Netlify、Cloudflare Pages 或靜態主機。但正式部署前需確認：

- SPA fallback route 設定是否正確。
- 地圖 iframe 在正式網域是否可載入。
- 是否需要設定環境變數。
- 是否需要自訂 domain 與 HTTPS。
- 是否需要登入權限或內部網路限制。

---

## 9. 已知限制

- 植栽建議工具目前是 UI 佔位與流程展示，尚未串接真實資料庫。
- FAQ 與工程關注議題為前端靜態資料，更新需修改程式碼並重新部署。
- `@google/genai` 目前存在於 dependencies，但尚未在 source code 中實作 API 呼叫。
- `.env.example` 目前偏向 AI Studio 範本用途；實際前端功能不依賴其中變數。
- 沒有自動化單元測試；目前主要檢查方式是 TypeScript 檢查與 Vite build。

---

## 10. 快速檢查清單

開發者交付前請確認：

```bash
npm run lint
npm run build
```

並人工確認：

- `/` 首頁工具卡片可點擊。
- `/issues` 篩選可正常查詢與重設。
- `/map` 經緯度輸入錯誤時會顯示提示，輸入正確時地圖會更新。
- `/faq` 問答可展開／收合，側邊導覽可跳轉。
- `/plants` 頁面可正常顯示。

