# URL 紀錄檔（Privacy / Support pages）

版本：v1.4  
建立日期：2026-10-05  
最近更新：2027-01-01  
負責人：Ty-1969

目的：集中紀錄所有用於 App Store / Play Console 的支援 URL 與隱私權政策 URL、對應的 bundle id、公開網址與版本歷史。日後對任一頁面做變更時，務必在此檔案新增一筆變更紀錄（version++ / date / 作者 / 變更說明 / 受影響 URL）。

檔案位置（repo）
- 隱私/支援文件： `docs/`（GitHub Pages 發佈來源）  
- 映射檔： `docs/mapping.json`

當前紀錄（v1.4）

- Happy Poke
  - bundle_id: `com.happypoke.app`
  - privacy (EN): https://ty-1969.github.io/maiiiapp/en/privacy/happypoke.html
  - support (EN): https://ty-1969.github.io/maiiiapp/en/support/happypoke.html
  - repo source: `docs/en/privacy/happypoke.md`, `docs/en/support/happypoke.md`

- Maiii-Focus
  - bundle_id: `tw.maiii.MaiiiFocus`
  - privacy (EN): https://ty-1969.github.io/maiiiapp/en/privacy/maiiifocus.html
  - support (EN): https://ty-1969.github.io/maiiiapp/en/support/maiiifocus.html
  - repo source: `docs/en/privacy/maiiifocus.md`, `docs/en/support/maiiifocus.md`

- MaiiiFinale
  - bundle_id: `com.maiii.MaiiiFinale`
  - display name: Maip
  - privacy (EN): https://ty-1969.github.io/maiiiapp/en/privacy/maiiifinale.html
  - support (EN): https://ty-1969.github.io/maiiiapp/en/support/maiiifinale.html
  - privacy (ZH): https://ty-1969.github.io/maiiiapp/privacy/maiiifinale.html
  - support (ZH): https://ty-1969.github.io/maiiiapp/support/maiiifinale.html
  - repo source: `docs/en/privacy/maiiifinale.md`, `docs/en/support/maiiifinale.md`, `docs/privacy/maiiifinale.md`, `docs/support/maiiifinale.md`
  - notes: 共用 common 主文；專屬頁揭露相機掃描、照片選擇器、加入相簿、PDF 本機讀取。主畫面顯示名稱為 Maip，刪除 App 時請找這個名稱。上架請填 EN URL。

- Puzzle2Play
  - bundle_id: `com.puzzle2play.app`
  - privacy (EN): https://ty-1969.github.io/maiiiapp/en/privacy/puzzle2play.html
  - support (EN): https://ty-1969.github.io/maiiiapp/en/support/puzzle2play.html
  - privacy (ZH): https://ty-1969.github.io/maiiiapp/privacy/puzzle2play.html
  - support (ZH): https://ty-1969.github.io/maiiiapp/support/puzzle2play.html
  - repo source: `docs/en/privacy/puzzle2play.md`, `docs/en/support/puzzle2play.md`, `docs/privacy/puzzle2play.md`, `docs/support/puzzle2play.md`
  - notes: 共用 common 主文；專屬頁揭露相簿、區域網路／Bonjour、同場裝置傳照片（非雲端）。上架請填 EN URL。

- Woody Browser
  - bundle_id: `com.woody.local`
  - display name: Woody Browser
  - privacy (EN): https://ty-1969.github.io/maiiiapp/en/privacy/woody.html
  - support (EN): https://ty-1969.github.io/maiiiapp/en/support/woody.html
  - privacy (ZH): https://ty-1969.github.io/maiiiapp/privacy/woody.html
  - support (ZH): https://ty-1969.github.io/maiiiapp/support/woody.html
  - repo source: `docs/en/privacy/woody.md`, `docs/en/support/woody.md`, `docs/privacy/woody.md`, `docs/support/woody.md`
  - notes: 共用 common 主文；專屬頁揭露預設不留網站資料、記住網站登入、DuckDuckGo 搜尋、easylist.to 規則下載。現行 Bundle ID 仍為開發用 `com.woody.local`，正式上架識別若變更須同步本檔與 mapping.json。上架請填 EN URL。

- 共用文件 / 其他
  - common privacy (EN): https://ty-1969.github.io/maiiiapp/en/privacy/common.html (`docs/en/privacy/common.md`)
  - common privacy (ZH): https://ty-1969.github.io/maiiiapp/privacy/common.html (`docs/privacy/common.md`)
  - common support (EN): https://ty-1969.github.io/maiiiapp/en/support/common.html (`docs/en/support/common.md`)
  - notes: 共用隱私主文不再寫預設蒐集裝置識別碼或當機紀錄；各 App 專屬附錄與共用主文不同時，以專屬附錄為準。
  - mapping.json: https://ty-1969.github.io/maiiiapp/mapping.json (`docs/mapping.json`)
  - site homepage: https://ty-1969.github.io/maiiiapp/ (`docs/index.md`)
  - support templates (EN raw): https://raw.githubusercontent.com/Ty-1969/maiiiapp/main/docs/support/artifacts/support-response-templates_en.md
  - support templates (ZH raw): https://raw.githubusercontent.com/Ty-1969/maiiiapp/main/docs/support/artifacts/support-response-templates_zh.md

