# CLAUDE.md — 澳洲 H5N1 疫情監控與 Nestlé Purina Blayney 風險評估系統

本檔案給每次在此 repo 工作的 Claude 讀。專案背景、核心規則、已知資料完整性陷阱都寫在這裡，避免重蹈覆轍。

## 專案是什麼

雙產出的靜態網站系統，服務對象是評估 Nestlé Purina Blayney 廠（NSW）寵物食品原料供應鏈風險：

1. **疫情監控頁**（`index.html` / `index_en.html`）— 由 `h5n1.py` 執行 `compile_template()` 從 `report_template.html` / `report_template_en.html` **動態編譯**產生，每天兩次由 `.github/workflows/auto_update.yml` 自動跑。
2. **風險評估頁**（`risk_assessment.html` / `risk_assessment_en.html`）— **不是**模板編譯產物。`h5n1.py` 只有 `sync_risk_assessment_weekly()` 會碰它，且只改「歷次週報歸檔」彈窗的連結。其餘內容以前是人工手改的靜態 HTML，**2026-09-16 已改為讀取 `assets/js/cases_events.js`（`window.casesEventsEmbedded`）在載入時動態校正**（見下方「已修復」），但候鳥數字與部分敘述文字仍是靜態，改動前務必先看下面的清單。

**這個「一個全自動、一個半自動」的落差是本專案最大的資料完整性風險，修改前必讀。**

## 最高指導原則（來自 AGENT.md，勿違反）

- 台灣 BAPHIQ 檢疫是以「州（State）」為封鎖單位。NSW 境內**任一**商業家禽場確診 = 全州立即封鎖，與距離 Blayney 廠幾公里無關。
- 風險評估錨點必須是「NSW 商業家禽 0 確診」與「野鳥是否外溢至 NSW 商業聚落」，嚴禁用物理距離模糊焦點。
- 候鳥數據（eBird/Movebank/GBIF/ALA）是領先指標，不是終點指標；真正的紅線永遠是 NSW 商業場是否確診。

## 2026-09-16 稽核與修復摘要

### 已修復（程式碼層級）

1. **`h5n1.py` 新增 `write_cases_events_js()`**：每次編譯都把 `official_stats`（跟 `index.html` 的 `window.OFFICIAL_STATS` 同一份資料）寫到 `assets/js/cases_events.js`（`window.casesEventsEmbedded`）。`risk_assessment.html`/`_en.html` 原本就寫了讀這個全域變數的程式碼（`syncTimelineDataWithLiveStats()`），但從未有檔案真正賦值它，是死綁定——現在補上了。
2. **`parse_daff_official_stats()` 的離線 fallback 從寫死字典改為真的重新計算**：DAFF 官網連不上時，以前永遠退回函式最上方寫死的舊字典（長期停在 484 起/NSW 22 起）；`compute_stats_from_cases()`（用 `cases_events.json` 重新統計的權威回退方案）明明就存在，卻從來沒被呼叫過。現在 DAFF 連不上時會先呼叫它，用資料庫自己的最新內容回推，不會再退回好幾週前的數字。
3. **`risk_assessment.html`/`_en.html` 新增 `syncCaseEventsFromEmbedded()`**，在 `window.addEventListener('load', ...)` 第一步執行，把 NSW 卡片（`#kpi-nsw-events-val`）、科學矩陣的 NSW/VIC/SA 數字、`select-nsw-events` 下拉選單文字與分數分級、方法論 Modal 裡的「484 起」等全部改為讀 `window.casesEventsEmbedded` 動態產生，不再是寫死文字。
4. **`onload` 初始化鏈改成逐步 `try/catch`**：稽核時用 Playwright 實測發現，只要 Chart.js CDN 被擋（企業防火牆常見情境，這也是本專案自己在 README 反覆提到的痛點），`initRadarChart()` 一拋錯就會讓同一個監聽器裡後面所有步驟（包含決定風險分數的 `recalculateRisk()`）整串不執行，NSW 卡片、風險分數、Decision Zone badge 全部停在初始靜態值。現在每一步獨立 `try/catch`，一步失敗不影響其他步驟。
5. **`total_birds` 欄位名 bug**：`risk_assessment.html`/`report_template.html` 多處讀 `state_summary.NSW.total_birds`，這個欄位在 `bird_data.json` schema 裡不存在，永遠 fallback 到寫死值。已改為對 `high_risk_observations` 現場 `reduce` 加總（跟 `renderEbirdOnMap()` 原本就寫對的邏輯一致）。
6. **`report_template.html` 補上 `#ebird-total-obs`（首頁候鳥總數大字）的 JS 綁定**：以前完全沒有綁定，永遠顯示編譯當下的靜態文字。
7. **候鳥資料新鮮度警示**：`bird_data.json` 的 `fetched_at_utc` 超過 2 天沒更新時，兩個頁面都會顯示「⚠️ 資料已 N 天未更新」，不再讓使用者誤以為數字是即時的。
8. **雜項一致性修正**：Decision Zone Matrix 的「當前現況」註記改成動態貼到真正對應的分數區間卡片上（含 `isCommercialFarmInfected` 觸發時強制標在紅色區）；「商業禽場爆發 (+75分)」按鈕文字改成「強制封頂 100分」以符合 `recalculateRisk()` 的實際邏輯；Card 2（商業家禽與蛋場狀態）改成會跟著模擬器的商業禽場爆發開關變色，不再永遠顯示綠色安全；移除 `report_template.html`/`_en.html` 對 `gbif_bird_data.js`（193KB）的死重量載入（該頁從未讀取它）；ZH 版工廠地緣距離卡片補上 `MIN_DISTANCE_PLACEHOLDER`（EN 版本來就有，ZH 版之前漏掉，永遠顯示寫死的「215 公里」與具體卻可能過期的地名）。
9. **`call_gemini_api_with_retry()` 備援模型清單全滅（連續修過兩輪）**：真實環境 GitHub Actions log 證實 `gemini-2.0-flash`/`gemini-1.5-flash`/`gemini-1.5-pro` 三個備援模型全部回 404「no longer available」。第一輪改成 `gemini-2.5-flash` → `gemini-2.5-flash-lite` → `gemini-2.5-pro`，結果同一天 2 小時後再測，`gemini-2.5-flash-lite`/`gemini-2.5-pro` 兩個也雙雙回 404「no longer available to new users」——Google 端下架速度快到「剛修好就又壞」，具名備援模型清單本身就是不可靠的策略。**最終做法（現狀）：不再猜測其他具名模型，`models` 清單改成 `["gemini-2.5-flash", "gemini-2.5-flash"]`，也就是唯一經真實環境反覆驗證有效的模型重試兩次**，見 `h5n1.py` 第 530 行附近的說明註解。往後若這個模型也開始 404，不要再猜新模型名稱，先用真實 log 確認可用的模型再改。
10. **`fetch_movebank_data()` 從未真正呼叫過 Movebank API（已確認，非推測）**：舊版只依 `MOVEBANK_USER`/`MOVEBANK_PASSWORD` 環境變數是否存在印一行狀態訊息，實際永遠寫死 `AUSTRALIAN_STUDY_TRACKS`（6 條航跡，日期凍在 2026-08-01~09-08，跟「651 隻候鳥」凍結問題是同一類「看起來像即時、實際是死資料」陷阱，只是這次連 log 都沒老實說）。使用者確認持有真實 Movebank 帳密後，已改為呼叫新函式 `fetch_movebank_live_tracks()`：
   - 用 `entity_type=study` 抓可存取研究清單，依「名稱含 Australia/Australian（+100）> `main_location_lat<0` 南半球（+20）> 物種關鍵字命中海鳥/涉禽（+10）> 有下載權限（+5）」排序，取前 10 個候選，避免抓到象海豹、食蟻獸等跟澳洲候鳥完全無關的研究。
   - 實作 Movebank 的**授權條款自動同意流程**：`_movebank_get()` 內部若第一次請求回傳的不是 CSV（代表伺服器回的是授權條款全文，HTTP 200 或 403 皆可能），會對該回應內文算 `hashlib.md5`，帶著 `license-md5=<hash>` 重送同一請求，即可解鎖真正資料——這是 Movebank API 官方協議，不是繞過驗證。
   - 輸出 JSON 新增 `is_live_data: bool` 欄位與對應 `source` 文字，`report_template.html`/`risk_assessment.html` 的候鳥走廊區塊已綁定這個欄位動態顯示「即時連線」或「範例資料」，不再永遠寫死顯示「Live GPS」。
   - **真實環境驗證結果（2026-09-16，run 35100408995）**：授權自動同意流程本身運作正常，log 可見多筆 `自動同意授權條款後成功取得資料 (license-md5 已接受)`（Nankeen Kestrels South Australia、Green python Cape York、Christmas Island flying fox、Swamp wallabies Phillip Island、humpback whales east coast、Western Ringtail Possum、Juan Fernández Petrel、Indian yellow-nosed albatross Amsterdam Island、ICARUS Seychelles Sooty terns 等）——但每一個都緊接著 `解析出 0 個個體，0 條有效航跡`，代表這個帳號目前排到的可讀 study 近 30 天內都沒有任何個體回傳 GPS 座標（很可能是已結束的歷史研究專案，不是程式邏輯錯誤）。系統會如預期安全退回範例資料（`is_live_data: false`），不會顯示假的「即時」標籤。
   - **排序權重修正 (第三輪，2026-09-16)**：上述測試結果本身就暴露了排序邏輯的問題——`Australia` 字樣權重（+100）遠高於物種關鍵字（+10），導致 Water buffalo/Swamp wallabies 這種名稱含 Australia 但跟候鳥完全無關的研究排到前面。使用者直接在 Movebank 官網（movebank.org）用 taxon search 找到 3 個貨真價實的東亞—澳大拉西亞遷飛區 (EAAF) 候鳥研究：`Tracking Curlew sandpipers/Great Knots/Red-necked stints along the EAAF`——名稱完全沒有 Australia 字樣，卻是本專案風險物種清單裡的核心物種（大濱鷸、紅頸濱鷸都在 GBIF 的 `HIGH_RISK_SPECIES` 學名清單裡）。已重新調整權重：使用者驗證過的研究名稱給保證最高分（+1000）；`EAAF` 關鍵字次高（+50）；物種關鍵字權重從 10 提高到 30；`Australia` 字樣權重從 100 大幅降到 15（只當次要加分）。**同時修掉一個會讓這 3 個研究永遠進不了候選池的邏輯錯誤**：`pool = downloadable or visible_only` 是 Python `or` 短路邏輯，只要帳號名下有任何一個有完整下載權限的 study（即使跟候鳥無關），`visible_only`（只能看中繼資料、需另外申請下載權限的 study）就整組被忽略——但這 3 個 EAAF 研究很可能正是這種需要另外申請的類型（Movebank 網頁上顯示「Contact owner」）。已改為兩邊取聯集（依 study id 去重）。**尚未在真實環境驗證**（沒有 Movebank 帳密的沙盒環境只能確認語法與計分邏輯正確，無法確認這 3 個 study 最終是否真的能透過 license-md5 流程拿到資料，或需要使用者先跟 study 擁有者申請權限）。
