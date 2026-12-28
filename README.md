# GameSync 書籤抓分（maimai / CHUNITHM / 妮姬 / Phigros）

公開友善的複製貼上版：不用 Python、不用 Google OAuth、不用 Apps Script、不用伺服器。
書籤 JS 在玩家已登入的遊戲網站頁面裡同源抓分，面板主按鈕「複製全部」
複製單包精簡 TSV，貼到自己 Google 試算表「資料」分頁的 A1；
另有「傳到網站看」一鍵把單包數據 postMessage 傳到公開小工具顯示，
不經試算表（見下協定）。
maimai / CHUNITHM 面板下方另有「分開複製（詳細版）」逐頁按鈕（見下），
妮姬只有單包。唯讀，不改遊戲設定。

2026-12-27 定案單包精簡格式：總表保持精簡、只存會變的資料，
定位/評價/爆裂代碼/武器/類型/企業、分類/版本/定數/等級等網站內部寫死
或可推算的東西不存，由網站目錄補齊。分開版（詳細版）同日追加：
分表的數值給詳細一點，方便玩家直接讀試算表；單包格式一字不改。

## 使用

開入口頁 `index.html`（`install.html` 同內容），四張大卡分別導到
四個遊戲各自獨立頁面（`maimai.html`／`chunithm.html`／`nikke.html`／
`phigros.html`，不是同一頁選單切換）；前三頁把該遊戲熱更新書籤拖到書籤列，
Phigros 沒有書籤抓分、靠試算表，`phigros.html` 說明貼表方式並連
Phigros 進度小工具（貼自己的試算表）。
登入對應網站後按書籤。不要在 Facebook／LINE 內建瀏覽器使用，
請用 Chrome／Safari 開啟遊戲網站登入後再按書籤（載入失敗面板也會提醒）。抓完按「傳到網站看」直接傳到公開
小工具看，或按「複製全部」，先清空試算表「資料」分頁舊內容，
再點 A1 貼上。貼上只貼值，格式/公式不會跟著過去。
maimai / CHUNITHM 也可改用面板下方「分開複製（詳細版）」逐頁複製，
逐頁清空同名分頁後貼 A1（兩種貼法擇一，網站雙輸入都讀）。

## 傳到網站看（一鍵傳輸，v2026.12.27-9，v-24 裝置分流，v-25 唯一具名分頁）

面板抓取成功後（錯誤頁面／未登入／抓取中不顯示，同 v-5 規則）
「傳到網站看」與「複製全部」並列；次要「備援傳輸（網址/複製）」
按鈕預設隱藏（v2026.12.28-3 起，抓取成功也不出現），主傳輸失敗
（逾時未收到 ack／popup 被擋／popup 被關閉／ack ok:false）才顯示
並啟用；傳輸進行中與成功不顯示，重試主傳輸先收回。
v2026.12.27-24 起依裝置分流，v-25 起分頁一律唯一具名
（`gsb<game><timestamp>`，每次點擊產生全新名字）：固定具名
target 會重用已開的小工具分頁（opener 不更新、僅 hash 變化
不重載、ready 不再送），`_blank` 在現代 Chrome 隱含 noopener
（opener 為 null、網站 ready 送不回，v-24 桌面實測），唯一名
兩者都避開、不重用且 opener 保留：
- 桌面：點擊 handler `preventDefault` 後在手勢內同步
  `window.open(小工具URL, 唯一名)` 開全新分頁，監聽先註冊、
  ready 來源鎖定該 popup，popup 被擋/被關立即提示。
- 手機：真實 `<a>` 真連結、不加 rel，每次點擊前把 `target`
  更新為唯一名，點連結開分頁等 ready；網址/複製備援保留。
`href` 為對應公開小工具加 `#gsb-transfer`：

