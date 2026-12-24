<p align="center"><img src="assets/icon.svg" alt="Saturday in the Taipei Park" width="160"></p>

# Saturday in the Taipei Park

Mr.Children Tour 2026「Saturday in the park」台北場歌單解析網站。24 首歌逐首解說與關鍵歌詞中譯，附 Spotify 連結（連過去可聽完整首）與官方 YouTube 連結。

- 網站：https://54augu.github.io/saturday-in-the-park/
- 短網址：https://tinyurl.com/saturday-in-the-park-tp

## 網站異動紀錄

- 2026-12-25：依 §7.3 更新第 21 首〈産声〉（本篇壓軸）為含經典日文原句之人味版正文，網站保留原版朝陽市立棒球場插圖（`assets/img-21.webp`），Threads 採用新版純白手工立體紙雕光影限定配圖（`assets/threads/img-21.jpg`），完成第 21 首 Threads API 發布與貼文連結回填。
- 2026-12-24：依 §7.3 更新第 24 首〈家族〉（安可最終曲）為含經典日文原句之人味版正文與懷舊 35mm 底片寫真插圖（`assets/img-24.webp`、`assets/threads/img-24.jpg`），完成第 24 首 Threads API 發布與貼文連結回填。
- 2026-12-24：依 §7.3 更新第 23 首〈足音 ～Be Strong〉（安可第 2 首）為含經典日文原句之人味版正文與現代日系木刻版畫新插圖（`assets/img-23.webp`、`assets/threads/img-23.jpg`），完成第 23 首 Threads API 發布與貼文連結回填。
- 2026-12-24：依 §7.3 更新第 20 首〈蘇生〉為人味版正文與明亮高角度窗邊筆記本＋三色稜鏡彩虹插圖（`assets/img-20.webp`、`assets/threads/img-20.jpg`），完成第 20 首 Threads API 發布與貼文連結回填。
- 2026-12-23：依 §7.3 更新第 19 首〈Again〉為人味版正文與置頂引用句（沿用原版清晨陽台衝浪板插圖 `assets/img-19.webp`／`assets/threads/img-19.jpg`），完成第 19 首 Threads API 發布與貼文連結回填。
- 2026-12-23：為全 24 首歌曲新增 UtaTen（附平假名標音）完整日文歌詞外連（置於各首「關鍵歌詞」標題右側，逐一核實皆為 HTTP 200 且曲目吻合），並同步更新 `setlist.json`（新增 `lyrics_url` 欄位）與 `HANDOFF.md`。
- 2026-12-23：依 §7.3 更新第 18 首〈I'LL BE〉為人味版正文，網站保留原版頂樓俯瞰微縮城市插圖（`assets/img-18.webp`），Threads 採用新版河濱堤防 1990s 手繪水粉仰拍圖（`assets/threads/img-18.jpg`）並啟用精簡兩行結尾回覆，完成第 18 首 Threads API 發布與貼文連結回填。
- 2026-12-22：新增社群分享專屬縮圖 `assets/og-banner.jpg`（1200×630，CD 內頁小本本結合台北公園草地與 101 跨頁、致敬 Chicago 復古書寫體「Saturday in the park Taipei」），於 `index.html` `<head>` 補齊 Open Graph（`og:image` 等）與 Twitter Card 標籤（不更動首頁版面）；同步精簡 Threads 結尾回覆固定文案。
- 2026-12-22：依 §7.3 更新第 17 首〈皮膚呼吸〉為人味版正文與高架下冷色簡單線條彩色化插圖（`assets/img-17.webp`、`assets/threads/img-17.jpg`），完成第 17 首 Threads API 發布並回填貼文連結。
- 2026-12-22：依 §7.3 更新第 16 首〈海にて、心は裸になりたがる〉為人味版正文與 1980s 日系復古普普網版印刷風插圖（`assets/img-16.webp`、`assets/threads/img-16.jpg`），更新 Threads 結尾回覆固定文案加入「還記得CD內頁的小本本嗎？ 找個時間慢慢感受吧。」，完成第 16 首 Threads API 發布並回填貼文連結。
- 2026-12-21：依交接規格 §7.1 與 §7.2 新增兩項改進：① 加入 GA4 每首歌瀏覽追蹤（`IntersectionObserver` 偵測每首 `<article class="song">` 至少 50% 可見持續 3 秒以上時送出一次 `view_song` 事件，附 `song_number` 與 `song_title` 參數）；② 於首頁歡迎詞下方、歌單目錄之前加入開頭閱讀說明「每首歌的解說都不短，別急，邊聽邊讀，一首一首慢慢來。」。
- 2026-12-20：批次完成第 16–24 首（含安可 3 首：〈海にて、心は裸になりたがる〉、〈皮膚呼吸〉、〈I'LL BE〉、〈Again〉、〈蘇生〉、〈産声〉、〈It's a wonderful world〉、〈足音 ～Be Strong〉、〈家族〉）解析、關鍵歌詞、置頂引用句、9 張解說插圖（`assets/img-16.webp`–`img-24.webp`）與 Threads 專用 JPEG 副本（`assets/threads/img-16.jpg`–`img-24.jpg`）；全 24 首歌單解析完整上線，移除頁尾待補清單並同步更新目錄、setlist.json 與 HANDOFF.md（Threads 第 16–24 首保留分天／分時段穩定發布）。
- 2026-12-20：新增第 15 首〈Stupid hero〉解析、13 句關鍵歌詞、置頂引用句與解說插圖（`assets/img-15.webp`）；補齊第 8–15 首 Threads 留言討論連結（第 13–15 首透過 Threads API 自動發布並回填），並同步更新歌單目錄、待補清單、setlist.json 與 HANDOFF.md。
- 2026-12-19：新增第 14 首〈空也上人〉解析、13 句關鍵歌詞、置頂引用句與解說插圖（`assets/img-14.webp`），同步更新歌單目錄、待補清單、setlist.json 與 HANDOFF.md。
- 2026-12-19：新增第 13 首〈Happy Song〉解析、12 句關鍵歌詞與解說插圖（`assets/img-13.webp`）；將第 1–13 首原版個人抒發統一移至段落最上方改為淡底暖琥珀線引用格式（`.song-quote`），刪除第 6 首重複句；頁尾加入讀者聯絡信箱 `saturdayintheparktp@gmail.com`，並更新短網址與歌單目錄、待補清單。
- 2026-12-18：新增專案 icon（鼠尾草綠雙圈＋白色音符，取自網站標誌配色）；「歌單的專輯分布」改為頁底橫條統計圖。
- 2026-12-18：加入 Google Analytics 4 訪客統計（評估 ID：G-PVSPS4723V，僅 GitHub Pages 版有追蹤碼）。
- 2026-12-17：網站上線（前 12 首解析）；第 9–12 首依逐首覆核結果修訂（第 9 首街燈結尾、第 10 首鴿子與第二段對話、第 11 首第二段火箭、第 12 首開頭兩句等）；GitHub Pages 上線。
- 2026-12-17：前 12 首歌的關鍵歌詞加註難字平假名；歡迎詞改寫為歌詞形式。