11. **⚠️ `h5n1_weekly_slides.html`（疫情週報簡報）與 `risk_assessment_slides.html`/`_en.html`（風險評估模型週報簡報）從未被本輪任何一次稽核觸及，是全新發現的死角，且已修復**：這三份 16:9 簡報檔案完全獨立於 `index.html`/`risk_assessment.html`，`sync_weekly_slides()`/`sync_risk_assessment_weekly()` 每週一自動跑，但**只做「歸檔」跟「把封面日期區間文字換掉」**，完全不校正內容數字。稽核發現：
    - `h5n1_weekly_slides.html` 內容最後一次真正修改是 2026-09-14（`git log` 證實），完全沒有讀取任何 JSON/JS 資料，NSW「22 起」、全澳「484 起」、陰性排除「1,273 起」、熱線通報「34,358 筆」、SA/VIC/TAS/WA/QLD 各州數字全部寫死在 HTML 裡，跟今天在主頁面修過的「死綁定」是同一類問題，只是這次連綁定的嘗試都沒有。
    - `risk_assessment_slides.html` 唯一一處試圖讀 `casesEventsEmbedded` 的程式碼（時間軸圖表當前點）寫的是 `Array.isArray(window.casesEventsEmbedded)`——但這個變數實際上是物件不是陣列，判斷永遠是 `false`，是**跟 `risk_assessment.html` 的 `syncTimelineDataWithLiveStats()` 同一種「假設錯誤資料型態」bug**，圖表當前點永遠停在寫死的 `498`。KPI 卡片「NSW 全州野鳥確診事件」的「22 起事件」中英文版都是純靜態文字，完全沒有綁定。
    - **修復方式**：三個檔案都加上 `<script src="assets/js/cases_events.js">`（`h5n1_weekly_slides.html` 原本完全沒有引入任何 embedded JS）；用 `data-bind="total-events"`/`nsw-events`/`sa-events`/... 等屬性標記所有「當前累計數字」，載入時用一個小函式統一查詢並覆寫；`risk_assessment_slides.html` 的 `Array.isArray` 誤判改為直接讀 `.total_events`。已用 Node Playwright 對 `file://` 直接開檔驗證：`h5n1_weekly_slides.html` 全澳 551/NSW 32/SA 299/VIC 169/TAS 38/WA 10/QLD 2/陰性排除 2,450/熱線通報 45,115 全部正確跟 `assets/js/cases_events.js` 一致；兩份 `risk_assessment_slides*.html` 的 KPI 卡片也正確顯示 32 起/32 Events。
    - **刻意不修的部分**：像「由上週 17 起增至 22 起」「單週激增 +137 起」「自上週一 (8/24) 約 347 起爆發增長至 484 起」這類**週間比較敘述文字**維持原樣不自動改寫——這個專案沒有可靠的「上週總數」資料來源，硬猜一個「上週數字」會製造出看起來精確、實際是編造的假趨勢敘述，風險比維持一句過期但至少誠實的舊敘述更高，屬於商業/編輯決策而非程式 bug，留給人工每週手動更新這段敘述文字。

驗證方式：以 Node Playwright（`file://` 直接開檔）逐一讀取上述 DOM 元素文字並比對 `cases_events.json`/`bird_data.json` 重新算出的 ground truth，確認一致；另外用 `setCommercialFarmStatus(1)` 模擬商業禽場破口情境，確認 Card 2、Decision Zone badge、風險分數三處連動正確；Movebank 授權流程用本地 mock `requests.get` 單元測試過 accept/retry 邏輯，並在真實 GitHub Actions 環境跑過確認 log 行為與程式碼邏輯一致。

### 尚未修復，需要人工決定或無法在此環境驗證

1. ~~**`EBIRD_API_KEY` 這個 GitHub Secret 從未設定過**~~ **（2026-09-16 已由使用者於 GitHub Secrets 補上，並經真實環境驗證修復）**：舊 log 證實 `[eBird API] 未設定 EBIRD_API_KEY 環境變數，跳過候鳥數據抓取`，`bird_data.json` 的「651 隻」是 2026-09-07 一次性手動上傳快照，從未被自動化真正抓過。使用者新增 Secret 後，最新一次真實 Actions 執行（run 35100408995 前後）確認 eBird API 抓取成功，回傳 151–158 筆新鮮的高風險觀測記錄，`bird_data.json` 的 `fetched_at_utc` 已能正常每次更新，不再凍結。
2. ~~**`ala_bird_data.json` 從未產生過**~~ **（2026-09-16 已修復，尚待真實環境驗證）**：根因是 `fetch_ala_data()` 用裸 `requests.get()`，被 `biocache.ala.org.au` 的 WAF 直接判定為爬蟲回傳 HTTP 403。已改為呼叫 `smart_fetch_url()`，走跟 DAFF 同一條「curl_cffi Chrome 指紋擬真 → CF Worker 代理 → 真實 Playwright 瀏覽器 → 純 requests」四段降級鏈；並在收到 Playwright 回傳的 HTML 包裝 JSON（`<pre>...</pre>`）時自動剝殼解析。**修復途中另外發現並修掉一個更底層的 bug**：`playwright_fetch_url()` 在一般網址導航情境下（未傳入 `html_content`）永遠 `return html_content`（也就是永遠回傳呼叫時傳入的 `None`），而不是回傳它自己抓到、存在 `fetched_html` 變數裡的真實內容——這代表 `smart_fetch_url()` 的「真實瀏覽器」防線，包括原本 DAFF 也在用的那條，一直以來對「導航到目標網址」這種一般用法都是死的，只有靠前面 curl_cffi 那一段先成功才會被誤以為整條鏈有效。此 bug 已修（改為 `return fetched_html`），理論上同時提升了 DAFF 抓取的韌性，但兩者都還沒有機會在真實 GitHub Actions 環境跑一次驗證（沒有 curl_cffi/Playwright 的沙盒環境只能確認不會 crash，無法確認真的抓得到 ALA 資料）。~~**已知限制**：即使抓取修好，目前 repo 裡沒有任何一個 `assets/js/*.js` 或 HTML 頁面讀取 `ala_bird_data.json`~~ **（2026-09-17 已補上前端綁定，見下方同日期章節）**：`risk_assessment.html`/`_en.html` 已加上 `assets/js/ala_bird_data.js` 與 `renderAlaOnMap()`，抓取失敗時會安全隱藏而非顯示假的 0 筆資料；但抓取端本身在真實環境仍持續失敗（WAF 擋 GitHub Actions IP），所以目前地圖上實際還看不到 ALA 圖層，只是「資料一旦能抓到就會自動顯示」，尚未有機會用 `available:true` 的真實資料驗證圖層渲染是否正確。
   - **真實環境驗證結果（2026-09-16，run 35122363227）**：`playwright_fetch_url()` 的 bug 修復本身已證實有效——同一次執行裡 DAFF（37,551 字元）、NSW/WA/TAS 州政府頁、Google News RSS 全部透過 curl_cffi 成功；SA/VIC/QLD 政府頁則是 curl_cffi 失敗、CF Worker 失敗後，真的靠 Playwright 拿到 15~25 萬字元的真實內容（過去這條路徑是死的，永遠 None）。但換到 `biocache.ala.org.au` 時，curl_cffi 靜默失敗（沒印出任何訊息，可能是回應太短沒進判斷式）、CF Worker 回 503，Playwright 導向後**只拿到 195 字元**——遠低於 `smart_fetch_url()` 內建的「回應需 > 500 字元才採信」門檻，因此正確地被判定為不可信內容而放棄，`requests` 最後一段大概率再次被拒。195 字元太短，不可能是真正的候鳥觀測 JSON（就算查無資料也會是幾十筆欄位的結構），比較可能是 WAF 針對 GitHub Actions 的 IP 網段直接回傳一個極簡拒絕頁/錯誤訊息，**擋的是來源 IP，不是瀏覽器指紋**，所以就算換成真的無頭瀏覽器也一樣被擋。結論：`smart_fetch_url()` 本身這次證實修對了（DAFF 等既有用途因此更穩），但 ALA 這個資料源目前在 GitHub Actions 執行環境下仍然抓不到，是否要再花時間試其他繞法（例如自架代理、換不同 CF Worker 路由）留給使用者決定是否值得投入。