- maimai：`https://hot-ice-cream.github.io/MaimaiListPublic/#gsb-transfer`
- CHUNITHM：`https://hot-ice-cream.github.io/ChunithmListPublic/#gsb-transfer`
- 妮姬：`https://hot-ice-cream.github.io/NikkeListPublic/#gsb-transfer`

協定（postMessage，書籤端）：

1. 點擊 handler 先註冊 `message` 監聽；桌面接著同步
   `window.open` 唯一具名新分頁，手機由唯一具名 target
   真連結開分頁。
2. 只接受 `event.origin` 為 `https://hot-ice-cream.github.io`、
   `data.type==='gsb-ready'`、`data.game` 相符的訊息；收到後
   鎖定該 `event.source`、只回一次
   `event.source.postMessage({type:'gsb-data', game, version:1,
   format:'single', tsv:單包TSV全文, sentAt:ISO時間},
   'https://hot-ice-cream.github.io')`。
   `tsv` 與「複製全部」內容逐字相同（同一變數）。
3. 等網站回 `{type:'gsb-ack', game, ok}`（同樣驗證 origin/game，
   且來源須為鎖定的 ready 來源）：`ok` 顯示「已傳到網站」；
   `ok:false` 顯示網站錯誤（`error`/`message`）；60 秒逾時顯示
   傳輸未完成、提示改用備援傳輸或複製貼表。上述失敗（含 popup
   被擋/被關閉）同時觸發面板顯示原本隱藏的備援按鈕。監聽器與計時器
   用完移除；重複點擊會先清掉前一次監聽。maimai 桌面 v-26
   整片重寫：開窗後不等 ready，主動對 popup 每 700ms 重送
   gsb-data 直到 ack（網站須去重、每份回 ack），面板顯示
   已送次數；手機真連結維持 ready 後送一次。
4. 備援傳輸（v-20 網址帶資料＋v-19 複製，面板次要按鈕，
   v2026.12.28-3 起預設隱藏、主傳輸失敗才出現）：
   單包 TSV 以 `CompressionStream('deflate-raw')` 壓縮、base64url
   編碼（無 padding），同分頁跳轉小工具 URL + `#gsb-data=v1.` +
   編碼；網站以 `DecompressionStream('deflate-raw')` 解壓還原
   TSV、解析快取後 `history.replaceState` 清回乾淨網址（分享
   網址不帶成績）。壓縮不支援或 URL 超過 100000 字元，退回複製
   流程：先複製單包到剪貼簿，再開小工具 `#gsb-paste` 按
   「貼上匯入」長按貼上；複製失敗不開站、提示手動複製。
   「複製全部」保留備援。真實規模估算（2026-12-27 測試表 TSV
   以 JS CompressionStream 壓縮）：maimai 編碼 62687 字元
   （URL 62749）、CHUNITHM 編碼 15715（URL 15779）、
   妮姬編碼 5839（URL 5900）；v-21 上限 100000。
5. 安全：數據只在玩家瀏覽器的兩個視窗之間傳，不上傳伺服器；
   書籤只認公開小工具 origin 與第一個 ready 來源，網站端亦應
   只接受對應遊戲網站來源。網站接收端由三個公開小工具各自
   實作，本倉庫只含書籤送出端。

## 熱更新版書籤（v2026.12.27-7 起，完整版 v2026.12.27-14 移除）

