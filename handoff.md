# 交接檔（handoff.md）

> 任何 Agent、任何電腦接手前**必讀**；收工時**必更新**。只放交接必需資訊，一頁內讀完。

## ⏯️ 目前做到哪

**2026-12-28（office 這台）：首頁「雙重腸泌素針劑怎麼作用」再換新版**——脂肪細胞變大變多、全身慢性發炎、發炎降下來三段改 3D；醫師指正後，肝、胃、胰臟等器官下移到腹腔；片長與旁白不變（720p，14,265,480 bytes，線上檔案雜湊值已核對）。`MECH.ver`＝`2026_12-3d4`（同日 `3d3` 約 2:10 的轉場被器官擋住，`3d4` 已修）。原始程式與重出方法見 Obesity-lecture `handoff.md` 2026-12-28 段

**2026-12-02（phili 這台）：首頁「雙重腸泌素針劑怎麼作用」影片換 3D 版本**——片長不變 3:08（手機版 720p，12.9 MB），第二步「脂肪放錯地方」與器官作用段三幕（GLP-1／GIP／脂肪組織）改 3D；`MECH.ver`＝`2026_12-3d2`（同日第一版 `2026_12-3d` 只換器官段），說明文字補「3D 器官模型：BodyParts3D © DBCLS（CC BY 4.0）」；線上檔案大小已核對。原始專案 Obesity-lecture `video/mounjaro-moa/`（`pilot3d/`），舊 2D 版備份在該專案 `out/backup-2d-20261108/`

**階段一到四全部完成，內容維護期中；新開階段五「模組衛教短片」。** 內容體系八份審定、六張 A4 衛教單實印驗證、網站上線並分流病人／醫護視角、六冊闖關小遊戲上線。