3. **⚠️ `assets/js/purina_auth.js` 的「機密存取」密碼門完全是裝飾性的，不是真的資安控制（repo 已確認是 public）**：查過 `api.github.com/repos/bluebirdfinder/AU-H5N1-Daily-Report`，`private: false`——不是「如果公開」，是確定公開。這支檔案在前端硬編碼了明碼密碼清單，且驗證邏輯只是在頁面上蓋一層視覺遮罩（overlay），**底層 DOM 內容從頭到尾都完整存在，沒有被移除或加密**——稽核時用 Playwright 直接讀 DOM 就拿到全部風險評估數字，完全不需要通過這個「密碼驗證」；密碼本身也進了 git 歷史，就算之後改掉，舊 commit 仍查得到。任何人打開瀏覽器開發者工具、`view-source`、或直接 `curl` 都能看到頁面宣稱的「商業機密與未公開流行病學遙測數據」，密碼門形同虛設，而且「每月換密碼」這種做法對這個漏洞沒有實質幫助（擋的是「按驗證鈕」這個動作，不是「拿到資料」這件事）。這不是程式碼稽核要修的範圍，是商業/架構決策：要嘛不再宣稱「機密」，要嘛認真做私有網站/伺服器端驗證，使用者已知悉、留待內部討論後再處理。

**教訓**：往後任何「這個數字對不對」的問題，先用 `python3` 對 `cases_events.json` / `bird_data.json` 重新算一次 ground truth，不要只看 HTML 顯示的字。畫面好看 ≠ 數字是活的；有 `id` 也不代表真的有 JS 在寫它，要親自 grep 確認賦值那一行存在。

## 2026-09-17：高風險候鳥物種清單擴充（依官方權威來源，非隨口列的清單）

使用者親自在 Movebank 上找到 3 個真正相關但清單漏掉的 EAAF 候鳥研究後，追問「候鳥物種清單有沒有漏」，進而要求依 WOAH/澳洲官方來源重新核對。此環境的網路政策擋掉了 `dcceew.gov.au`/`wildlifehealthaustralia.com.au`/`birdlife.org.au`/`woah.org` 等網域（`WebFetch` 全部回傳 `EGRESS_BLOCKED`，且 `/root/.ccr/README.md` 明確說這是組織政策、不可繞過），改由使用者直接貼上兩份官方文件全文：

1. **Wildlife Health Australia《Avian influenza in wildlife in Australia》Fact Sheet（2026-09，v5.2）**：確認雁形目（Anseriformes：鴨/天鵝/雁）與鴴形目（Charadriiformes：鷗/燕鷗/鷸鴴）是所有 AIV 的天然宿主——跟現有清單的「目」層級選擇方向一致。關鍵細節：**澳洲本土雁鴨科不會遷徙出境**，真正把病毒帶進澳洲的是三條路徑：① 每年 8-11 月從北半球遷徙來的鴴形目候鳥、② 常年從澳洲以北進入的雁鴨科、③ 常年從南極/亞南極遷徙來的海鳥（賊鷗、鸌）。此文件沒有列出具體物種清單。
2. **DCCEEW「H5 bird flu and native species」+ BirdLife Australia／Charles Darwin University 聯合《國家風險評估》報導**：明確點出方法論陷阱——國家風險分數 = 易感性（susceptibility）+ 脆弱性（vulnerability，滅絕風險），**兩者混在一起，不能直接當「監測用的高風險物種清單」使用**。原文自己警告：劍尾鸚鵡、須冠蜜鳥、平原走鴴這些極危陸鳥雖在「高風險」清單上，但「不太可能暴露於病毒或傳播病毒」，純粹因族群小、一感染就可能滅絕才上榜。真正該採用的是文中明確點名「易感性高、會傳播病毒」的物種：**黑天鵝（Black Swan）、麥雞鵝（Magpie Goose）**（澳洲鵜鶘已在清單）。Christmas Island Frigatebird、Abbott's Booby、Heard/Macquarie Island Imperial Shag 等「極度風險」物種**刻意不採用**——牠們風險分數主要來自「單一離島繁殖地」的脆弱性，地理上侷限在偏遠外島，跟 NSW/Blayney 廠風險路徑關聯低。

**已修改**：`h5n1.py` 三處物種清單都補上——GBIF 的 `HIGH_RISK_SPECIES`（學名精確清單）新增 `Calidris ferruginea`（尖尾濱鷸，使用者親自在 Movebank 找到的 EAAF 旗艦候鳥，原本只能靠關鍵字間接抓到）、`Cygnus atratus`（黑天鵝）、`Anseranas semipalmata`（麥雞鵝）；eBird 與 Movebank 的 `HIGH_RISK_SPECIES_KEYWORDS` 都補上 `"swan"`/`"goose"`（Movebank 另加 `"cygnus"`/`"anseranas"` 學名關鍵字）。**尚未在真實環境驗證**（下次自動排程或手動觸發 workflow 時才會實際查到這幾個新物種的觀測記錄）。

**方法論教訓**：往後任何「拿官方清單擴充物種清單」的請求，第一步永遠是先確認**這份清單衡量的是什麼**——「會不會滅絕」跟「會不會傳播」是兩個完全不同的問題，同一份報告混著兩者算出一個分數時，不能只看排名高低就照單全收，要找報告裡明確點出「這個物種易感性高/會傳播」的那一句話再採用。

## 2026-09-30：DAFF 改制現況複查 + GBIF 資料凍結 8 天的真 bug + 哺乳類跨種案例追蹤缺口

使用者以「DAFF 決定改變數據公布方式」為前提要求重新稽核。查證結果：DAFF 的「事件制」改版是 **8/12** 生效（本專案早已因應，`compute_stats_from_cases()` 與資料庫裡的「DAFF 官方 8/12 事件導向個案」標記都已存在），搜尋沒有找到 8/12 之後還有第二次公布格式變更——所以這次稽核的重點反而是「13 天無人看管期間有沒有東西悄悄壞掉」跟「現實疫情有沒有新發展沒跟上」，而不是回應一次新的 DAFF 改版。

1. **跨頁一致性複查（全部通過）**：用 Playwright 重新驗證 09-16/17 修過的 6 個位置（index/index_en 的 `OFFICIAL_STATS`、risk_assessment/_en 的 KPI 卡、兩份 `risk_assessment_slides` 的 KPI、`h5n1_weekly_slides` 的全部 `data-bind`），13 天、超過 15 次自動排程執行後全部仍與 `cases_events.js` 一致（全澳 666 / NSW 67），沒有回歸。
2. **⚠️ GBIF 資料「看起來每天在更新、實際上 8 天沒抓到任何新記錄」（真 bug，已修復）**：`fetch_gbif_data()` 的查詢參數只有 `country`/`scientificName`/`hasCoordinate`/`limit`，完全沒有帶日期範圍或排序參數。GBIF 的 `occurrence/search` 在沒有 `eventDate` 篩選時，回傳的是內部預設排序（非按時間新舊）的固定前 N 筆——逐筆比對 2026-09-22 與 2026-09-30 兩天的 `gbif_bird_data.json`，570 筆記錄的「物種+經緯度+日期」組合**完全相同**，只有 `fetched_at_utc` 時間戳在變。跟 Movebank/週報簡報是同一種「有真的打 API、但回傳內容從未真正變化」的陷阱，只是這次連程式邏輯本身都沒錯，純粹是漏了一個查詢參數。**修復**：新增 `eventDate` 近 90 天滾動區間篩選，讓查詢範圍隨執行當下時間往前推移，新記錄會進入窗口、舊記錄會被排除。**尚未在真實環境驗證**（需要下次排程執行後比對 `gbif_bird_data.json` 是否真的隨日期變化）。
3. **哺乳類跨種案例完全未被追蹤（新發現的範疇缺口，非既有邏輯的 bug）**：真實世界 2026 年 8-9 月已有紅狐（Adelaide）、澳洲海獅、海豚、長鼻毛皮海豹等哺乳類 H5N1 確診案例（WWF/The Conversation/CSIRO 相關報導證實）。（⚠️ 已更正，見下方 2026-09-30 後續章節：DAFF 逐筆 xlsx 實際含 18 筆哺乳類事件，網頁物種圖表才是純野鳥）查證發現 DAFF 官方「Event data」網頁圖表本身只顯示鳥種——爬到的 `species_counts` 8 個分類全是鳥種，加總剛好等於 `total_events`，完全沒有哺乳類項目，代表我們的爬蟲忠實反映了 DAFF 這張表的統計範圍，不是漏抓。但連帶發現 `discover_new_cases()`（新地點自動偵測）的關鍵字清單（`wild bird`/`petrel`/`skua`/`seabird`/`influenza`/`h5n1`/`h5`/`detection`）完全沒有 `fox`/`seal`/`dolphin`/`sea lion`/`mammal` 等哺乳類關鍵字——若 DAFF 未來把哺乳類案例併入同一張表，現有邏輯會直接把相關段落濾掉，連被動發現的機會都沒有。使用者決定新增追蹤，但要求先評估資料來源（官方或有公信力媒體），**已實作：見下方後續章節（改用 DAFF 官方 xlsx，不需另外評估媒體來源）**。
4. **⚠️ Jervis Bay Territory（傑維斯灣領地）讓六州加總對不起全澳總數（已修復，真 bug，經算術驗證）**：使用者貼的 Gemini 摘要提到「傑維斯灣領地 1 起」這個新分類，查證後不只確認屬實（ABC/WWF 等報導證實 DAFF 自 2026-09-11 Booderee 國家公園首例確診起，把這個聯邦直轄地列為獨立於 NSW 的統計類別），還用算術直接抓到本專案的真 bug：`WA 10 + SA 321 + VIC 220 + NSW 67 + QLD 2 + TAS 45 = 665`，但全澳總數是 `666`，剛好差 1，跟 Jervis Bay 那 1 起完全吻合。根因：`parse_daff_official_stats()` 的 `st_patterns` 州別擷取正則只有 WA/SA/NSW/QLD/VIC/TAS 六條，全澳總數靠另一組獨立正則抓到、有算進去，但六州明細表沒有 JBT 的比對規則，靜默漏掉。**修復**：在 `st_patterns` 新增 `("JBT", r"(\d+)\s+in\s+Jervis Bay Territory")（⚠️ 已更正：頁面實際寫 `1 in Other Territories*`，見後續章節）`；在四個各自獨立維護州別關鍵字清單的函式（`compute_stats_from_cases()`、`auto_reconcile_event_shortfalls()`、`auto_fill_state_shortfalls()`、`enforce_official_state_ceilings()`）都補上 JBT 條目，且**刻意放在 NSW 之前**、關鍵字刻意用精確的 `"Jervis Bay Territory"`/`"Booderee"` 而非裸的 `"Jervis Bay"`——因為傑維斯灣這個海灣本身橫跨 NSW 的 Shoalhaven 轄區與 JBT 兩邊，資料庫裡既有的 `EVENT-427`（2026-08-28，地名寫「新南威爾斯州傑維斯灣 (Jervis Bay / Shoalhaven)」）是真正的 NSW 案例，若用裸關鍵字比對會把這筆既有案例誤判成 JBT（已用 Python 手動驗證這筆記錄不會被新關鍵字誤抓）。前端只有 `h5n1_weekly_slides.html` 有完整八州明細清單需要補 `data-bind="jbt-events"`；`risk_assessment.html`/`_en.html`、兩份 `risk_assessment_slides*.html` 都只綁定 NSW/VIC/SA 三個錨點州，不受影響不需修改。**尚未在真實環境驗證**（沒有觸發真正的 DAFF 即時抓取來確認 regex 真的抓得到「in Jervis Bay Territory」這行文字，目前只確認語法、關鍵字比對邏輯、既有記錄不會被誤判）。