- 每遊戲一顆**熱更新版**（約 1.2 KB 載入器）：按下後從 GitHub Pages
  載最新版 `src/<遊戲>.js` 執行（帶 cache-bust 參數避免吃舊快取），
  之後推新版不用重拖書籤。loader 先比對 hostname（maimai
  maimaidx-eng.com、CHUNITHM chunithm-net-eng.com、妮姬
  www.blablalink.com；妮姬 /shiftyspad 路徑檢查維持 src 內），
  網域不對直接顯示「這支書籤要在 XX 網站使用」導向面板、不載 src
  （FB 等網站 CSP 擋外部 script 時，src 內的錯頁面板根本出不來）；
  手機短碼同樣先擋網域，錯網域 confirm 後導向正確網站。載入
  失敗面板除「開啟安裝頁」外另有「前往官網」連結（各遊戲官網）。已裝舊
  書籤要重新拖一次（手機重新複製）才有新 loader，面板功能熱更新
  不含 loader 本體。網域正確才載入，載入兩路：先 script 標籤
  載入，onerror 或
  5 秒逾時（逾時先移除 script 標籤防重複執行）改 fetch 抓 JS 文字後
  eval（Pages 有 CORS `*`）；兩路都失敗（多半遊戲網站 CSP 擋外部
  載入，或連不到 Pages）面板顯示失敗訊息與安裝頁連結，請確認網路
  連線、允許彈出視窗，或稍後再試，不默默失敗。
- 完整版（程式全包在書籤裡）已於 v2026.12.27-14 依使用者定案移除，
  安裝站只留熱更新版。
- 信任：熱更新版等於在登入的遊戲頁面執行這個 GitHub 倉庫的最新版
  JS；面板標題顯示實際跑的版本號（src 內 `GSB_VERSION`，build 檢查
  與安裝頁版本一致），可核對是否吃到新版。

## 單包格式

區段格式（maimai / CHUNITHM）：區段標記列（標記只在 A 欄，如 `[全曲成績]`）
→ 表頭列 → 資料列，區段之間空一列。網站讀「資料」分頁後依標記拆段。
妮姬無區段，表頭列 + 一名角色一列。

## 分開複製（詳細版，maimai / CHUNITHM）

面板抓取成功後下方逐頁按鈕，點了複製該頁 TSV（含表頭，基本資料頁
照正式表版面），貼到同名分頁 A1（先清空舊內容）。各難度只含有成績
譜面。錯誤頁面／未登入／抓取中不顯示複製區（同 v-5 規則）。

- **maimai** 按鈕：基本資料、BASIC、ADVANCED、EXPERT、MASTER、
  Re:MASTER、UTAGE、稱號。
  - 基本資料：同單包基本資料段（`項目,內容`，無區段標記，含卡名/Rating）。
  - 各難度：`歌曲,分類,版本,譜面,難度,等級,達成率,Rank,FC/AP,Sync,DX ✦,DX %,定數,DX 分數`
    （照正式表分難度頁；分類/版本/定數 NET 抓不到留空不捏造，
    等級/Rank/DX✦/DX% 由解析寬欄位輸出，達成率純數字四位小數不帶 %）。
  - 稱號：`稱號,稀有度`（同單包；抓取失敗時按鈕停用並註明）。
- **CHUNITHM** 按鈕：基本資料、BASIC、ADVANCED、EXPERT、MASTER、
  ULTIMA、WORLD'S END、LinkedGate、稱號。
  - 基本資料照正式表：玩家欄位列（玩家名/Lv/隊伍/Rating/稱號/
    OVER POWER/總遊玩/同步時間，無表頭）＋空列＋`BEST 30` 段
    （標題列、`曲名,分數` 表頭、30 列）＋空列＋`NEW 20` 段。
  - 各難度：`曲名,分類,版本,等級,定數,分數,評級,FC,AJ,單曲Rating`
    （內嵌定數表寬列原樣輸出）；WORLD'S END：
    `曲名,分類,版本,星數,分數,評級,FC,AJ`。
  - LinkedGate：`GATE,解禁狀態`（同單包，正式表解禁曲等欄不捏造）。
  - 稱號：`稱號,稀有度,取得狀態`（取得狀態恆已取得，同正式表）。