變更紀錄

- v1.4 — 2027-01-01 — Ty-1969 / cursoragent
  - 變更說明：修正共用隱私主文與各 App 專屬附錄的蒐集說法衝突。共用頁改為目前 App 不上傳裝置識別碼、當機紀錄或分析資料；各專屬附錄加註若與共用主文不同，以專屬附錄為準。Woody Browser 專屬頁並寫明不蒐集上述資料。
  - 受影響檔案 / URL：
    - `docs/privacy/common.md` → https://ty-1969.github.io/maiiiapp/privacy/common.html
    - `docs/en/privacy/common.md` → https://ty-1969.github.io/maiiiapp/en/privacy/common.html
    - `docs/privacy/happypoke.md`、`docs/en/privacy/happypoke.md`
    - `docs/privacy/maiiifocus.md`、`docs/en/privacy/maiiifocus.md`
    - `docs/privacy/maiiifinale.md`、`docs/en/privacy/maiiifinale.md`
    - `docs/privacy/puzzle2play.md`、`docs/en/privacy/puzzle2play.md`
    - `docs/privacy/woody.md`、`docs/en/privacy/woody.md`
    - `md/specs/artifacts/URL-record.md`

- v1.3 — 2027-01-01 — Ty-1969 / cursoragent
  - 變更說明：新增 Woody Browser 專屬隱私／支援頁（EN＋ZH）；更新 mapping.json 與首頁 App 清單。
  - 受影響檔案 / URL：
    - `docs/en/privacy/woody.md` → https://ty-1969.github.io/maiiiapp/en/privacy/woody.html
    - `docs/en/support/woody.md` → https://ty-1969.github.io/maiiiapp/en/support/woody.html
    - `docs/privacy/woody.md` → https://ty-1969.github.io/maiiiapp/privacy/woody.html
    - `docs/support/woody.md` → https://ty-1969.github.io/maiiiapp/support/woody.html
    - `docs/mapping.json`
    - `docs/index.md`
    - `md/specs/artifacts/URL-record.md`

- v1.2 — 2027-01-01 — Ty-1969 / cursoragent
  - 變更說明：更新 MaiiiFinale 隱私／支援頁（EN＋ZH），對齊主畫面名稱 Maip、相機掃描、照片選擇器、加入相簿、PDF 本機讀取，以及刪除 App 後相簿掃描頁仍可能保留。
  - 受影響檔案 / URL：
    - `docs/en/privacy/maiiifinale.md` → https://ty-1969.github.io/maiiiapp/en/privacy/maiiifinale.html
    - `docs/en/support/maiiifinale.md` → https://ty-1969.github.io/maiiiapp/en/support/maiiifinale.html
    - `docs/privacy/maiiifinale.md` → https://ty-1969.github.io/maiiiapp/privacy/maiiifinale.html
    - `docs/support/maiiifinale.md` → https://ty-1969.github.io/maiiiapp/support/maiiifinale.html
    - `md/specs/artifacts/URL-record.md`

- v1.1 — 2026-12-18 — Ty-1969 / cursoragent
  - 變更說明：新增 Puzzle2Play 專屬隱私／支援頁（EN＋ZH）；更新 mapping.json；納入 URL 紀錄檔。
  - 受影響檔案 / URL：
    - `docs/en/privacy/puzzle2play.md` → https://ty-1969.github.io/maiiiapp/en/privacy/puzzle2play.html
    - `docs/en/support/puzzle2play.md` → https://ty-1969.github.io/maiiiapp/en/support/puzzle2play.html
    - `docs/privacy/puzzle2play.md` → https://ty-1969.github.io/maiiiapp/privacy/puzzle2play.html
    - `docs/support/puzzle2play.md` → https://ty-1969.github.io/maiiiapp/support/puzzle2play.html
    - `docs/mapping.json`
    - `md/specs/artifacts/URL-record.md`

- v1.0 — 2026-10-05 — Ty-1969
  - 變更說明：初版紀錄 Happy Poke／Maiii-Focus／MaiiiFinale 的 EN privacy／support URL 與共用頁。
  - 受影響檔案 / URL：見上方當前紀錄（不含 Puzzle2Play）。

變更紀錄範本（新增變更時請複製以下格式追加）

- vX.Y — YYYY-MM-DD — 作者（帳號）
  - 變更說明：例如「更新 happypoke 隱私頁內容：新增本機刪除指引」
  - 受影響檔案 / URL：列出 repo 路徑與公開 URL

後續流程（強制）
1. 任何對 `docs/` 下隱私或支援頁的變更（文字、連結、隱私揭露）都必須：  
   a) 在變更 PR 的描述中說明，並在合併後立刻在此檔案追加一筆變更紀錄。  
   b) 變更紀錄需包含版本、日期、作者、變更說明、受影響 URL。  
2. 若有 mapping.json 改動（URL 變更），請同時更新此檔並註明舊 URL 與新 URL。  
3. 若需回溯歷史，請查 Git commit 與本檔的變更紀錄：本檔為人可讀的快速索引，git commit 保留詳細差異。