## 2026-09-17：ALA 前端綁定補完、Movebank 排序修正真實環境驗證、Movebank 新增靜默失敗診斷

使用者把整個 repo 下載到本機 Windows 資料夾後，接續處理前一輪留下的三個「等你決定」事項，本輪先做前兩項：

1. **ALA 前端綁定（`risk_assessment.html`/`_en.html`）**：查 `gh run view` 真實 log 確認 `fetch_ala_data()` 目前**仍然**在每次 GitHub Actions 執行時失敗——`biocache.ala.org.au` 對 GitHub Actions 的來源 IP 網段回傳僅 195 字元的內容，未達 `smart_fetch_url()` 的可信度門檻，四段降級鏈全滅，跟 2026-09-16 稽核當時記錄的現象完全一致，**這是 IP 層級封鎖，不是程式碼問題，本次沒有再花時間嘗試繞過**。既然抓取端仍是死的，前端綁定改採「防禦性補完」而非模仿 GBIF 做一整塊新的資料源展示區：
   - `fetch_ala_data()` 改為無論成功或失敗都會寫出 `ala_bird_data.json` 與 `assets/js/ala_bird_data.js`（`window.alaBirdDataEmbedded`），失敗時內容是 `{"available": false, "unavailable_reason": "...", "observations": []}` 的空殼。修這個是因為原本失敗時完全不寫檔，一旦幫它接上 `<script src="assets/js/ala_bird_data.js">`，這支腳本在正式環境幾乎每次都會 404——現在保證檔案永遠存在，前端可以安全判斷 `available` 再決定要不要畫。
   - `risk_assessment.html`/`_en.html` 都加上這個 `<script>` 標籤，並新增 `renderAlaOnMap()`，把 ALA 觀測點畫成地圖圖層（跟既有 `renderGbifOnMap()` 同一套模式：`L.circleMarker` + `bindTooltip`），`data.available === false` 時直接 return，不畫假的「0 筆」空狀態。
   - 用本機 `python -m http.server` + Playwright 開真實 `http://localhost` 頁面（file:// 在部分瀏覽工具裡只會給靜態快照、不會真的執行 JS，踩過這個坑）驗證中英文兩版都能正確載入 `window.alaBirdDataEmbedded`（`available:false`）且 console 無錯誤。**尚未驗證的部分**：一旦 ALA 抓取真的成功過一次，`renderAlaOnMap()` 畫圖與 tooltip 排版是否正確，因為沙盒與真實環境目前都還沒有機會拿到 `available:true` 的真實資料可以實測。

2. **Movebank 第三輪排序修正——真實環境驗證結果**：拉 2026-09-17 00:19:17（run 35165871079）真實 log，確認排序權重修正確實生效：`Tracking Curlew sandpipers along the EAAF`（使用者親自在 Movebank 官網找到的 3 個 EAAF 研究之一）以 1100 分排名第一，證實「使用者驗證研究保證最高分」與「downloadable/visible_only 取聯集」兩處修正都正確把這 3 個研究送進了候選池最前面——**排序邏輯本身修對了**。但這 3 個研究目前實際下載會回傳 `<p>No data are available for download.</p>`，屬於 Movebank 資料源本身近期無回傳（study 沒有活體資料），不是程式邏輯錯誤，系統照設計安全退回範例資料（`is_live_data:false`）。
   - **順手發現的新異常**：40 分鐘後的下一次執行（01:00:20，run 35168581307）Movebank 回報「全站共 0 個 study」，跟同一天稍早的 8769 個天差地遠，且原本的程式碼在這種「請求技術上成功但解析出 0 筆」的情況完全不印任何診斷訊息，事後無法判斷是 Movebank 端暫時性異常還是回應格式真的變了。已在 `fetch_movebank_live_tracks()`（`h5n1.py` 第 2808 行附近）補上一行診斷：`studies` 解析為空時印出原始回應長度與前 200 字。**尚未驗證是否為一次性偶發**，下次排程執行後如果再次出現 0 個 study，這行新 log 才能告訴我們真正原因（例如 Movebank 帳號級 rate limit、或該端點確實偶爾回傳空 CSV）。

3. **修改前先 `git init` + 接上 GitHub remote**：使用者這次是把 repo 下載成本機一般資料夾（無 `.git`），既有的稽核方法（`git diff`/`git log` 比對）在這種狀態下用不了。已對本機資料夾執行 `git init`、`git remote add origin`、`git fetch`，並把 `HEAD` 指到追蹤 `origin/main` 的本機 `main` 分支（用 `git reset origin/main` 只動索引不動工作目錄，避免既有下載檔案被覆寫）。**教訓**：往後如果使用者說「我把檔案抓到本機資料夾」，先假設它不是 git repo，主動確認並重建 git 連線，不要預設 `git status`/`git diff` 這些指令能直接用。

**方法論教訓（本輪新增）**：修完程式碼後只要有跑過 `python h5n1.py`，即使是為了驗證語法／離線安全性，也一定要跑完就立刻 `git status` 檢查，把沙盒離線環境產生的降級資料（GBIF/eBird 用真實資料重新覆寫過的 `bird_data.json`/`index.html`/週報歸檔等）用 `git restore` 復原回遠端版本，只保留真正手動修改的檔案；不要假設「反正沒 commit 就沒事」，工作目錄裡混著降級資料本身就會讓下一個人（或下一次的自己）誤判現況。

## 2026-09-30（後續）：JBT 正則實測失敗、DAFF 官方 xlsx 接入、哺乳類卡片

同一天稍晚，使用者貼出 DAFF `latest-data` 頁面原文與官方 `H5_bird_flu_events.xlsx`，推翻並修正了上面章節的三個結論（這個環境連不到 `agriculture.gov.au`，組織政策擋掉，所有真實內容都靠使用者貼上，或讓 GitHub Actions runner 抓取後讀 Actions log）。

1. **⚠️ JBT 正則第一版根本沒命中（已修，真實環境驗證）**：頁面實際文字是 `1 in Other Territories*`，「Jervis Bay Territory (Commonwealth jurisdiction)」只是下一行註腳，所以 `in Jervis Bay Territory` 永遠比對不到，`events_by_state.JBT` 一直是 0，州別加總仍差 1。教訓：正則寫在沒看過原文的情況下就是猜測——`parse_daff_official_stats()` 現在會把含州別字樣的原文片段印進 log（`[DAFF 州別原文診斷]`）。現行正則同時接受 `Other Territories` 與 `Jervis Bay Territory`。run 36686132662 驗證：JBT=1，州別加總 668 = 全澳總數。
2. **⚠️ 「DAFF 是純野鳥統計」是錯的（已更正）**：官方逐筆 xlsx 共 668 列，含 **18 筆哺乳類**（毛皮海豹 5、澳洲海獅 3、紅狐 4、海豚 6；SA 10、VIC 8、NSW 0）。它們計入 668 總數，只是網頁的物種圖表沒畫。先前只看了網頁圖表就下結論，沒有拿到逐筆檔。教訓：**官方頁面的圖表 ≠ 官方資料全貌，有下載連結就先抓下載檔**。
3. **新增 `fetch_daff_events_xlsx()`（`h5n1.py`）**：每次排程下載 `https://www.agriculture.gov.au/sites/default/files/documents/H5_bird_flu_events.xlsx`（curl_cffi → requests），用標準庫（`zipfile` + `xml.etree`）解析，不依賴 openpyxl；寫出 `daff_events.json`（每筆含 record_id、採樣日、州、LGA、地名、俗名、學名、`is_mammal`），並與 `assets/js/cases_events.js` 對帳（log 標籤 `[DAFF xlsx 對帳]`）。真實環境驗證通過：runner 下載成功，668 筆，對帳完全一致。
   - xlsx 用 inline string（沒有 sharedStrings）；日期是 Excel 序號，**134 筆是 `#N/A`，一律存 `null`，不猜**。
   - Record id 規律：`-WB-` 野鳥、`-WM-` 野生哺乳類、`-FM-` 野外哺乳類（如紅狐）。
   - 「Other」轄區依 LGA/地名含 "jervis" 判定為 JBT，其他領地維持 Other。
   - **`cases_events.json` 尚未用 xlsx 校正**：資料庫的物種與地點多為自建節點，與官方逐筆紀錄不逐筆對應；這是刻意保留的下一步，範圍大，待卡片穩定運作幾天再評估。