- **maimai**（maimaidx-eng.com/maimai-mobile/，間隔 ≥700ms，12 個請求）：
  - `[基本資料]` `項目,內容`：卡名/Rating/同步時間/譜面總數/有成績譜面/六難度 played/total
    （v2026.12.27-10 起卡名與 Rating 從 home 玩家區塊解析，卡名
    `.name_block`、Rating `.rating_block`，多 selector 備援且不誤抓
    曲名區塊；兩列恆輸出在表頭後、同步時間前，抓不到留空不擋成績，
    Rating 保留 NET 顯示格式如 `16,234`。單包/詳細版基本資料/
    一鍵傳 TSV 三處一致，面板完成訊息也帶卡名與 Rating）
  - `[全曲成績]` `歌曲,譜面,難度,達成率,FC/AP,Sync,DX分數`
    （只含有成績譜面，達成率純數字四位小數不帶 %，貼表不會被百分比
    格式只顯示兩位；分類/版本/等級/Rank/DX✦/DX%/定數不存）
    同名衝突例外（v2026.12.28-4、-8 改先看等級）：同曲名+同譜面+
    同難度多列先看等級，等級不同就標「曲名〈等級〉」區分、不抓
    版本（如 UTAGE Wonderland Wars 五列 10?~14?，零追加請求）；
    等級相同/缺失才補抓 musicVersion 版本頁，標「曲名〈版本・等級〉」
    （如 `Link〈maimai PLUS・12〉`、`Link〈ORANGE・12〉`，版本名與
    試算表難度分頁 C 欄、等級與 F 欄一致）；其餘列照舊。詳細版
    同名列填版本/等級欄、曲名不加標記。公開小工具解析規則：
    歌曲欄尾端〈…〉以「・」拆段，每段須為已知版本名
    （maimai…CiRCLE PLUS 共 27 版）或等級（數字可帶 +/?），
    拆出版本/等級、還原曲名再對目錄，有版本以版本、有等級以
    等級區分同名列（兩者都有都比）；尾端〈非版本非等級〉視為
    曲名一部分不拆。舊〈版本〉標記與無標記舊單包照舊解析。
    x0o0x_ 曲名為全形空白，書籤輸出 x0o0x_；解析端遇空白
    曲名亦對應 x0o0x_（舊單包相容）。
  - `[稱號]` `稱號,稀有度`（稱號抓取失敗時整段省略，面板警告）
  - 基本資料譜面總數／各難度 total 含未打譜面（解析保留未打、
    全曲成績段仍只輸出有成績）。2026-12-27 真實登入實測與正式表
    逐筆比對：1989 筆成績與 553 筆稱號全一致，僅舊版 total 錯誤
    （played=total）已於 v2026.12.27-4 修正；5 筆曲名引號／雙空格
    寫法差保留 NET 原名，由網站讀取正規化。
- **CHUNITHM**（chunithm-net-eng.com，間隔 ≥1000ms，token 輪替照 Python 版；
  稱號頁只 GET 讀列表，絕不送出 setMain 設定表單）：
  - `[基本資料]` `項目,內容`（玩家欄位）
  - `[BEST 30]` / `[NEW 20]` `曲名,分數`
  - `[全曲成績]` `曲名,難度,分數,FC,AJ`（五難度 + WORLD'S END 合併，
    難度值為 BASIC/ADVANCED/EXPERT/MASTER/ULTIMA/WORLD'S END；
    只留有成績譜面，分數整數；分類/版本/等級/定數/評級/單曲Rating/星數不存。
    內嵌定數表仍供內部解析用，不輸出）
  - `[LinkedGate]` `GATE,解禁狀態`（13 列，判讀不到標「待確認」不猜；
    貼上會覆蓋人工維護的解禁狀態）
  - `[稱號]` `稱號,稀有度`
  - 部分失敗（單一難度/稱號/BEST-NEW 等）仍產單包並警告，缺段保留標記+表頭。
