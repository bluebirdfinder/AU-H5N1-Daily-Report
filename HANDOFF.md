# HANDOFF.md — 唯一現況檔（交接只覆寫這份；最後更新 2026-12-10）

新視窗開場只讀：`CLAUDE.md`（規則與資料陷阱）＋本檔。已完成的紀錄在 `task.md`／`CHANGELOG.md`／`walkthrough.md`，不在這裡。

## 開工前檢查
```
git fetch origin main → 確認在最新 main（排程每天 2 次會自動 commit，常比你的分支新）
gh api 讀 PR／Actions（GitHub MCP 已停用；GraphQL 與 gh pr 不可用）
CLAUDE.md 最後幾節 → 看上次做到哪
```

## 系統地圖
```
h5n1.py（抓取＋編譯）──每天 2 次 auto_update.yml──▶ index*.html、assets/js/*.js、*.json
report_template*.html ──compile──▶ index*.html（首頁，自動）
risk_assessment*.html（風險站，手改＋讀 assets/js/*.js 動態校正）
assets/js/policy_status.js ＝ 首頁政策卡與風險站共用的政策資料（人工維護，h5n1.py 不覆寫）
```

## 待辦
### 等使用者
| 事項 | 說明 |
|---|---|
| **NSW 圈養建議（原定 11/28 到期）** | 11/30、12/2、12/4、12/10 查核：extensionaus 最新一期仍是 10/27，無新公告；使用者有新公告會貼原文。有原文才更新 `policy_status.js` NSW 項目＋`report_template*.html` 備援文字（`asof` 同步、來源層級寫清楚、分數不動） |
| 需要使用者貼原文的網站 | `agriculture.vic.gov.au`、`www.dpird.nsw.gov.au` 被 Cloudflare 驗證頁擋，沙盒讀不到（`extensionaus.com.au` 讀得到） |
| 人工決定 | `assets/js/purina_auth.js` 密碼門只是視覺遮罩（repo 是 public）；風險站手寫「流行病學推演」線重新校準；NSW 看板門檻值；iNaturalist 死亡標註是否接入（只能當資料看板、需顯示樣本數）；Movebank 即時航跡需向 3 個 EAAF 研究擁有者申請授權 |

### 可直接做
| 事項 | 說明 |
|---|---|
| 昆士蘭政策頁連結收尾 | **抓取已確認修好**：12/10 手動排程（run 48551802967）log 顯示新網址 `…/alerts/avian-influenza/current-situation` 以 curl_cffi 成功（187,082 字元）。剩下：`h5n1.py` 頁尾與文案裡兩個 QLD 超連結（約 1970、1980 行）仍是舊網址，使用者點了會 404，可改成 `…/alerts/avian-influenza` 或 current-situation |
| Gemini 週報文字生成 | 12/10 加了 30 秒冷卻後同次仍 429 全滅（數字不受影響，來自官方逐筆檔）。不猜新模型名；需要真實 log 證實可用的第二個模型才換 |

### 長期未解
- 抽驗強度沒有可靠數據：數字下降不可解讀為疫情趨緩。
- `cases_events.json` 尚未用官方 xlsx 逐筆校正。

## 從未目視驗證（需人用瀏覽器看一次）
風險站「官方現況」政策行、濱鳥每週觀測數圖、NSW 看板「已知地區活動」、ALA 地圖圖層與 tooltip、首頁週趨勢圖。沙盒連不到 Chart.js／Leaflet CDN。

## 千萬別做
- 不要把 Gemini 摘要當事實寫進頁面：只有官方原文證實的才採用，並標明來源與日期。
- 不要改風險分數去配合政策卡；風險錨點永遠是「NSW 商業家禽 0 確診」。
- 不要用 CDN 白名單以外的來源（只能 `cdnjs.cloudflare.com`）。
- 不要把沙盒離線產生的降級資料 commit 回去（跑完 `h5n1.py` 立刻 `git status`）。
- 不要在 `rw` 類腳本裡先 `open(...,'w')` 再算內容（失敗會清空檔案）；先算好再寫。

## 環境坑
- 雲端工作階段、容器閒置會被回收；排程提醒綁在工作階段，可能送不到，所以待辦要寫在這裡。
- 403 先看回應內文是不是 Cloudflare「Just a moment...」，不要先假設白名單沒設好。
- 淺層複製下 `git rev-list` 不可信，要先 unshallow。
- 改 `h5n1.py` 保留 CRLF。

## 驗證指令
```
node（stub window）載入 assets/js/policy_status.js，用 PolicyStatus.full() 比對模板備援文字
gh api repos/bluebirdfinder/AU-H5N1-Daily-Report/actions/runs/<id> --jq '[.status,.conclusion]'
git show origin/main:index.html | grep policy-nsw   # 確認部署內容
```

## 使用者規則
白話解釋；多項進度用表格；回報完成百分比；流程用 code block；要使用者決定一律用選項卡片（description 寫清楚後果與建議，建議放第一個）；結尾明講有無待答事項。

## 第一件事
讀 `CLAUDE.md` 最後幾節與本檔，確認 12/2 的 NSW 公告檢查是否已做。
