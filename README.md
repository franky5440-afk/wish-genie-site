# wish-genie-site

Static pages for the iPhone app **Wish Genie: Health Export** (許願精靈 Wish Genie：健康匯出), served with GitHub Pages:
home page, user guide, support and privacy policy, in English and Traditional Chinese. Plain HTML and CSS, plus one small self-hosted script (`site.js`) for animations and the contents list; every page reads the same without it. No third-party requests, no analytics, no cookies.

## Genie 家族檢查清單（維護用；2026-12-01 起）

這個網站同時放 Wish Genie 與連動 App（`/<slug>/`、`/zh/<slug>/`）。下面兩種時機**每次都要逐項過**，改完一律連 `llms.txt` 一起改（讓使用者問 AI 時查得到）。

**A. 新的連動 App 上架時**
1. 首頁（`index.html`、`zh/index.html`）最上面的公告條 `.news-pill`：換成新 App（連到 `/<slug>/`）。上一支 App 的公告條拿掉，改由家族區塊介紹。
2. 首頁的家族區塊 `.family`：加一張新 App 的卡片。
3. 連動說明頁 `family/`、`zh/family/`：加上新 App 怎麼跟 Wish Genie 連動（資料怎麼流、哪些種類帶得過去、哪些不行）。
4. 新 App 自己的頁面：「即將推出」換成 App Store 下載按鈕。
5. `llms.txt`：加新 App 的段落，更新「How the apps work together」段。`sitemap.xml`：加新 App 的所有頁面。

**B. 任何一支家族 App（含 Wish Genie）發新版時**
1. 該 App 自己的使用說明、FAQ、更新紀錄（Wish Genie 的規則見它的 `CLAUDE.md`「官網跟著版本走」）。
2. **連動說明頁 `family/`、`zh/family/` 還對不對**：例如 Wish Genie 開始讀新的營養種類、連動 App 多寫了新種類、權限或收費變了。
3. 首頁家族卡片與公告條的文字還對不對。
4. `llms.txt` 的對應段落（含「How the apps work together」）。

功能還沒上架的改動放分支，上架後才推；推完約 10 分鐘（Pages 快取）再 curl 線上頁驗。
改了 `style.css` 就把所有頁面 `style.css?v=` 後面的日期換成當天（例：`?v=20261201`）：不換的話，瀏覽器可能拿新網頁配舊樣式，畫面會壞（2026-12-01 語言按鈕的地球圖示撐滿整頁就是這樣）。

分享縮圖（2026-12-07 起）：Wish Genie 的中英 12 頁都有 og／twitter meta，圖在 `assets/og/wish-genie-en-v2.jpg`、`wish-genie-zh-v2.jpg`（1200×630；沒有這組 meta 時 iMessage 會隨便抓 hero 背景圖）。新增 Wish Genie 頁面要照抄同一組 meta（`og:url` 換成該頁網址）；首頁截圖或標語改了就重出這兩張圖。
**排版規則（2026-12-07 v2）**：iMessage 顯示整張寬圖，LINE 只取正中間的正方形（x 285–915）縮成很小的圖 ⇒ 圖示、名稱、標語一律放在正中間 600px 寬內，兩側只放裝飾（手機截圖）。重出圖要換檔名（v3…）並改 12 頁的 `og:image`：LINE、iMessage 會照網址快取舊圖。

canonical 與 hreflang（2026-12-17 起）：所有要被收錄的頁面（Wish Genie、營養精靈都算）`</head>` 前都有 4 行：`<link rel="canonical">` 指向自己的完整網址（`https://wishgenieapp.com/…/`，結尾帶 `/`），加 `<link rel="alternate">` 的 `en`、`zh-Hant`、`x-default`（`x-default`＝英文版）三行，中英兩頁內容相同。新增頁面照抄並換網址，也要加進 `sitemap.xml`；OpenRouter 回呼頁、Google 驗證檔不加。理由：沒有 canonical 時，別的網站帶 `?utm_…` 參數連進來，Google 會把它當成重複網頁（2026-12-17 AppAgg 的連結就被 Search Console 報了一次）。

`llms.txt` 的結構（2026-12-07，照 llmstxt.org）：開頭 `>` 摘要只寫 2～3 句（是什麼、送到哪、不經手資料），版本歷史不要塞進去；客服信箱、隱私重點放摘要下面的條目。各版的「New in x.y」**留在 llms.txt、不搬去更新紀錄頁**：很多 AI 只抓 llms.txt 這一個網址，更新紀錄頁又只放 App Store「新功能」原文，搬走就查不到 CSV 欄位、錯誤訊息這些細節。中文頁連結放最後的 `## Optional`（規格裡「篇幅不夠時可略過」的段落；中文頁是英文頁的翻譯）。不另做 `llms-full.txt`（llms.txt 本身就是完整版，兩份要每版同步容易過期）。`robots.txt` 全部允許＋指向 `sitemap.xml`；OpenRouter 回呼頁靠自己的 `noindex` 不被收錄。