- **妮姬**（blablalink.com Shifty Pad，API 兩請求間隔 700ms；名稱對照 193 筆內嵌）：
  一名角色一列共 24 欄：
  `角色,戰力,突破,收藏品,頭盔,胸甲,護臂,鞋子,技能1,技能2,爆裂技能,造型編號,`
  `頭盔詞條1,頭盔詞條2,頭盔詞條3,胸甲詞條1,胸甲詞條2,胸甲詞條3,`
  `護臂詞條1,護臂詞條2,護臂詞條3,鞋子詞條1,鞋子詞條2,鞋子詞條3`
  詞條 12 欄 = 四部位 × option1–3 原始槽位，每格「名稱 數值%」
  （如 `攻擊 11.81%`），無詞條留空；同部位重複名稱各占一格；
  未知 function_type 保留原始類型名+數值並警告。
  裝備寫法無/穿戴/Lv.0–5，突破星星/x01–x06/MAX，收藏品/珍藏品照舊。
  陣容分頁不由書籤抓取（網站編輯/複製用，格式另見網站）。
  身份參數探索：hook 攔 api.blablalink.com POST 收集候選欄位與
  endpoint 名稱、掃 storage/cookie/IndexedDB；候選全部納入交叉組合
  （排除 *_uuid／compareAge 雜訊，li_openid/openid/li_uid/intl_ubid
  都試，area 以 nikke_area_id＞area_id＞target_*＞region 排序）並加
  型別變體（純數字字串↔數字，已知正確型態 open=字串、area=整數
  優先），初始上限 24 組、間隔 700ms 唯讀驗證，已試過的 payload
  全程去重。等待期間（自動觸發／popup／手動操作）hook 收集到新
  候選值時 debounce 後自動試未試新組合（總上限 40 組），成功自動
  繼續；body 含本名 intl_open_id+nikke_area_id（exact）優先試。
  候選與自動點重新整理都失敗後，面板顯示「開新視窗擷取身份」
  按鈕，使用者點擊 handler 內同步 window.open 目前頁面網址
  location.href（開同頁觸發載入，不硬寫清單路徑），再輪詢
  掛 hook 攔它載入時的 exact 身份（約 60 秒逾時可再按，擷取到
  自動關閉）；手動操作指示保留為備案。面板診斷只顯示欄位名與
  endpoint 名稱，不含身份值。
  2026-12-27 真實登入實測：15:30 舊版只試 open 前 3 × area 前 3
  共 9 組全回 1301000 InvalidUid，頁面不打 GetUserCharacters
  （清單可能快取）；15:39 修復第一輪複測：storage 無 area 候選
  （只有 region）初始嘗試回 1303001 param invalid，自動開 popup
  被擋（不在使用者手勢內），手動操作後其他 endpoint 帶來
  nikke_area_id 等新 area 候選但舊流程只等 exact、從未試新組合。
  第二輪（v2026.12.27-4）待使用者複測，尚未驗證真實登入能抓通。

三支在錯誤網站或錯誤路徑按書籤，面板直接給「前往…網站」按鈕（maimai DX NET /
CHUNITHM NET / Shifty Pad），不送出任何請求；錯誤頁面／未登入／抓取進行中
不顯示「複製全部」按鈕與貼上說明，抓取成功（或部分成功可複製）才顯示
（v2026.12.27-5）。maimai 面板完成文字區分譜面總數與有成績筆數
（「譜面 N 張（有成績 M 筆）」）。

共通：儲存格以 `+`/`=` 開頭（如曲名 `+♂`）前置單引號，避免 Sheets 當公式；
複製走 Clipboard API，失敗退回 textarea。

## 開發

- `src/*.js`：書籤本體（IIFE，無 `javascript:` 前綴；解析函式掛
  `window.__GSB_*__` 供測試，`globalThis.__GSB_TEST__` 時不自動執行）。
  抓分邏輯與單包輸出分離，之後 OAuth 一鍵寫表可沿用。
- `node build.mjs`：產生入口頁 `index.html`／`install.html`（同內容，
  只導向）與四遊戲獨立頁 `maimai.html`／`chunithm.html`／`nikke.html`／
  `phigros.html`。遊戲頁由 `build.mjs` 的 `games` 設定陣列驅動，之後加
  新遊戲只要在陣列加一筆設定並新增 `src/<id>.js`，入口卡與 `<id>.html`
  自動產生，不用改版式；無書籤遊戲加 `noBookmark:true`（如 Phigros），
  頁面改說明貼表方式、不讀 src。