4. **哺乳類卡片（`report_template.html`/`_en.html`）**：新增獨立卡片，資料來自 `assets/js/daff_mammal_events.js`（`window.daffMammalEmbedded`，由 `write_daff_mammal_js()` 產生；種子檔已 commit，避免 script 404）。**刻意不併入鳥類物種圖表、`cases_events.json` 或任何風險分數**——風險錨點仍是「NSW 商業家禽 0 確診」。資料缺失或 0 筆時卡片自動隱藏。
5. **GBIF 90 天窗口修復已驗證**：記錄從固定的 570 筆變成 414 筆，最新觀測日 2026-09-21，`fetched_at_utc` 更新。之後可用逐筆比對確認內容持續變動。

**未處理/待決定**：`Other Territories` 若日後納入 Norfolk Island 等其他領地，網頁正則會把它們全算成 JBT（xlsx 路徑已用地名區分，網頁路徑沒有）；Crested Tern 網頁統計 498→500 是 DAFF 圖表自身變動，未追查。

## 2026-10-01：週趨勢圖改用官方逐筆檔

- 首頁舊週曲線來自 `cases_events.json`，與官方採樣週不一致（9 月 W1 假高峰約 170 vs 官方每週最高 91）；已改為優先用 `daff_weekly.js`，並新增 NSW 週趨勢卡片。
- **判讀陷阱**：官方檔最近兩週的數字事後會被補增（9/29 檔 → 10/1 檔，採樣日 9/24–9/28 多 8 筆），「最近幾週變少」大多是登記延遲，不能直接當疫情趨緩；DAFF 8/12 起不再對已知疫區逐隻檢測，數字是下限而非真實發生量，但兩者無法用現有資料分離。Gemini 曾稱 668→676 全是新疫區/新物種，實際 8 筆中 6 筆是大鳳頭燕鷗、1 筆紅狐，不支持該說法。
- 驗證限制：沙盒連不到 Chart.js/Leaflet CDN，只用替身驗證資料，沒有目視過實際圖形。

## 2026-10-01（後續）：全頁面稽核結果

1. **⚠️ 我上一輪的 JBT 補點會無限增生**：`auto_reconcile_event_shortfalls()`／`auto_fill_state_shortfalls()` 的補點地名是 `f"{st} 官方最新通報區域"`，JBT 補點變成「JBT 官方最新通報區域」，不含 JBT 的比對關鍵字，下次又判定 JBT 少一筆再補，資料庫累積到 683 筆。已把補點地名改為含 "Jervis Bay Territory" 並清掉重複。**教訓：新增州別/地區時，要確認「自動補點產生的地名」也能被同一份關鍵字比對命中，否則補點機制會無限增生。** 稽核時要比對 `cases_events.json` 的 Confirmed 筆數是否等於官方總數。
2. **首頁物種圖改用官方逐筆檔**：網頁爬到的 `species_counts`（Power BI 圖表文字）總和不等於總數（682 vs 676），分類口徑也與逐筆檔不同；現由 `daff_weekly.js` 的 `species_birds`（鳥類 8 類）供應，哺乳類另計。
3. **疫情週報簡報的 `slideEpiChart` 一直顯示寫死的示範資料**（讀 `window.H5N1_EVENTS`，該檔案從未定義）；已改用官方週資料。簡報中的「上週 X 起」對照改為「最近完整一週」，由 `syncWeeklySlideWeekly()` 填入。
4. **風險評估頁的「流行病學推演」線是手寫數字**（全澳 10 月 640、NSW 10 月 35），已被實際數據超越（676、68），顯示會讓人誤以為情況好轉；現在若推演值低於實際就自動隱藏並在圖例說明。**重新校準是人工決策**，不是程式 bug。
5. **NSW 觀察指標看板**：每週新增、猛禽/陸鳥事件、中西部（Blayney 周邊）事件，由 `write_daff_weekly_js()` 的 `nsw_watch` 計算。只顯示數據，門檻值未訂定。
6. 其他：`nsw_cases_map.html` 由 `generate_nsw_map.py` 另外產生、未被任何頁面連結，停在 9/16，未處理。

## 2026-10-08：與 Gemini 週報交叉比對

- 數字（690／各州）與官方逐筆檔一致；排程自動更新有效。**Gemini 可用來交叉確認數字，政策與原因類敘述要保留**（它曾稱 668→676 全是新疫區/新物種，與資料不符）。未驗證、未採用：NSW 小藍企鵝疫苗、聯邦「過渡管理」、「海外變異株突破疫苗」。
- **首頁「各州圈養令」等 4 張政策卡片是寫死在 `report_template*.html` 的文字**，會悄悄過期（維州寫延長至 9/18，Gemini 稱 10/16）。現已加 `data-asof` 並由 `daff_weekly_charts.js` 的 `markAsOf()` 在超過 14 天時顯示 ⚠️；`h5n1.py` 抓維州／新州頁時會印 `[VIC/NSW 政策原文診斷]` 供人工核對。**更新卡片文字時要同步改 `data-asof` 日期**。
- **維州圈養令已於 2026-10-08 用官方原文更新**（Agriculture Victoria「control order – requirement to prevent poultry contact with wild birds」：南部 LGA 含大墨爾本、50+ 隻、再延長 28 天至少至 2026-10-16）。Gemini 說的 10/16 正確。卡片內 `data-asof` 現在是每個子段落各自一個日期（維州 2026-10-08、新州 2026-09-16 未核對）。**維州主頁只有連結標題，圈養令日期在專屬子頁 `.../about-h5-bird-flu/control-order-housing-requirement`**；`log_policy_page_diagnostics()` 會把該頁文字印進 log，下次到期（10/16）前可用它核對。
- DAFF 報告政策原文已放在週曲線圖說明下方（英文原文＋中文意譯，中文為本站翻譯）。

## 開發規範

- **交接只覆寫根目錄 `HANDOFF.md`**（唯一現況檔），不新增 `HANDOFF_日期.md`；完成的待辦從 HANDOFF.md 刪掉，根因與驗證寫進 `CHANGELOG.md`／`CLAUDE.md` 對應日期章節。新視窗開場只讀 `CLAUDE.md` 與 `HANDOFF.md`。
- **溝通偏好（摘自使用者的全域 CLAUDE.md，另有全域設定時以全域為準）**：用白話解釋；多項進度用表格；任何任務回報大約完成百分比；流程與架構優先用 code block 畫文字圖；需要使用者決定時一律用 `AskUserQuestion` 選項卡片（選項 description 要寫清楚後果與建議，建議選項放第一個並標「（建議）」）；每次回覆結尾明講「有沒有需要使用者回答的事」。
- CDN 白名單只能用 `cdnjs.cloudflare.com`，不可用 `cdn.jsdelivr.net` / `unpkg.com`（企業資安政策，見 AGENT.md）。
- 中英文四組檔案（`index`/`index_en`、`risk_assessment`/`risk_assessment_en`、`risk_assessment_slides`/`risk_assessment_slides_en`）必須維持同步；改一邊時記得另一邊——這次稽核發現的好幾個 bug 都是「中文版修過、英文版沒同步跟著改」（例如 NSW 事件數中文版寫 22、英文版某幾處寫的是完全不同的 17 或 456）。
- 改完 `h5n1.py` 或模板後，用 `python h5n1.py` 重新編譯，確認 console 印出「網頁自動編譯成功！」。在沒有 `EBIRD_API_KEY`/`MOVEBANK_USER`/網路權限的沙盒環境跑這支程式是安全的（每個抓取步驟都有 try/except 與離線 fallback），但跑完記得檢查 `git diff`，不要把沙盒才會出現的降級資料（例如網路不通導致 GBIF 寫出 0 筆記錄）誤 commit 回去。
- 需要稽核頁面數字或候鳥資料時，先用 `h5n1-data-audit` skill（`.claude/skills/h5n1-data-audit/SKILL.md`）。


## 文件管理表（改版時各文件何時更新）

| 文件 | 用途 | 更新時機與規則 |
|---|---|---|
| `HANDOFF.md` | 唯一現況檔：待辦、千萬別做、環境坑、驗證指令 | 每次交接**覆寫**；完成的待辦刪掉；不確定做完沒的標「未確認」 |
| `CHANGELOG.md` | 版本史：改了什麼、為什麼、驗證結果 | 每次改版**新版放最上**，只增不減 |
| `walkthrough.md` | 開發敘事：經過、取捨、踩坑、方法論教訓 | 新的放最上，**不刪舊段** |
| `task.md` | 已完成紀錄（現況與待辦在 `HANDOFF.md`） | 完成後補一段，不放待辦 |
| `CLAUDE.md` | 規則、資料陷阱、各日期稽核結論 | 發現新陷阱或更正舊結論時加一節；被推翻的結論用刪除線標註，不直接抹掉 |
| `README.md` | 一頁簡介與檔案表 | 新增檔案或改版本號時 |
| `AGENT.md`／`SOP.md` | 最高指導原則／發布 SOP | 原則或流程變動時 |

