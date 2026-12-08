# 小日子收納 · 開發進度

更新：2026-11-24（Asia/Taipei）

狀態：Godot 4.6.3 真 3D 新版已部署至公開網站，主線六關與五個小品共 11 個日常、85 件小物。GitHub Actions 建置與發布成功，線上版本端點已人工確認符合核准 SHA；Harbor最新正式收據已為succeeded／platform_readback verified，與核准來源一致。手機／桌機安裝包與雲端同步延後。

公開試玩：https://playmint-little-days.pages.dev/
Cloudflare Pages：`playmint-little-days`，production branch：`main`。

## 2026-11-24：script-src 移除 blob:（PR #13）

Godot 的 AudioWorklet 由同源 `index.audio*.worklet.js` 載入，單執行緒匯出不建立 Worker；`blob:` 只用於游標、圖示與下載。`script-src`、`worker-src` 移除 `blob:`，img／media 保留。新 CSP 下 Godot 建置與檢查、兩支瀏覽器 smoke 全數通過，CSP 違規 0；實測兩個同源 worklet 可 `addModule`、blob worklet 被擋，音效播放正常。Harbor `csp-script` 規則本機檢查為 pass。合併後需 Harbor 核准部署，並以資安檢查員重跑確認。

## 2026-11-24：遊戲頁 CSP 已在正式站移除 'unsafe-eval'

GDScript 不再呼叫 `JavaScriptBridge.eval`：存檔讀寫、匯入選檔與分頁切換改由同源靜態檔 `game/web/little-days-bridge.js` 提供，以 `get_interface`／`create_callback` 呼叫；匯出改用 `JavaScriptBridge.download_buffer`。`script-src` 保留 `'wasm-unsafe-eval'` 與內嵌雜湊（`blob:` 已於 PR #13 移除）。本機伺服器改為對遊戲首頁送出與 `_headers` 相同的 CSP；瀏覽器測試的等待改由測試端輪詢（`wait_for_function` 會在頁內 eval）。Godot 4.6.3 建置、`npm test` 28 項、Godot 檢查與兩支瀏覽器 smoke 在新 CSP 下通過，CSP 違規 0；另以舊版 main 建置實際寫入存檔，新版在同一 origin 讀回一致。存檔格式、遊戲規則、封存版與其他標頭未改。