- 測試：`node --test test/maimai.test.mjs test/chunithm.test.mjs test/nikke.test.mjs test/loader.test.mjs`
  （fixture 依 Python parser 預期手工組；2026-12-27 熱更新版
  四檔合計 30 項全過，含 loader URL/兩路備援/失敗訊息/版本一致）。

## 未實測（需真實登入驗證）

妮姬 2026-12-27 15:30／15:39 真實登入實測失敗（見上），
身份修復第二輪 v2026.12.27-4（新候選自動試＋popup 按鈕）待複測；
maimai 單包版已真實登入實測並逐筆比對（見上，total 修正待複測）；
CHUNITHM 單包版還沒逐筆比對：CHUNITHM token 流程、面板與剪貼簿表現、
貼進 Sheets 後單引號與百分比呈現、CHUNITHM 大書籤拖放/同步。
測試表已改單包格式（「資料」分頁；妮姬另有「陣容」分頁）。

## 貼好後看成績（公開小工具）

- maimai：https://hot-ice-cream.github.io/MaimaiListPublic/
- CHUNITHM：https://hot-ice-cream.github.io/ChunithmListPublic/
- 妮姬：https://hot-ice-cream.github.io/NikkeListPublic/
- Phigros 進度小工具：https://hot-ice-cream.github.io/PhigrosListPublic/
  （貼自己的試算表）

公開小工具支援雙輸入：舊分頁版與書籤單頁版（「資料」分頁）都可以讀，
自動偵測、狀態列標示目前讀的是哪一種。個人版不動。

## 發布