- **改版前**：先在 `HANDOFF.md` 寫要做什麼，使用者點頭再動手；範圍模糊先問。
- **外科手術式修改**：只改使用者列出的項目，改完做差異比對（行數、掉了什麼），不整份重寫。
- **舊內容不覆蓋**：政策等人工維護資料更新時，在註記寫明舊狀態與查核日；歷史文件只增不減。
- **沒實測就說沒實測**：預設參數與推估值不是驗證結果。

## 檔案速查

| 檔案 | 角色 |
|---|---|
| `h5n1.py` | 抓取 + 編譯引擎，唯一會寫 JSON 資料檔、`index*.html` 與 `assets/js/cases_events.js` 的程式 |
| `report_template.html`/`_en.html` | `index.html`/`_en.html` 的原始模板（含 placeholder） |
| `risk_assessment.html`/`_en.html` | 風險模型頁，事件數字已動態化（讀 `cases_events.js`），候鳥數字/敘述文字仍多為靜態 |
| `cases_events.json` | 事件制病例資料庫（唯一 ground truth） |
| `assets/js/cases_events.js` | `cases_events.json`/`official_stats` 的免 CORS 打包版本（2026-09-16 新增），`risk_assessment.html` 靠這個檔案動態校正 |
| `bird_data.json` / `gbif_bird_data.json` / `movebank_tracks.json` | 三個候鳥數據源；eBird 已於 2026-09-16 補上 `EBIRD_API_KEY` 並驗證自動更新；GBIF 正常每日更新；Movebank 已串接真實 API + 授權自動同意流程，但目前排到的 study 均無近期活體航跡，故仍以標示清楚的範例資料 (`is_live_data:false`) 兜底 |
| `daff_events.json` | DAFF 官方逐筆事件 xlsx 的解析結果（668 筆，含 `is_mammal`），每次排程由 `fetch_daff_events_xlsx()` 更新；比網頁圖表更完整的官方來源 |
| `assets/js/daff_mammal_events.js` | 哺乳類事件摘要（`window.daffMammalEmbedded`），供首頁哺乳類卡片讀取 |
| `assets/js/daff_weekly.js` / `daff_weekly_charts.js` | 官方逐筆檔依採樣週彙整的資料與共用圖表腳本（2026-10-01 新增），驅動首頁全澳週曲線與 NSW 週趨勢圖；最近兩週登記延遲，不可解讀為趨緩 |
| `assets/js/*.js` | 上述 JSON 的免 CORS 打包版本，供 `file://` 離線開啟 |
| `h5n1_weekly_slides.html` | 疫情週報 16:9 簡報，`sync_weekly_slides()` 只改封面日期區間；事件數字 2026-09-16 已接上 `cases_events.js`（`data-bind` 屬性 + `syncWeeklySlideCaseEvents()`），週間比較敘述文字（「上週 X 起」）仍人工維護 |
| `risk_assessment_slides.html`/`_en.html` | 風險評估模型週報 16:9 簡報，`sync_risk_assessment_weekly()` 只改封面日期區間；KPI 卡片與時間軸圖表當前點 2026-09-16 已接上 `cases_events.js`（`data-bind="nsw-events"` + 修正 `Array.isArray` 誤判） |

## 2026-10-08（後續）：NSW 官方頁 Power BI 對帳

- NSW 官方 bird-flu 頁（`www.nsw.gov.au/regional-and-primary-industries/biosecurity/bird-flu`）內嵌公開 Power BI 報表（資料集 `HPAI_LGA_Public`，iframe 標題「HPAI LGA map」），沙盒連不到該網域，改由 Actions runner 用 Playwright 攔截 `querydata` 取得（探針 run 37753386039 驗證）。實測 NSW 70 起（頁面文字同為 70），DAFF xlsx 當時 68 起，差 2 起（Bega Valley、Lake Macquarie），判斷是 DAFF 登記落後，未逐筆核對。
- 已新增 `log_nsw_powerbi_reconciliation()`（`h5n1.py`）：**只印 log、不寫檔、不改任何統計**，標籤 `[NSW PowerBI 對帳]`，印各 LGA 事件數、Power BI 加總、頁面文字數字、與 `daff_events.json` NSW 的差距。**尚未在排程環境驗證**，下次排程後讀 log 確認。
- Power BI 回應是壓縮格式（`R` 位元遮罩＝沿用上一列、`Ø`＝空值），解碼邏輯已用探針 log 的真實 payload 手動驗證。
- 「4 起無 LGA」是 NSW 端未歸 LGA，與 DAFF 的對應關係是推算，未驗證。是否把 NSW 當 NSW 權威來源是人工決策，尚未做。

## 2026-10-14：PR #8 合併、Movebank 範例航跡標示

- PR #8（`log_nsw_powerbi_reconciliation()`）已合併，下次排程起會印 `[NSW PowerBI 對帳]`，**尚未讀過真實排程的輸出**。
- 風險分數的候鳥項只用 eBird（`totalLiveBirds`/`nswLiveObs`），**Movebank 與 ALA 都不參與風險分數**。ALA 是 GBIF 澳洲節點，GBIF 已涵蓋大部分澳洲紀錄，ALA 抓不到影響有限。
- Movebank 目前是範例航跡（`is_live_data:false`，日期凍在 8/1–9/8）。地圖上的航跡 tooltip 原本寫「實測航跡」，會誤導；已改為 `is_live_data` 為 false 時顯示「⚠️ 範例航跡（非即時）」（`risk_assessment*.html`、`report_template*.html`）。真正取得即時資料需要 Movebank study 擁有者授權，是使用者端的行動。

## 2026-10-15：ALA 恢復可用（更正先前「IP 層級封鎖」的結論）

- **先前結論有誤**：2026-09-16/17 記錄「ALA 擋的是 GitHub Actions 來源 IP」是推測，當時 log 沒印狀態碼。2026-10-14 在 runner 上跑探針證實：被擋（403, awselb）的只有 `biocache.ala.org.au` 與 `biocache-ws.ala.org.au` 這兩個**主機名**；官方 API 閘道 `https://api.ala.org.au/occurrences/occurrences/search` 回傳同一份 biocache 資料，一般 requests 與 curl_cffi 皆 200，不需代理。
- `fetch_ala_data()` 已改用該閘道，`pageSize` 由 150 改為 **100**：閘道單次上限約 100~125 筆（125、150 回 503）；`startIndex` 分頁有效且不重複，必要時可分頁取更多。
- `smart_fetch_url()` 的 curl_cffi 段現在在回應不被採信時會印 `status=` 與字元數（`[curl_cffi 擬真未採信]`），先前是靜默失敗。
- 驗證（run 38667328579）：`available=True`、100 筆（NSW 33、QLD 35、VIC 23、SA 6、WA 2、TAS 1）。座標、日期、州別、來源齊全；樣本全為 iNaturalist 公民科學紀錄，`individualCount` 皆為空（程式預設為 1），因此只適合當點位圖層，**不可當數量指標**。
- 同日 18:54–19:20 UTC 曾遇 ALA 後端 Solr 叢集故障（`No live SolrServers available`，HTTP 500，連 Worker 也一樣），是 ALA 端暫時性問題，隔日恢復。遇到 500 先判斷是否上游故障，不要以為是我們被擋。
- **尚未驗證**：前端 `renderAlaOnMap()` 圖層過去從未用 `available:true` 的真實資料畫過，合併後下次排程才會第一次出現，需目視檢查圖層與 tooltip。

## 2026-11-18：濱鳥每週觀測數、抽驗強度稽核