[PR #11](https://github.com/frobel0520/little-days/pull/11) 已合併，[正式部署](https://github.com/frobel0520/little-days/actions/runs/45105267045) 與 [公開站 smoke](https://github.com/frobel0520/little-days/actions/runs/45103258427) 成功。正式版 `version.json` 回讀為 `c606ffa`。Chromium 再驗證同源 bridge 載入、物品放置後重整仍保留、備份下載可解析，CSP 違規 0。另以 Chromium 與 WebKit 行動模式驗證觸控放置、重載、匯出／匯入與分頁切換，詳細步驟與合成舊存檔結果見[雙引擎驗證報告](docs/evidence/csp-production-20261123.md)。iPhone Safari／Android Chrome 的真機載入、既有存檔、匯出／匯入及切換 App 回前景仍待確認。

## 2026-10-29：正式平台讀回與公開站回歸完成

Harbor唯讀查核40800422337已確認request succeeded、platform_readback verified/ok，來源SHA與正式發布run40703113524一致；profile啟用且讀回URL符合設定。沒有重部署遊戲。

[正式站瀏覽器40802343472](https://github.com/frobel0520/little-days/actions/runs/40802343472)通過六主線／五小品、滑鼠／觸控放置／旋轉／取消、存檔重載／舊檔匯入、筆記／貓咪記憶及手機直橫向，未發現JS／Godot錯誤。僅隔離瀏覽器storage；不能代替真人試玩、Safari／Android／iOS真機、音訊品質、發熱或低階裝置效能。

以下10/28章節是當時歷史，平台讀回與正式smoke待辦已由本節覆蓋。

## 2026-10-28：Godot 新版正式上線，Harbor 讀回待確認

- 已啟用 little-days／pages／production 部署接入並完成 Owner 核准；補齊執行器 actor 變數與 production 環境 Secrets，修正缺少 API Token 及 Account ID 不正確造成的發布失敗。憑證與帳號識別值未寫入 repository。
- [正式發布 run](https://github.com/frobel0520/little-days/actions/runs/40703113524) 的建置及部署均成功；發布來源為 `8dc192864e7cdf1716af75595a84923c57068dac`。
- 管理端開啟公開 `/version.json`，確認其 `commit` 等於上述完整 SHA。這是版本端點的人工確認，尚未進行正式網站的完整遊玩回歸或真機效能驗收。
- Harbor 已收到 `deploying` 與 `deployed` 成功回報，最後確認時仍顯示「平台讀回中」，尚無平台讀回成功或逾時紀錄，不將 CI 成功當作 Harbor 驗證完成。
- 查閱 Harbor 原始碼：部署完成回報會觸發一次即時讀回；補救排程為每小時 07／27／47 分，驗證窗口為 30 分鐘。首輪讀回未完成的原因尚未確認；若後續仍未結案，需查 Harbor 排程、讀回 URL／回應及內部觸發狀態，無須僅因狀態停留而重部署遊戲。

## 2026-10-28：正式部署申請受阻（歷史，後續已完成接入與發布）

Owner 明確委派後，已將測試版 `65dc104` 以非強制 fast-forward 更新到 main，並加入 main 功能推送自動提案（`2eef8ae`）及安全錯誤代碼回報（`6a5b948`）。[實際提案 run](https://github.com/frobel0520/little-days/actions/runs/40685666808) 回 **HTTP 403 (INTAKE_NOT_ALLOWED)**：Harbor 的 little-days／pages／production 接入設定不存在、停用或 repo 對應不符，未能取得 Owner 管理登入進一步區分。這次沒有正式發布，也未讀取／複製其他專案的 secret。程式與測試已完成，接入與核准須由已登入的管理端續辦，見 [接手文件](docs/harbor-activation-handoff.md)。

## 2026-10-28：部署接入、備份與場景互動

已加入 Harbor release／propose workflows 與官方 Godot 工具 SHA-512 核對、版本讀回與 Functions 打包；正式 profile、供應商設定、Owner 核准及發布仍受外部權限／白名單阻擋，未部署。引擎下載由 37.7 MB 降為 9.5 MB（74.9%），有原始分片相容路徑；新增省電畫質與背景處理。加入貓咪轉頭、材質反光、九種原創合成聲與環境聲，以及不影響通關的可選物品互動。設定可匯出／匯入進度，確認前不覆寫，並保留匯入前備份供還原。

24 項 JavaScript 測試、Godot 模型／備份／音訊資源檢查通過；六關與舊存檔的完整瀏覽器回歸、真實下載／選檔／備份還原、多尺寸與兩種引擎載入路徑已驗證。實體 Android／iOS、Safari、發熱／耗電仍未測，不能用雲端數據代替。完整交付與外部待辦見 [本輪紀錄](docs/current-delivery.md)。

## 2026-10-28：玩家角度探索測試

以愛貓、休閒收納玩家的偏好，透過實際瀏覽器滑鼠／觸控操作及畫面檢視完成六關主線；三隻貓見面、十五個小習慣、合照變化與重載保留確認正常。五個小品各載入並放置一件，未全部通關。直向手機模擬能拖放與使用捲動面板，但橫向清單僅約 28 像素、面板遮住場景；另重現對話框焦點／hover 按鈕白字對比不足。手機小物辨識、貓咪露面遮擋、物品穿插與合照展示列入打磨。完整範圍、證據與驗收建議見 [玩家測試報告](docs/playtest-2026-10-28.md)。初次探索僅測試與整理待辦，後續修正見下節；雲端軟體 WebGL 不代表真機效能，未評估實際音訊品質。

### 同日後續：五項體驗修正

已修正手機橫向版面、按鈕各狀態文字對比、手機取物流程、貓咪／合照回報與物品遮擋／穿插。橫向使用左右配置，直向固定家具按鈕；選物有模型預覽與透視外框，小故事與便條可直接開啟。奶油在箱旁露面，貓咪位置變化有緩動；收尾與相框故事直接放大展示三貓合照。下層架使用時淡化上層結構；物品在附近連續座標與鄰物邊界尋找空位，仍保留擁擠時的自由放置。同步補齊新介面字體子集。

驗證：23 項 JavaScript 測試及 Godot 的 85 模型／11 環境／12 貓姿態檢查通過，另加入空位避開穿插且不挪動其他物件的檢查。桌機、手機直向／橫向及方向切換的選物、預覽、固定家具按鈕與焦點文字檢查通過。完整瀏覽器回歸亦通過六關收尾／合照／重載、五個小品、舊存檔匯入、手機觸控取消與橫向切換。另以合成已擺放存檔配合實際按鈕驗證手機合照展示與再次欣賞，不當成另一輪完整通關。未部署，仍待 Android／iOS 真機驗收。

## 本輪：雨後的街角

新增三個可玩的主線關卡，各有八件物品、獨立的家具佈局與完整委託／物品故事／收尾：

- 04「雨停以前的窗邊」：轉角咖啡店，等雨停、聽老歌，準備街坊的新合照。
- 05「風把午後吹乾了」：公寓屋頂，收布旗、聽風鈴，墨墨慢慢願意靠近。
- 06「相冊裡的今天」：街角小庭院，三隻貓一起出現；收尾後，空相框變成新的合照，筆記同步收束前文的約定。

加入茶壺、收音機、籃子與風鈴模型，以及六個可選的貓咪小習慣。現有存檔不需重置，舊版三關網頁仍作為歷史版本保留。故事設計見 [story-arc.md](docs/story-arc.md)，待辦見 [roadmap.md](docs/roadmap.md)。公開部署依使用者指示維持暫停。

本輪驗證：23 項 JavaScript 測試、85 件模型／11 個環境／12 個貓咪姿態與合照前後模型的 Godot 檢查通過。瀏覽器連續完成六關、合照收尾與重載、筆記結尾、五個舊小品、舊存檔匯入，以及 3 倍像素密度手機的觸控拖放／取消皆通過；另修正快速按 Esc 再放手可能先提交拖曳的事件順序。

## 2026-10-27：完整 Godot 3D 版

- 將一桌三物研究擴成主線房間、花店與書店，並將五個抽屜小品一併轉成 3D，共 61 件可收納物品。每種小物都有實體幾何，保留原有名稱、物品故事、委託與收尾內容。
- 建立三隻貓的躲藏、探頭、坐下與休息造型，以及呼吸、眨眼、打招呼和靠近毯子／毛巾／坐墊的回應；筆記與小習慣保留。
- 保留自由連續擺放、不同支撐高度、旋轉、重疊、清單選取、家具按鈕、撤銷、重整確認、縮放與移動畫面。主線收尾仍由玩家手動決定，貓咪不作為通關條件。
- Web 與原生版使用新的獨立存檔。Web 首次啟動會匯入舊三關、單房間與抽屜小品進度，保留原存檔；測試存檔與正式存檔隔離。
- 主要工程為 `game/project.godot`。`npm run build` 產生 `game-build/`，開發首頁改成 Godot 版；舊網頁保留在 `/archive/`。引擎以小型靜態分檔載入，維持原 Cloudflare Pages 部署工作流程的單檔大小限制。
- 原有一桌三物研究保留在 `prototypes/tabletop-3d/`，作為手感比較參考。

目前仍為程序生成的簡潔模型與合成音效；未加入真實堆疊、剛體翻倒、自由尋路、雲端同步或 Android／iOS 安裝包，也尚未更新公開網站。

驗證：原有 20 項規則測試通過；Godot 檢查涵蓋全部 61 件實體模型、8 個日常、12 個貓咪姿態及旋轉／支撐高度／完成／存檔格式。瀏覽器已實際完成三個故事收尾、貓咪筆記與重載，五個小品載入與擺放、兩種舊存檔匯入，以及 3 倍像素密度手機畫面的觸控拖放與取消；直接點 3D 貓咪打招呼及寫入筆記亦已驗證。尚未進行 Android／iOS 實機驗證。

## 初版與遷移基礎（歷史紀錄）

- [x] PixiJS 偽 3D 等角房間、無方格自由收納、各物品自然尺寸與旋轉。
- [x] 改善選取：透明像素穿透、邊緣容錯、重疊輪流選取、清單取回物品。
- [x] 寬鬆通關：小物離開箱子即可手動收尾，容許重疊與自由改擺。
- [x] 三關貓咪故事：搬家房間／奶油、花店／芝麻、書店／墨墨。
- [x] 花店與書店使用獨立家具尺寸、表面高度與佈局。
- [x] 貓咪打招呼、眨眼、呼吸與位置過渡；毛巾／毯子／坐墊引出回應。
- [x] 貓咪筆記保存認識紀錄與可選小習慣，不增加通關條件。
- [x] 各關位置與完成狀態存在 localStorage；測試存檔與玩家進度隔離。
- [x] 20 項測試通過，完成三關本機互動試玩。
- [x] 部署 Cloudflare Pages，公開版載入與相機收納操作驗證通過。

- [x] 比照 Tensift：公開 GitHub repository、Harbor 納管與 Playmint 產品關係。
- [x] 加入 Harbor 產生的維護 middleware 及 `/api/health` 健康檢查。

## 下一步

- [x] Harbor平台讀回已結案：正式request succeeded、receipt verified/ok，來源SHA一致。
- [x] 正式網站遊玩冒煙通過40802343472，六主線／五小品、載入／收納／保存／重載與手機直橫向。
- [x] 補上第三關相冊約定的後續三關與第一季收束。

## 選做（手機驗證，Owner 2026-11-26 決定；資安相關除外）

- 選做：進行 Android／iOS 真機測試與低階裝置效能量測。
- 選做：收集六關真人試玩回饋（操作、節奏、故事與放鬆感）。2026-11-27 Owner 決定改為選做，不列待辦；任務板對應任務已取消。

## 已取消

- 依試玩回饋細修美術、貓咪反應與音效，以及決定下一季長度：2026-11-25 Owner 決定不做，任務已取消。

## 延後評估

PWA、手機／桌機封裝、雲端存檔、自由尋路、真正堆疊高度與完整素材庫，待核心玩法確定後再排期。目前各網址與各裝置存檔不互通。

## Harbor

已以獨立專案 `little-days` 納管，群組「遊戲」、生命週期「開發中」，登錄公開網址供排程探測。根目錄 `progress.md` 已更新並建立本機 Git 紀錄；已比照 Tensift 推送至公開 GitHub repository `frobel0520/little-days` 的 `main`。Harbor 以 repository 同步 commit／Issues／progress，2026-10-01 13:33（台北）首次文件同步成功，來源為 `progress.md`、3 項待辦；GitHub 同步成功，網站狀態正常。與 Playmint 的關係為同一產品系列；Playmint 入口目前尚未加入此遊戲卡片。

管理者預覽接線（2026-10-01）：已統一輪替 Harbor `PREVIEW_TOKEN_SECRET`、Tensift 與小日子收納 `HARBOR_PREVIEW_SECRET`，並重新部署三站。Harbor 簽發的新 token 與新 secret 相符，兩個受管網站均接受新簽名、拒絕錯誤簽名，健康端點正常。新值安全保存於本機 macOS Keychain 的 `harbor/preview-token-secret`（account 為本機登入使用者），未寫入 repository 或 log。舊預覽連結失效。
