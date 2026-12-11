# CLAUDE.md

NXPDF-Lite：PDF編輯器（sam0610/pdf-form-tool）嘅簡化版，獨立 PWA。冇 build 步驟，冇 npm。

## 合作規矩
- 用繁體中文（廣東話口語）回覆，答案要短、直接。
- **只有 Sam 講「push」先可以 push。** 改完喺本機 commit，報告完等指示。
- 介面改動先出 mock 俾 Sam 揀。盡量用圖示代替文字。
- 唔好用公司（力新清潔）logo；repo 係公開嘅，唔好放公司檔案。
- 要退版就出一個新 commit 還原，唔好改寫歷史。

## 發版
- 版本號要改三處：`app.js` 嘅 `VER`、`index.html` 嘅 `title="軟件版本">vX.Y.Z`、`sw.js` 嘅 `CACHE = 'nxpdf-lite-vX.Y.Z'`。
- commit 訊息：`vX.Y.Z: 改咗乜`（中文）。
- 用 Playwright 測試，講清楚邊啲冇測（真 iPhone、真 Windows、Safari）。

## 檔案
- `index.html`（介面＋CSS）、`app.js`（全部邏輯，狀態 `window.__lite`）、`pdfw.js`（細 PDF writer）
- `sw.js` 離線快取、`manifest.webmanifest`
- `lib/`：pdf.js 3.11.174、qpdf 12.2.0 wasm、jszip、xlsx（同 pdf-form-tool 嘅 lib 同一版本）
- 同主 app 同一個 origin（sam0610.github.io），localStorage key 用 `nxl-` 開頭，IndexedDB 叫 `nxpdf-lite`，唔好撞名。