- **新增 `fetch_shorebird_weekly()`**（`h5n1.py`）→ `shorebird_weekly.json`／`assets/js/shorebird_weekly.js`，首頁新卡片（`shorebird-weekly-card`，由 `shorebird_weekly_charts.js` 繪製，中英文同步）。用計數查詢（GBIF `limit=0` 的 `count`、ALA `pageSize=1` 的 `totalRecords`）按週一起算彙整 19 種遷徙濱鳥，並對照 52／104 週前的同一週與「佔全鳥類紀錄比例」（扣觀察力道）。**計的是登錄紀錄數，不是入境隻數**；不參與任何風險分數。
- **防呆**：每個來源先做「OR 語意自我檢查」（A、B、A+B 三次查詢，不吻合就改逐物種加總）；ALA 物種欄位預設 `species`，全 0 時改 `scientificName` 重試，仍全 0 視為無效、不輸出假的 0；全部失敗寫 `available:false` 空殼，前端卡片保持隱藏。
- **尚未在真實環境驗證**：沙盒連不到 GBIF／ALA（代理回 403），只用假回應與假 Chart 驗證邏輯與前端。第一次排程後必讀 log 的 `[濱鳥週觀測數 ...]`：確認 OR 檢查結果（multi／per_species）、ALA 用哪個欄位、各週是否取得。ALA 的 `eventDate` 範圍 fq 語法也是未實測的猜測。
- **登錄延遲**：最近 3 週標淡色是「假設」未實測。`snapshots` 保留 30 天每日快照，累積 6 天後前端自動顯示「實測登錄延遲」（同一週數字之後又被補登多少）。
- **⚠️ 「陰性排除 2,450」「熱線通報 36,800」不是即時數字**：這兩個是 `parse_daff_official_stats()` 的寫死備援值，正則沒命中時靜默沿用。陰性自 9/16 起從未變動；熱線在 10/30 14:43 前隨官網上升（70,877），之後固定為備援值。已加 `negative_events_live`／`hotline_reports_live` 旗標（預設 False，正則真的命中才改 True；隨 `official_stats`／`cases_events.js` 一起輸出）與 `[DAFF 陰性/熱線 原文診斷]` log，**並且網頁已改**：旗標為 False 時，首頁橫幅／KPI／摘要（中英文）與 `h5n1_weekly_slides.html` 一律顯示「官網未提供」，不再秀備援值；官網解析恢復後自動變回數字。舊版沒有旗標的資料視為即時（`=== false` 才隱藏）。下次排程後讀 log 才知道 DAFF 頁面是否還有這兩個字樣。
- **⚠️ 2026-11-18 首次真實執行後的修正（口徑改為僅 iNaturalist）**：run 44263290303 證實 GBIF／ALA 計數查詢與 OR 自我檢查都能正常運作（multi 模式、21/21 週、0 失敗），但今年每週只有去年同週的約 5%（GBIF 今年 ~100–200 筆／去年 ~2,500–3,000 筆）。原因是 eBird、BirdData 等大型資料集匯入 GBIF／ALA 要晚很久，去年同週已含它們、今年還沒有（ALA 去年 9/1 那週還從 1,778 筆掉到 169 筆，是資料集匯入中斷）；**這是登錄延遲，不是候鳥減少，原本「全資料集」的去年對照是無效的**。已改成只算 iNaturalist（GBIF 用 `institutionCode=iNaturalist`、ALA 用 `dataResourceName:"iNaturalist Australia"` fq），舊口徑快照丟棄（快照以 `series:"inat"` 標記）。ALA 資料集欄位名未實測，程式會依序嘗試 `dataResourceName`／`data_resource` 與 `species`／`scientificName` 組合，全失敗就排除該來源。**教訓：跨年比較「登錄紀錄數」前，必須先確認各年資料集組成一致。**
- **DAFF 頁面已不顯示陰性／熱線數字**：同次 log 證實頁面只剩這兩個詞的「定義」段落（Positive event／Hotline report），沒有對應的累計數字，正則因此不命中；網頁因此改顯示「官網未提供」是正確的。
- **抽驗強度稽核結論**（資料來自 git 歷史，需完整歷史：`git fetch --unshallow`）：① 官方逐筆檔 106 個版本中沒有任何紀錄被移除，採樣日被改動僅 8 筆，無事後刪改跡象；② 登錄延遲穩定，中位約 6–7 天（p90 7–11 天），沒有拉長；③ 無採樣日紀錄固定約 133 筆；④ 每週「首次出現的 LGA」由 8 月的 15–25 個降到 10 月後每週 1–2 個，這個指標不受 8/12「已知疫區不再逐隻檢測」影響，但仍無法分離「真的趨緩」與「抽驗減少」。**抽驗強度本身目前沒有任何可靠數據。**

## 2026-11-24：NSW 對帳修正、已知地區活動指標、iNaturalist 死亡標註實測、上線盤點

- **盤點**：PR #1–#13 全部已合併，沒有開著的 PR。`claude/busy-mayer-kjutjz`／`ecstatic-cannon-rpd5yx`／`gifted-cannon-ng7gew` 的內容都已在 `main`（補齊 `git fetch --unshallow` 後 `git rev-list --count origin/main..origin/<branch>` 為 0）；`claude/gifted-davinci-5zwh1e` 只剩一個已用完的 NSW Power BI 探針 commit，刻意不合併。**教訓：淺層複製（shallow clone）下 `rev-list` 的「領先 main 幾個 commit」不可信，要先 unshallow。**
- **NSW Power BI 對帳修正（⚠️ 11/24 兩次修正，第一次只修對一半）**：報表改版後，各 LGA 查詢的欄位組合是 `['Event.LGA', 'Min(Event.ReportDate)', 'CountNonNull(Event.EventIDValue)']`（11/24 手動排程 run 416 的 log 證實），事件數在**第三欄**。舊版假設事件數固定在第二欄，改版後把毫秒時間戳當事件數加總，log 印出 5e13 之類荒謬數字（只印 log，頁面數字未受影響，頁面文字 NSW 86＝DAFF 逐筆檔 86）。第一次修正（PR #14）只看第二欄名稱，結果仍認不出事件數欄，而且**把 `Min(…ReportDate)`（各 LGA 的「首次」通報日）誤標成「最新通報日」**。現已改為依每一欄的名稱逐欄對應：`CountNonNull`＝事件數、`Min(…ReportDate)`＝**首次通報日**（log 標籤 `[NSW PowerBI 首次通報日]`）、`Max(…ReportDate)`＝最新通報日（頁面目前**沒有**這個查詢，有才印）。**所以 Power BI 並不提供各 LGA 的最新通報日**；NSW 看板的「最近一次採樣日」來自 DAFF 逐筆檔（`nsw_lga_last`），那個是對的。首次通報日可用來交叉核對各 LGA「何時首次失守」。**尚未在排程環境驗證**，下次排程後讀 log。**教訓：攔截第三方內嵌報表的 querydata 要逐欄用名稱對應，不能假設欄位數量、順序，也不能只看第一或第二欄；標籤要依欄位名稱（Min／Max）決定，不要憑印象命名。**
- **NSW 看板新增「已知地區活動」**（`write_daff_weekly_js()` → `nsw_watch.known_lga_28d`、`nsw_lga_last`；`risk_assessment*.html` 顯示）：已知 LGA（28 天前就有紀錄）近 28 天 vs 前 28 天的新增筆數，與 NSW 各 LGA 最近一次採樣日。11/24 資料：NSW 已知 23 個 LGA、近 28 天 6 起／前 28 天 8 起；全澳 121 個、13 起／44 起。**只呈現數據；抽驗強度沒有可靠數據（見 2026-11-18 稽核），下降不可解讀為趨緩。**用真實 `daff_events.json` 測過資料計算與前端渲染（stub DOM），未目視頁面。
- **「官方只公布新地區」的實測**（Gemini 論點）：近 6 週新增紀錄中，全澳只有 20%（7/35）是首見 LGA、63% 是首見「LGA×物種」；NSW 40%（6/15）與 87%（13/15）。即新增多半是「已知地區的新物種」而非新地區。官方仍會登記部分已知地區的重複通報（Bega Valley、Eurobodalla 各累計 16 筆）。
- **iNaturalist「死亡」標註可用於篩選**（GitHub runner 實測）：`controlled_terms` 的「Alive or Dead」term id 17，值 Dead＝19；`/v1/observations?term_id=17&term_value_id=19&per_page=0` 可取總數。NSW 全鳥類死亡占比近 28 天 0.61%／前 28 天 0.50%／去年同期 0.57%，樣本多為常見陸鳥（撞玻璃、路殺），無訊號。拆到類群：**NSW 海岸海鳥近 28 天（10/27–11/24）944 筆觀測中 20 筆死亡（2.12%），去年同期 796 筆中 2 筆（0.25%）；前一窗 10 筆 vs 去年 6 筆**；猛禽無明顯變化（0.96% vs 1.25%）。近 28 天死亡樣本幾乎都是短尾水薙鳥（Short-tailed Shearwater），多數為 `needs_id`。**尚未接入任何頁面或風險分數，原因：20 對 2 的小樣本、短尾水薙鳥本身每年 11 月會在海灘死亡（餓死／體力耗盡，不一定是 H5N1）、媒體報導會讓人更常拍死鳥並標註；單看這個數字無法分辨原因。**若日後接入，只能當「資料看板」而非警示，並需同時顯示樣本數。
- **維州圈養令**：官方專屬頁 11/18 起回「Page not found」，卡片已由另一個聊天室改為「狀態待官方確認」（PR #11）；11/24 排程 log 同樣 404，沒有新的官方原文，需要使用者貼公告或新連結才能更新。
- ALA（`api.ala.org.au`）持續成功；NSW 與 DAFF 逐筆檔 NSW 皆為 86 起。

## 2026-11-25：兩個網站的分工檢視與調整

使用者觀察到近期新增項目（候鳥、哺乳類、週曲線）多半放在疫情站而非風險評估站，要求檢視分工是否恰當。結論：**事實層放疫情站、判讀層放風險站的大方向合理**（風險站＝5 維度評分：政策隔離、候鳥季節、向量媒介、病毒株學、NSW 野鳥疫情；疫情站＝每日編譯的事實）。新功能偏向疫情站的**流程原因**：疫情站有模板＋自動編譯，風險站是手改 HTML（中英文各一份）。調整分四個 PR 進行：