GitHub 倉庫 GameSyncBookmarklet 已建立（Public，2026-12-27），
安裝頁推 `gamesync-bookmarklet-publish/` 內容到 GitHub Pages：
https://hot-ice-cream.github.io/GameSyncBookmarklet/
安裝頁右下角有版本號（現 v2026.12.27-24），每次更新遞增並回報。
v2026.12.27-8 安裝頁頂部（標題/說明下方、卡片上方）加三個公開
小工具連結按鈕（maimai / CHUNITHM / 妮姬，貼自己試算表連結看成績），
卡片下方既有連結保留。v2026.12.27-9 三支書籤加「傳到網站看」
一鍵 postMessage 傳輸（協定見上），單包/詳細版格式不變。
v2026.12.27-10 maimai 基本資料加卡名/Rating 兩列（見上），
其他區段不變。v2026.12.27-11 網站顯示名稱改叫小工具
（maimai 進度小工具／CHUNITHM 查分小工具／妮姬圖鑑小工具），
網址不動。v2026.12.27-12 修妮姬身份 popup 網址 404：popup 改開
目前頁面 location.href，錯誤頁「前往 Shifty Pad 網站」改
https://www.blablalink.com/shiftyspad/home（進去後點妮姬圖鑑）。
v2026.12.27-13 安裝頁視覺改版成工具入口站：hero 區、頂部三張
小工具入口大卡導向各小工具網站，下方三遊戲頁籤分區（每區只放
該遊戲書籤按鈕、小工具連結與使用步驟），深色主題、各遊戲主題色，
純 CSS 無外部圖片/字型，功能/連結/書籤 href 不變。
書籤本身不含任何個人資料或試算表 ID。
v2026.12.27-14 移除完整版書籤只留熱更新版；安裝站拆入口頁＋
三遊戲獨立頁面（入口三張大卡超連結導到 maimai.html／
chunithm.html／nikke.html，不是同一頁選單；各頁只放該遊戲書籤、
步驟與開啟小工具按鈕，index.html 與 install.html 同內容）。
v2026.12.27-15 入口卡說明縮短（抓分書籤＋小工具），
入口與三遊戲頁文案精簡，功能不變。
v2026.12.27-16 安裝站平滑過渡（頁面載入淡入上浮、卡片/按鈕
hover 與 focus 過渡、跨頁淡入，尊重 prefers-reduced-motion）
＋手機安裝教學（參考 MMBL mai-tools 裝法：電腦裝好同步手機最
簡單，或複製程式碼後加書籤編輯換網址；iPhone Safari 書籤列表
點、Android Chrome 網址列打書籤名點 javascript 項），每遊戲頁
有複製書籤程式碼按鈕，面板按鈕加大好按。
v2026.12.27-17 三支面板 header 改 flex（標題可縮可換行、關閉鈕
固定不被壓），修 maimai 標題與關閉鈕重疊；關閉按鈕只留 ✕
（aria-label 保留「關閉」）。
v2026.12.27-18 maimai 達成率輸出拿掉 % 號：單包全曲成績與
詳細版各難度改純數字四位小數（如 100.9166），貼試算表不會被
百分比格式只顯示兩位、尾數看起來變 00；內部解析仍認 NET 的
% 文字，中二/妮姬功能不變。
v2026.12.27-19 手機傳網站改複製後開小工具貼上匯入（新分頁
斷 opener 的替代流程），桌面 postMessage 不變。
v2026.12.27-20 手機改網址帶資料：單包 TSV deflate-raw 壓縮＋
base64url，同分頁跳小工具 `#gsb-data=v1.…`，網站讀完清網址；
不支援或 URL 超過約 30000 字元退回 -19 複製流程（maimai
真實規模 URL 約 62.7k 字元會退回，中二/妮姬可走網址）。
v2026.12.27-21 手機網址帶資料上限 30000 提高到 100000
（三支一致），maimai 真實規模 URL 約 62.7k 字元可同分頁跳轉，
手機實測中；超限或壓縮不支援仍退回複製流程。
v2026.12.27-22 傳到網站看改 MMBL 式真連結（參考 myjian
mai-tools）：面板真實 <a target="_blank" rel="opener"> 無
noopener，使用者點開小工具保留 opener，網站 ready 後書籤才
傳 TSV，手機桌面統一主流程；網址帶資料與複製貼上改面板次要
「備援傳輸（網址/複製）」，逾時提示改用備援。

- v2026.12.27-23：iOS Chrome 真連結逾時除錯，target 改具名（MMBL 式）、移除 rel=opener、逾時 15→60 秒、ready 允許不帶 game 欄位。
- v2026.12.27-24：依裝置分流，桌面恢復 window.open、手機真連結（固定具名 target 重用桌面舊分頁壞桌面）。
- v2026.12.27-25：桌面 window.open 與手機真連結改唯一具名分頁（gsb<game><timestamp>）：_blank 隱含 noopener 斷 opener、固定名重用舊分頁，唯一名每次全新不重用、opener 保留；ready 來源鎖定 popup 不變。
- v2026.12.27-27：妮姬路徑判斷放寬，blablalink.com 的
  /shiftyspad、/shiftyspad/ 與其下子路徑（含 home、nikke-list）
  都認，舊拼法 shiftypad 同樣相容；錯誤頁前往按鈕仍去
  /shiftyspad/home。
- v2026.12.27-28：入口加第四張卡「Phigros 進度小工具」導
  `phigros.html`，說明 Phigros 沒有書籤抓分、靠試算表貼連結看進度，
  連小工具；三支書籤版本同步 bump。
- v2026.12.28-1：Phigros 頁拿掉作者個人連結，入口只留小工具；
  三支書籤版本同步 bump。
- v2026.12.28-3：三支書籤「備援傳輸（網址/複製）」按鈕改預設隱藏、主傳輸失敗（逾時／popup 被擋或被關／ack ok:false）才顯示啟用，重試先收回；備援功能本身不變。