2026-12-01 **網站改名「腸泌素針劑減重」**（醫師指示，原「GLP-1 減重衛教」）：
- 改在 `tools/build-site.js`：9 頁分頁標題與左上角站名、頁尾「腸泌素針劑減重治療衛教內容體系」、首頁大標題（原「打針之後，怎麼吃、怎麼動」）、首頁介紹文字開頭與 meta description
- 六張 A4 衛教單（`design/衛教單-*-A4.html`）頁首加一行 `.brand` 暖金小字「腸泌素針劑減重」，負邊距移進頂部留白；列印模式量測每張只多 0.2mm，**最緊的 S3 底部彈性留白剩 3.2mm**
- **沒改**：內文與醫師備註的「GLP-1」（講藥物類別或引用研究）、localStorage key `glp1-quiz-*`、content/*.md
- 入口網站卡片同步改名與改說明（在 `philia81301-commits.github.io` repo）

2026-09-24 完成（衛教短片試作，**醫師核可為樣板**）：

- **S2-D4 外食配餐公式**直式短片：1080×1920、71.8 秒、醫師本人配音、字幕燒入。先跑 RDQ（規格卡 `rdq/RDQ-spec-s2d4-video-pilot-20260924.md`，已 confirmed）
- 第 8 句醫師念成「**可以**用蛋白質和蔬菜補飽」，字幕與逐字稿已跟著改
- 成品 mp4 與錄音只在 X108521 本機的 `video/s2-d4/out/`、`audio/`，**不進 git**（公開 repo）；換電腦要用的話得另外搬
- **醫師決定**：①旁白一律本人錄音，不用 AI 聲音複製（本機也沒有 GPU）；②影片**暫不放上網站**（只是先了解做法）。要放時有兩個選項：A. mp4 放 `design/assets-video/`，build 時複製到 `docs/` 並插進模組標題下方（支數少時用）；B. 上傳 YouTube 後嵌入（支數多或要公開時用）

前次（2026-09-15）：S1 噁心處理刪「蘇打餅乾」、S1 衛教單新增「藥在你身體裡做什麼」（只加 S1）——細節見 Obsidian。

## 📊 首頁「門診成績單影片」（2026-10-31 上線，2026-11-07 換動畫配音版）

- **2026-11-30 換成民國 115 年 11 月版**（`VIDEO.ver = 2026_11-animated`，1 分 43 秒），成效時間軸延伸到 24 個月以上（6 段）。醫師看過手機版後同意上線，線上檔案大小已核對
- **2026-11-07 醫師要求換上動畫配音版**：720p、1 分 43 秒、電腦合成語音（zh-TW-HsiaoChenNeural）＋字幕，不自稱醫師本人，數據仍為民國 115 年 10 月。產生器在公開 repo `philia81301-commits/video-pilot-boss` 的 `report/`，**不是** `video/scorecard/make_video.py`；照舊流程重跑會把配音版蓋回無聲版。**每月流程已併入月報技能「減重門診成效分析」第四步之五**（2026-11-07 醫師指示），流程說明見該 repo 的 `report/README.md`。以下為 10-31 第一版紀錄
- 16:9、72 秒、無配音（旁白燒在畫面字幕）。內容取自減重門診月報，講師用醫師可愛風貼圖；**不出現商品名**，費用只呈現初診問卷「可接受月預算」分布
- 採 handoff 原訂**選項 A**：`design/assets-video/scorecard.mp4`＋`scorecard-poster.jpg` → build 時複製到 `docs/assets/video/`，首頁 hero 下方播放
- **每月更新**：用 Claude 技能 `weight-clinic-scorecard-video` 產新片（產生器 `make_video.py` 與每月數據 JSON 在 Google Drive「減重門診分析／成績單影片工具」），覆蓋同名 mp4、改 `tools/build-site.js` 的 `VIDEO.month`，再 build＋commit
- 每月 ~4 MB 進 git 歷史；支數變多或 repo 變大時改走選項 B（YouTube 嵌入）
- 產生器與完整說明：`video/scorecard/`（`make_video.py`＋`README.md`）

## 🎞️ 首頁「健康旅程攻略」影片（2026-10-31 上線，2026-11-07 換動畫配音版）

- **2026-11-07 換成動畫配音版**：4 分 50 秒、HsiaoChen 合成語音＋字幕，網站放 720p（26 MB），`GUIDE.ver = 2026_11-animated`。產生器在 `video-pilot-boss` 的 `journey/`（本機，尚未 commit），1080p 候診區版只在家用機 `journey/out/`。醫師看片後改三句：想吐頁「大多數人的副作用會越來越輕，不要擔心」、意志力頁「代表藥有發揮作用」、睡眠改「睡 6～7 小時」。以下為 10-31 舊版紀錄

- 16:9、4 分 31 秒、無配音、輕快合成配樂；候診區循環用，同一支放網站。講師＝醫師貼圖（雙手上揚／手指文字／Bravo 三張輪替；「Cheers」那張拿啤酒，**不用**）
- 首頁影片區改為兩支並排（寬螢幕左右、手機上下），各標對象：**左「正在治療的你」＝健康旅程攻略**（`GUIDE` 常數，固定內容不需月更）／**右「考慮加入的你」＝門診成績單**（`VIDEO` 常數，每月更新方式不變）
- 原始碼與貼圖在 `video/journey-guide/`（Python＋Pillow＋ffmpeg，重出方法見該資料夾 README）；網頁版 13 MB（crf 28）
- **待醫師審**：Claude 自行補的四處——肌力訓練（每週 2～3 次）、睡滿 7 小時、進食順序（蛋白質→青菜→飯麵）、紅旗加「或到急診就醫」

## 🎬 影片製作（做下一支照這個）

1. 複製 `video/s2-d4/` 當底稿，改 `逐字稿.md`、`提詞.html`、`index.html` 的 `LINES` 與場景（三處句子要一致）
2. 開提詞頁，用這台電腦的 **Logi USB Headset** 錄 120 秒（ffmpeg dshow）。**響「叮」之後醫師才開口**，錄音檔存成 `audio/narration-raw.wav`
3. `python video/align.py <模組>` → 輸出每句的吻合率，要 100%；辨識原文在 `audio/transcript.txt`
4. `node video/snap.mjs <模組> <png>` 看版面 → `node video/render.mjs <模組>` 輸出（約 5 分鐘）
- 踩坑：npm 預設擋掉 ffmpeg-static 的安裝腳本（`npm approve-scripts ffmpeg-static` 後再 `npm rebuild`）；醫師錄音時手邊一定要有提詞畫面（第一次沒開，整段作廢）；錄音 73 秒後有環境嗡嗡聲，align 會自動裁掉；光靠停頓切不開句子（第 4／5 句只停 0.4 秒），所以一定要用 whisper 對齊
- 新電腦要先裝：`cd video; npm i`、`pip install faster-whisper`（第一次跑會下載 small 模型，約 500 MB）

## 🚦 目前狀態

- **網站產生方式**：`docs/` 由 `tools/build-site.js` 從 `content/*.md` 自動產生（零相依 Node 腳本）。**改完 content 或 design 衛教單，都要重跑 `node tools/build-site.js` 再 commit**，否則線上不會變
- **同一句話可能同時存在四處**（content 病人版／design 衛教單／docs 兩份產物）：改字先 `grep` 全 repo，來源檔都改，再 build
- **小遊戲題庫**在 `tools/build-site.js` 的 `QUIZ` 常數（不在 content）；圖檔來源 `design/assets-quiz/`，build 時複製到 `docs/assets/quiz/`，**缺圖會自動退回 emoji 不會壞版**
- **通關記錄** localStorage key：`glp1-quiz-<slug>`；首頁靠它掛「🏅 已通關」
- **摺疊機制**：模組內「醫師備註」「出處」→ `.docnote`；整段醫護專用區塊 → `.docsec`，目錄對應項連動隱藏。判定在 `isDocSection()` 與 `wrapDocSections()`
- **視覺定調 v2.1**：飲食烈橘 #C2620A／運動勝利綠 #0A8A4D／藥物電光藍 #3563C9／成就暖金 #9A6B2A／紅 #C82D1B 只給紅旗；字體 LXGW WenKai TC＋Noto Sans TC；五階段＝第 1–5 關、停滯期＝魔王關
- **M 冊 50 歲數據守則**：月度更新只換數字；若某月結論反轉（50+ 顯著較差），**不得自動改寫文字，先回報醫師**

## ➡️ 下一步

000. **下次印 A4 衛教單時確認 S3 停滯期底部紅旗警語完整**（加了頁首品牌字後尚未實機印過）

00. **門診成績單影片已於 2026-11-07 換配音版，每月流程見月報技能第四步之五；配音與 YouTube 項目已不適用，院方確認公開統計仍待辦。** 以下為舊紀錄：完整流程、Drive 位置與三項待醫師決定（YouTube 與否、院方確認公開統計、配音）都在 `video/scorecard/README.md`（院內帳號同樣用醫師個人 Gmail 登入，Drive 相同，只差在費用）
0. 衛教短片：等醫師挑下一個模組（先寫逐字稿給醫師審，再錄音）；16:9 候診室版與上網站方式都等醫師決定（公開前：不用商品名、不寫療效保證，法規面先問院方）
1. M 冊 50 歲分組數字已更新到 2026-11（≥50 歲 5.3% vs <50 歲 5.2%，p≈0.89，結論不變）。仍待辦：**11 歲個案改另列**（`subgroup_female_age.js` 需加年齡下限與兒少另列邏輯；11 月個案檔有 8 位未滿 18 歲）
2. 可選：向台灣更年期醫學會索取《2025 台灣更年期婦女健康管理及藥物治療建議》全文，補強 M 冊出處
3. 可選：`衛教圖示-少吃多動不夠的生化解釋` 的 **v3 圖檔仍含舊的「BMR 10–40%」數字**（筆記文字已勘誤），下次重做圖時出 v4
4. 備忘：S5／M 徽章為程式合成（`design/badge-forge.html`＋`badge-forge-server.js`）；若 Canva 額度回復想重生，直接覆蓋同名檔重跑 build。Pollinations 免費生圖畫不出非人類吉祥物金牌，別再試

## 🎯 出題守則（醫師四輪審題換來的，改題必看）

1. **選項要同構**——四個都是「情境」或四個都是「數值」，不要混入「⋯⋯才算」這種在講判定標準的句子
2. **干擾項不能也成立**——問「掉超過幾公斤要回報」時 3 公斤也對；改問**警戒值本身**才有唯一解。同理「多久內回正軌」要加「最晚」
3. **不用內部術語當題幹**——「體重警戒線是比目標多幾公斤」民眾看不懂；改「瘦下來後，胖回幾公斤就要處理」，術語移到答對解說教
4. **不考背誦，考安全重點**——「核心菜單沒有哪個動作」改成「做核心運動要記得什麼→正常呼吸不憋氣」（高血壓病人的實際風險）
5. **用藥題一律導向醫師**——不做「生活型態 vs 藥物」的效果比較，避免服藥者誤讀為可自行停藥

## ⚠️ 注意事項

- **`.sheet` 底部 padding 16mm 不要改回 11mm**：印表機驅動會把內容下偏 4–5mm，貼紙緣的字會被裁（2026-08-25 紅旗警語被切半的事故；CSS 內有註解）
- **SVG 內的文字標籤注意 viewBox 裁切**：超出部分預設會被切掉，螢幕與列印都一樣
- **中文內容檔只用 Edit 工具改，不要用 PowerShell `-replace`**（曾造成整份編碼毀損，靠 git 還原）。Git Bash 的 `sed -i` 改 UTF-8 中文實測安全（2026-09-15）
- **Canva connector 的 `export-design` 對 AI 生成設計會被擋**（Not allowed to access design）→ 改用 `read-design` 取 `thumbnails` 的 447px 簽名 PNG 網址下載，**網址每個參數都在簽名內，一個字都不能改**
- commit 用明確路徑，**不要 `git add .`**（多 session 平行工作）
- 兩台電腦都放 `C:\projects\obesity-education-clinic\`，開工前 `git pull`、收工後 `git push`；不要放進 OneDrive／雲端硬碟
- 計畫書 docx（270 份問卷）是院內營運資料，留在 OneDrive，不 commit 進 repo；引用只取比例數字
- GitHub Pages 有瀏覽器快取，改版後看不到新版是正常的，Ctrl+Shift+R 強制重整

## 🧩 新增衛教單時照做

- 底稿複製 `design/衛教單-S3停滯期-A4.html`（模組最多、間距最緊、已含列印修正）
- 路徑亮點依關卡位移，已過的關轉 `opacity .45`；標籤字若在 SVG 頂端，`.path svg` 要有 `overflow: visible`
- 每張挑一個重點模組做成 `.core` 專區
- 頁尾固定紅旗；完成後**量測頁尾底部 ≤1062px（＝墨水底線 281mm）**才算安全——⚠️ 舊安全線 1081px 已作廢；`.sheet` 有 `overflow:hidden`，光看高度會被騙
- 做完**加進 `tools/build-site.js` 的 `SHEETS` 陣列**再跑 build

## 🕐 最後更新

- 時間：2026-12-28（首頁機轉影片換新 3D 與器官位置：`552dc2b`→`471c50d`，ver `2026_12-3d4`，線上檔案 14,265,480 bytes 已核對）
- 更新者：Claude Code（Opus 5.6）@ X108521（office 這台）
- Git push：✅ 已推（471c50d）；本次交接紀錄見 git log 最新一筆
- 前一筆：2026-12-02（首頁機轉影片換 3D 版：`9857054`→`dca26d2`，ver `2026_12-3d2`，線上檔案 12,936,577 bytes 已核對）
  Claude Code（Opus 5.5）@ DESKTOP-LVSV9Q5（phili 這台）；✅ 已推（ad9ed41）
- L3 Obsidian：這台沒有 Obsidian MCP，本次 `專案工作流程.md` 未更新，回有 L3 的電腦補
- 前一筆：2026-12-01（網站改名「腸泌素針劑減重」＋A4 衛教單頁首品牌字；`7a917d5`→`bb9cd17`→`2698427`→`d6e79bc`→`3231a37`；Claude Code @ X108521（醫院）；✅ 已推）
- 更早（以下）：

- 時間：2026-11-30（11 月月度分析：M 冊 50 歲數據更新 `939e291`、首頁成績單換 11 月版 `3cbb35a`）
- 更新者：Claude Code（Opus 5.5）@ X108521（醫院）
- Git push：✅ 已推（`9241daf`）
- 前一筆（以下）：

- 時間：2026-11-08（S1 新增猛健樂與口服避孕藥提醒 R6；「藥有在做事」改「藥有發揮作用」；網站時效性盤點：新版每日飲食指南草案待定案後更新 S2／蛋白質清單、蛋白質比價表半年到一年重查）
- 更新者：Claude Code（Opus 5.5）@ DESKTOP-LVSV9Q5（家用機）
- Git push：✅ 已推
- 前一筆（以下）：

- 時間：2026-11-07（首頁成績單與健康旅程攻略都換動畫配音版；每月流程併入月報技能第四步之五，程式在 `video-pilot-boss`，該 repo 的 `handoff.md` 有醫院電腦首次設定步驟）
- 更新者：Claude Code（Opus 5.5）@ DESKTOP-LVSV9Q5（家用機）
- Git push：✅ 已推；L3 Obsidian ✅ 已更新
- 前一筆（以下）：

- 時間：2026-10-31（首頁影片區：新增「健康旅程攻略」4:31 衛教片，與門診成績單並排、分別標示對象）
- 前一筆同日：首頁加入「門診成績單影片」；順帶 build 出上次未 build 的 M 冊 2026-10 數據
- 更新者：Claude（Opus 5.5）@ 雲端 session
- Git push：見本次 commit；L3 Obsidian 未更新（雲端 session 無 vault）
- 前一筆（以下）：

- 時間：2026-09-24（S2-D4 衛教短片試作，核可為樣板）
- 更新者：Claude Code（Opus 5.5）@ X108521（醫院）
- Git push：✅ 已推（`76509fa` 樣板 → `92acb5d` → `ecec604` 收工）；L3 Obsidian ✅ 已更新
- 前一筆：2026-09-15 @ X108521 · S1 衛教單刪蘇打餅乾＋新增藥物機轉區塊 · ✅ 已推 · L3 ✅。踩坑：這台電腦的 vault 筆記是 OneDrive「僅線上」佔位檔，OneDrive.exe 主程式沒起來時讀不到；`Start-Process OneDrive.exe /background` 拉起後 `attrib -U +P` 釘選，約一分鐘可讀寫
- 前一筆：2026-08-27 @ X108521 · S5／M 徽章補齊＋遊戲移到章首 · ✅ 已推（101ecad）· L3 未更新（當時此電腦無 vault 資料夾）