- **PR #16（已合併）**：風險站兩處過期敘述（維州「延長至 9/18」、候鳥維度「eBird 129 筆＋Movebank 6 條跨洋航線」）改為與現況一致；首頁模板的地圖／明細表標題與按鈕的**靜態備援文字**移除寫死的 484／186。**更正：這些標題載入後本來就會被 JS 以即時總數覆蓋，使用者看到的數字原本是對的，只是原始碼／JS 失敗時會顯示舊數字。**
- **各州圈養令改為共用資料（本 PR）**：新增 `assets/js/policy_status.js`（`window.policyStatusEmbedded` ＋ `window.PolicyStatus`），VIC／NSW 的標題、內文、備註、`asof` 都放這裡，**首頁政策卡與風險站共用**，之後更新政策只改這個檔案，不要再改各頁面的寫死文字。首頁原靜態文字保留為備援（JS 失敗時顯示），渲染結果已用程式逐字比對與原文一致；風險站在「政策隔離」控制項下新增精簡現況（含過期警示），**僅供對照，不改變下拉選單的分數**。這是人工維護的資料檔，`h5n1.py` 不會覆寫。`asof` ＝官方原文最後取得日（VIC 維持 2026-10-08 以保留過期警示，NSW 2026-09-16 尚未重新核對）。
- **濱鳥每週觀測數同步放到風險站（PR #18）**：風險站「候鳥季節」相關區塊（候鳥地圖之後、NSW 看板之前）新增同一張卡片，**直接重用**首頁的 `assets/js/shorebird_weekly.js`（資料）與 `shorebird_weekly_charts.js`（繪圖，依元素 id 自動繪製），風險站只放卡片外殼，中英文同步。卡片明寫「領先指標、**不參與分數計算**」，並連回首頁看完整方法。理由：AGENT.md 把野鳥數據定位為領先指標（預測擴散），屬於風險判讀；先前只放首頁。用真實 `shorebird_weekly.js` 與替身 DOM／Chart 驗證卡片會顯示、建立 2 張圖；**沒有目視過實際圖形**。
- **根目錄雜物整理（PR #19）**：移除 21 張已被 `.gitignore`（`*.png`）排除卻仍留在版控的截圖，與 3 個 8 月的暫存檔（`scratch_*`），合計約 18 MB；`.gitignore` 補上 `scratch_*`。移除前逐一確認沒有程式、工作流程或文件引用。**刻意保留**：`live_page.html`／`live_page_en.html`／`live_page_utf8.html`（排程 `cp` 與 `h5n1.py` 備援路徑都在用）、`cases.json`（`h5n1.py` 備援）、`species_cache.json`（`h5n1.py` 快取）。
- **評估後刻意不做的整理**：①「4 大候鳥數據源判讀指引」是兩頁各自的說明彈窗（`#telemetryGuideModal`，各約 7.7 KB），去重得改成跨頁開彈窗，風險大於收益，且兩頁各自完整便於離線開啟；② 風險站 NSW 看板的「每週新增」是 4 週小數字，與首頁完整圖表形式不同，不算有害重複；③ 首頁「歷史凍結區」（236 隻、64 筆舊病歷）想摺疊，但該區含 Leaflet 地圖與 Chart.js 圖，放進預設隱藏的容器會讓尺寸計算出錯，沙盒無法目視驗證，因此未動。

## 2026-11-26：維州家禽圈養令已結束（官方原文證實）

- 使用者貼 Gemini 的說法（圈養令 2026-10-16 解除）後，**不直接採用**，改用 GitHub runner 的唯讀探針讀官方頁面（沙盒連不到 `agriculture.vic.gov.au`）。**官方原文證實**：維州農業局新聞稿 *Biosecurity remains essential as temporary poultry confinement requirement ends*（日期 2026-10-16）寫明大墨爾本及指定沿海與鄰近地區（50 隻以上家禽）的臨時要求「ending on 16 October 2026」；理由是預報夏季氣溫高於平均加上動物福利考量；首席獸醫官仍強烈鼓勵業者持續隔離家禽與野鳥，並保留依《1994 年牲畜疾病控制法》再發布管制令的權限；同稿說澳洲尚無家禽或牲畜 H5 檢出、野生動物仍在全州檢出。9/18 新聞稿證實「extended for another 28 days from 19 September 2026」。維州 H5 主頁（`…/poultry-diseases/H5N1-avian-influenza-H5-bird-flu`）目前列出的管制令只剩野生動物屍體處理兩項，**不含家禽圈養**。
- **未能驗證**（寫進頁面前已排除）：Gemini 說的「8 月 7 日開始」「兩度各延長 28 天」「公報命令名稱 Avian Influenza Control Area Order 2026」。公報 PDF（`GG2026S434.pdf`）下載成功但 runner 沒有 `pdftotext`，未能抽出文字。
- 已更新 `assets/js/policy_status.js` 的 VIC 項目（中英文、`asof`＝2026-11-26 官方原文讀取日），首頁政策卡與風險站同步；首頁模板備援文字與風險站「政策隔離」旁的靜態敘述一併更新。頁面註明**這是防護放寬、不是疫情緩解**（官方同稿說野生動物檢出持續）。**不改變任何風險分數**；風險站「政策隔離」下拉選單的預設值（NSW 自願性宣導）本來就以 NSW 為準，未動。
- **日後若維州重新實施**：維州 H5 主頁的「Requirements and authorisations」會出現新的家禽管制令，排程的 `[VIC 政策原文診斷]` log 會印出含 control order 的段落（原本就有，不需改程式），讀 log 即可發現。
- ~~**NSW 那一項（`asof` 2026-09-16）仍未用官方原文核對。**~~ **（已於 2026-11-26 更新，見下節）**

## 2026-11-26（後續）：NSW 圈養建議核對、維州「50 隻」出處更正（PR #21）

- **NSW 官方現況**：NSW DPIRD 產業通報（2026-10-27，作者 Joanna Blunden，發布於 extensionaus.com.au/smallscalepoultry，使用者貼上原文）寫明「NSW Chief Veterinary Officer is extending voluntary housing recommendations for a further 28 days, until the 28 November 2026, due to the continued detections in wild birds」，會持續檢討、風險改變時可能修訂。這是**自願性建議，不是強制命令**。`policy_status.js` 的 NSW 項目已更新（`asof` 2026-11-26）。
- **來源層級要寫清楚**：同一天使用者貼的 Gemini 摘要（含 8/7→9/5、10 月底再延 28 天的歷程）**只有 11/28 這個日期被原文證實**，歷程細節未採用。nsw.gov.au 的「家禽業者頁」原文（2026-11-26 貼上）**完全不含**圈養建議或其日期，只有生物安保措施與一份「圈養令準備」PDF 連結（只代表在準備，不代表已發布）；所以頁面註記明寫來源是 DPIRD 通報、不是 nsw.gov.au 主頁。
- **⚠️ NSW 建議 2026-11-28 到期**：官方可能續延、調整或失效，我們尚無 11/28 之後的公告。`asof` 超過 14 天首頁會自動顯示 ⚠️，但到期當天就可能已過期，需要人工貼新公告更新（NSW 主頁或下一期 DPIRD 產業通報）。
- **維州「50 隻以上」出處更正**：先前把這個數字寫在 10/16 新聞稿名下，但 10/16 稿只寫 "metropolitan Melbourne and specified coastal and adjacent areas"。使用者貼 8/21 新聞稿後證實數字是真的，但屬於**圈養令生效期間**的門檻：「Poultry owners with 50 or more birds in coastal and southern shires are required to confine their birds」（當時延長至少 28 天，其他地區僅建議，ACCC 放養標示不執法期最長 90 天）。已改為內文不提 50 隻，註記另句標明 8/21 稿。**教訓：同一段文字混用兩份新聞稿的內容時，每個事實都要標對來源與日期。**
- 這輪仍未目視頁面，只驗證檔案內容與備援文字和 `PolicyStatus.full()` 輸出逐字一致（四個區塊）。

## 2026-11-26（後續）：沙盒網路白名單實測（哪些讀得到、哪些被擋）

使用者在環境設定把下列網域加入白名單後，用 `curl`（一般 User-Agent）實測：

- **讀得到**：`extensionaus.com.au`（NSW DPIRD 產業通報，如 `/smallscalepoultry/h5-bird-flu-industry-update-27-october/`，內容與使用者貼的一致）；`www.nsw.gov.au` 禽流感主頁（HTTP 200，但公告多為載入後由腳本寫入，靜態內容**不含**圈養建議或 11/28，不能用來核對）。
- **讀不到（不是白名單問題）**：`www.dpird.nsw.gov.au` 與 `agriculture.vic.gov.au` 回 HTTP 403，內容是 Cloudflare 的「Just a moment...」驗證頁，是網站自己的機器人防護；這兩個站過去只有 GitHub runner（curl_cffi／Playwright）讀得到。**之後看到 403 先看回應內文是不是 Cloudflare 驗證頁，不要先假設是白名單沒設好。**
- 「允許套件管理工具」未勾選：本專案的抓取與編譯在 GitHub runner 跑，沙盒用不到。
- **NSW 圈養建議到期檢查**：建議 2026-11-28 到期，已排 11/29 提醒；沙盒可直接讀 extensionaus 的新一期通報，不必等使用者貼。維州與 DPIRD 新聞稿原文仍需使用者貼上或讓 runner 讀取。

## 2026-12-10：排程 log 驗證、NSW 官方儀表板 LGA 變化、QLD 網址與 Gemini 冷卻

- **log 驗證通過（run 48425518436，12/9）**：`[NSW PowerBI 對帳]` Power BI 加總 88＝頁面文字 88＝DAFF xlsx 88，差距 0；`[NSW PowerBI 首次通報日]` 欄位對應正確（Mid-Coast 6/28 最早）；`[濱鳥週觀測數]` GBIF／ALA 皆 multi 模式、今年 24/24 週取得（GBIF 有 1 次連線逾時，不影響）；ALA 100 筆；`daff_events.json` 760＝`cases_events.json` Confirmed 760。
- **⚠️ 新發現：NSW 官方儀表板「無 LGA」由 10 月的 4 起增為 36 起**（88 起中）。同時 Power BI 的 Bega Valley 14、Eurobodalla 9，而 DAFF 逐筆檔仍是各 16；總數一致。推測 NSW 端把部分事件不再歸 LGA（原因未知，未驗證）。**因此各 LGA 的新增／已知地區判讀以 DAFF 逐筆檔為準，不要用 Power BI 的 LGA 數。** DAFF 逐筆檔 NSW 88 起中，Central West（Blayney 周邊）LGA 沒有紀錄。
- **Gemini 週報文字生成 12/9 連續 429 全滅**（Vision 讀數字同次成功）。備援清單本來就是同一模型兩次，已加「與主力同名時先冷卻 30 秒」；仍不猜新模型名。
- **QLD 來源網址 404（舊網址已搬家）**：改為 `…/agriculture/alerts/avian-influenza/current-situation`（搜尋結果所得，沙盒連不到，**未實測**）。該頁稱 QLD 自 2026-08-25 無新檢出。頁尾與文案中的兩個 QLD 連結仍是舊網址，未改（待確認新網址可用）。

