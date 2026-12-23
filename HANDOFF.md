# HANDOFF — Saturday in the Taipei Park 歌詞網站交接規格書

> Mr.Children Tour 2026「Saturday in the park」台北場歌單解析網站（公開、唯讀）。
> 演唱會：2026-12-26（六）17:00 台北小巨蛋（Yo 參加 12/26 場；12/27 16:00 為第二場）。歌單以橫濱 2026-12-02 場為準（setlist.fm），1–21 主歌、22–24 安可。
> **現況：第 1–24 首（含安可 3 首）已全數完成並推上網站；Threads 端第 1–18 首已發布並回填連結，第 19–24 首待依 §7.3 檢視定稿後分天／分時段穩定發布。**
> **每次更新與對外發布都要先得 Yo 確認。**
> **2026-12-21 新增：Yo 批准兩項待辦（§7：每首歌瀏覽追蹤、開頭說明），做完回報 Yo。**

## 1. 專案檔案結構

Repo：`54augu/saturday-in-the-park`（public）。GitHub Pages 由 `main` 分支根目錄部署，**無 build 步驟、無框架**。

| 檔案 | 內容 |
|---|---|
| `index.html`（1407 行） | 整站：HTML + CSS + JS + 全部 24 首歌曲資料都嵌在裡面 |
| `assets/icon.svg` | favicon（鼠尾草綠雙圈＋白色音符） |
| `assets/og-banner.jpg` | 社群分享專屬縮圖（1200×630 `og:image`，CD 小本本＋台北公園草地＋Chicago 風格書寫體） |
| `assets/img-01.webp`–`img-24.webp` | 第 1–24 首的解說插圖（webp） |
| `assets/img-13.jpg`–`img-20.jpg` | 8 張專輯封面（jpg，依專輯重複使用） |
| `assets/threads/img-13.jpg`–`img-24.jpg` | 供 Threads API 附圖發文用的公開 JPEG 副本 |
| `README.md` | 專案說明＋網站異動紀錄（每次更新加一筆） |
| `media-generation-*` | icon 製作過程暫存檔，不屬於網站 |

專輯封面對照：13《産声》· 14《REFLECTION》· 15《IT'S A WONDERFUL WORLD》· 16《シフクノオト》· 17《Q》· 18《[(an imitation) blood orange]》· 19《重力と呼吸》· 20《DISCOVERY》。

內容主檔（不在 repo，在工作區）：`workspace/goals/mr-children-december-26-concert-setlist-discussion/hidden_files/` 下的 `setlist.json`（24 首歌的結構化資料）、`spotify-tracks.json`、`youtube-tracks.json`、`threads-post-plan.json`。工作稿在「歌單解析空間」（space），網站是公開唯讀版。

## 2. 單首歌曲的資料欄位（setlist.json）

`*` 為必填。

- `number`*（int，1–24）、`title_ja`*（日文原名，含 `-for the film-` 等副標）、`title_zh`*（中文譯名）、`album`*、`album_year`*（int，**須對照專輯曲目表核實，不可憑記憶寫**）、`encore`（bool，22–24 為 true）、`note`（一句話，專輯／發行背景）、`quote`（置頂引用一句話，見 §3）、`post`*（貼文全文，見 §3）、`post_image`（解說插圖路徑）、`key_lines`*（陣列，10–15 句，見 §3）、`lyrics_url`（UtaTen 附平假名日文完整歌詞頁網址）、`ig_card`（IG 卡圖路徑）、`status`（`done` / `pending`）、`verified`（bool）。

`key_lines` 每項：`{ "ja": "日文歌詞（難字後加全形括號平假名）", "zh": "中文翻譯" }`。

網站 `index.html` 內每首歌是 `<article class="song" id="song-N">`，結構：`.song-media`（插圖）→ `.album-line`（專輯封面 thumb＋`第 N 首`＋`《專輯》· 年份`，安可曲附 `.encore` 標章）→ `h2[lang=ja]`（日文歌名）→ `.title-zh` → `.note` → `.listen`（試聽按鈕＋Spotify／YouTube／Threads 連結）→ `blockquote.song-quote`（置頂引用一句話，淡底 `--surface2`＋暖琥珀左飾線 `--amber`）→ `.post`（貼文段落，末段為粗體結尾）→ `.key-lines-head`（`h3 關鍵歌詞`＋右側 `.lyrics-link` 連向 UtaTen 完整日文歌詞）＋`ul.key-lines` → `.back-index`（↑ 回目錄）。

## 3. 風格與文案規則

- 語氣：溫柔、真誠、不浮誇，像跟同好聊天，不寫論文。貼文是「心境」解讀，不是逐句講解。
- 人味（Yo 2026-12-21）：越到後面，越要有人味。前 12 首是 Yo 一首一首聊出來的，裡面有他的聲音；後面由團隊寫的，也要往同一個方向靠。不要只寫歌詞分析，要寫心得體會——這首歌讓你想到什麼、哪句話打中你、跟你的生活有什麼關係。讀者要感覺到是一個人在說話，不是一篇寫出來的分析。日後回頭修後面幾首時，也照這個方向補。
- 圖片（Yo 2026-12-21）：每首歌的插圖都要從那首歌的歌詞、旋律、以及櫻井想表達的東西出發設計。角度、光源、風格要跟著歌走，每首都不一樣，不要套同一個模板。風格可以自由變化——簡單線條彩色化可以，跳到普普風也沒問題——只要配合那首歌。第 1–12 首的圖是範本（每首角度、光線、風格都不同）；第 13–24 首目前太一致化，要照這個方法回頭修。
- 翻譯標準：意思第一、語氣第二、押韻第三，絕不硬押；先定整首歌的情感弧線再逐句譯，譯完以中文讀者角度重讀一遍。偶爾可用諧音梗。
- 貼文格式：網站將個人抒發的一句話獨立為置頂 `blockquote.song-quote`（淡底 `--surface2`＋暖琥珀左飾線 `--amber`，第 1–13 首沿用原版文字，日後新曲撰寫可延續 Yo 與坂井泉水清澈溫柔的抒發語氣）；下方接歌詞解說正文，不要加「一件事：」標籤；結尾固定為「12/26 台北見。」（Yo 決定，不可改）。
- 關鍵歌詞：每首 10–15 句，依歌中順序，每句對照 Oricon／UtaTen 歌詞頁核實；難字加平假名（全形括號，緊接漢字後）。「明日」在〈進化論〉讀 あした、在〈くるみ〉讀 あす——按歌決定。
- 專輯／年份：務必對照專輯曲目表核實，絕不可憑記憶寫。（曾出錯：FIGHT CLUB 是《REFLECTION》2015，不是《IT'S A WONDERFUL WORLD》2002。）
- 連結：Spotify 24 首全數已核實（對照專輯曲目表）；YouTube 只放官方（官方頻道或官方音源，15 首有）；日文完整歌詞 24 首全數已核實並連結至 UtaTen（附平假名，置於「關鍵歌詞」標題右側）；Threads 連結只放 Yo 已發的貼文（第 1–18 首已發布並回填；第 19–24 首待分批發布後逐批補上）。
- 設計慣例（保留）：鼠尾草綠底＋白卡＋深綠重點色；標題 Noto Serif TC/JP，內文 Noto Sans TC；支援深色模式；唯讀站，不要加編輯按鈕；頁尾署名「Augu × 日和」＋「このサイトは、MF製作委員会の提供でお送りしました。」；GA4（G-PVSPS4723V）只在 GitHub Pages 版。
- 避開：不要用 muse.ai 版網址（已棄用，GitHub Pages 才是正式版）；不要改結尾句；不要把未經 Yo 確認的內容上線。
- 歡迎詞：首頁 blockquote，歌詞形式，最新版結尾是「一起來這個 Innocent world。」——Yo 會持續改詞，改前先問他。
- 聯絡信箱：saturdayintheparktp@gmail.com（網站讀者專用），已加入頁尾供讀者留言與聯絡。

## 4. 完成進度

全 24 首已完成上站（第 1–12 首含貼文＋插圖＋IG 卡＋關鍵歌詞；第 13–24 首已完成貼文＋插圖＋關鍵歌詞＋Threads JPEG 副本，IG 卡另行製作）：

| # | 歌名 | 專輯（年） | 網站 | Threads |
|---|---|---|---|---|
| 1 | キングスネークの憂鬱（王蛇的憂鬱） | 《産声》2026 | done | done |
| 2 | FIGHT CLUB（鬥陣俱樂部） | 《REFLECTION》2015 | done | done |
| 3 | ファスナー（拉鍊） | 《IT'S A WONDERFUL WORLD》2002 | done | done |
| 4 | くるみ -for the film- 幸福な食卓（胡桃） | 《シフクノオト》2004 | done | done |
| 5 | Saturday（星期六） | 《産声》2026 | done | done |
| 6 | youthful days（青春歲月） | 《IT'S A WONDERFUL WORLD》2002 | done | done |
| 7 | ウスバカゲロウ（薄翅蜉蝣） | 《産声》2026 | done | done |
| 8 | Glastonbury（格拉斯頓伯里） | 《産声》2026 | done | done |
| 9 | ロードムービー（公路電影） | 《Q》2000 | done | done |
| 10 | 平熱（平常體溫） | 《産声》2026 | done | done |
| 11 | 禁断の実（禁忌的果實） | 《産声》2026 | done | done |
| 12 | 進化論（進化論） | 《REFLECTION》2015 | done | done |
| 13 | Happy Song（快樂之歌） | 《[(an imitation) blood orange]》2012 | done | done |
| 14 | 空也上人（空也上人） | 《産声》2026 | done | done |
| 15 | Stupid hero（愚蠢的英雄） | 《産声》2026 | done | done |
| 16 | 海にて、心は裸になりたがる（在海邊，心想赤裸） | 《重力と呼吸》2018 | done | done |
| 17 | 皮膚呼吸（皮膚呼吸） | 《重力と呼吸》2018 | done | done |
| 18 | I'LL BE（我會在） | 《DISCOVERY》1999 | done | done |
| 19 | Again（再一次） | 《産声》2026 | done | scheduled |
| 20 | 蘇生（甦生） | 《IT'S A WONDERFUL WORLD》2002 | done | scheduled |
| 21 | 産声（產聲） | 《産声》2026 | done | scheduled |
| 22 | It's a wonderful world（美好的世界）*安可* | 《IT'S A WONDERFUL WORLD》2002 | done | scheduled |
| 23 | 足音 ～Be Strong（腳步聲 ～Be Strong）*安可* | 《REFLECTION》2015 | done | scheduled |
| 24 | 家族（家族）*安可* | 《産声》2026 | done | scheduled |

專輯分布（24 首／8 張，已完整列在頁底，不用改）：《産声》11、《IT'S A WONDERFUL WORLD》4、《REFLECTION》3、《重力と呼吸》2、《シフクノオト》1、《Q》1、《[(an imitation) blood orange]》1、《DISCOVERY》1。

## 5. 新增一首歌：同步更新清單與發布

1. Yo 在對話中逐首討論、定稿貼文與關鍵歌詞（AI 團隊不自行定稿）。
2. 更新 `hidden_files/setlist.json`：該首 `status` → `done`，填 `post`、`key_lines`、`note`、`post_image`、`ig_card`。
3. 製作解說插圖 → `assets/img-NN.webp`；製作 IG 卡（v2 格式：米白底、深色大字、圖上文下、右下角淡色雙色日和頭像浮水印、歌名下加中文譯名）→ `workspace/mrchildren-ig-cards/songNN.png`。
4. 更新 `index.html`：
   - 在 `section.rest` 之前加入完整的 `<article class="song" id="song-N">`（照 §2 結構；`data-track` 用 Spotify track ID；YouTube 只有官方才放；Threads 連結等 Yo 發文後再補）。
   - 在 `nav.index .index-grid` 加入該首的 `.index-item`（縮圖＋編號＋日文歌名＋中文名 · 《專輯》年份）。
   - 從 `section.rest#rest` 的清單移除該首。
   - 專輯分布圖不用改（已含 24 首）。
5. `README.md` 的「網站異動紀錄」加一筆（日期＋內容）。
6. 發布：commit 到 `main` 分支並 push（**無 build 指令**，GitHub Pages 自動部署，約 1 分鐘後生效）。驗證：開啟 https://54augu.github.io/saturday-in-the-park/ 確認新歌出現、連結正確、其餘內容未動。
7. 短網址：https://tinyurl.com/saturday-in-the-park-tp（指向 GitHub Pages，不用改）。

## 6. 其他注意事項

- 工作標準：沒有「修訂版」——對話中定稿即為成品，直接寫入並讀回驗證；「已同步／已開始同步」不算完成，看到結果才算。
- 數字先核實再發：曲序、專輯、年份、連結、計數，發出前對照來源確認，不要事後修正。
- Threads：帳號 @augu（已串接 Meta 官方 Threads API）；貼文 500 字元上限，長文拆成串；連結段落另以回覆貼在主文下（已發貼文無法編輯，發出前須先經 Yo 確認）。固定回覆文案：「還記得CD內頁的小本本嗎？ 找個時間慢慢感受吧。\nhttps://tinyurl.com/saturday-in-the-park-tp?v=2」（`?v=2` 用於略過 Meta 舊縮圖快取以顯示 `og-banner.jpg`）。第 13 首起已透過 Threads API 自動發布並回填網址。
- Facebook：Yo 的 Facebook 貼文是社團限定，不公開；網站連結以 Threads 為主。
- 信箱：網站讀者信箱 saturdayintheparktp@gmail.com；助理信箱 hiyoriyo@muse.ai（Yo 個人用，不要混用）。

## 7. 已批准的待辦（Yo 批准 2026-12-21，做完回報 Yo）

### 7.1 每首歌瀏覽追蹤（GA4 事件）

- 目的：知道哪首歌最常被看。
- 做法：**不用分頁、不用改架構、不用改文章內容。** 在 `index.html` 加一小段 JS，用 IntersectionObserver 盯著每首歌的 `<article class="song" id="song-N">`；當一首歌至少 50% 可見、持續 3 秒以上，送一次 GA4 事件 `view_song`（參數：`song_number`、song_title），每首歌每頁載入只送一次。
- GA4（G-PVSPS4723V）已裝好，`gtag` 可直接用。
- 在 GA4 後台把 `song_title` 註冊為自訂維度（或用 Explore 看），才能按歌名分組看。
- 注意：現在流量還小（一天二十幾位訪客），短期內每首數字會很薄，重點是累積；不要為了追蹤改動版面或文章。
- 完成後在 `README.md`「網站異動紀錄」加一筆，並回報 Yo。

### 7.2 開頭說明：每首解說都不短，值得慢慢讀

- 目的：告訴讀者每首歌的解說都不短，要能好好閱讀其實不易，請邊聽邊讀、一首一首慢慢來。
- 做法：在首頁歡迎詞（blockquote）附近加一句話，位置在歡迎詞之後、歌單目錄之前，或併入歡迎詞，看版面決定。
- 文案（Yo 定稿，一字不改）：「每首歌的解說都不短，別急，邊聽邊讀，一首一首慢慢來。」
- **不加每首閱讀時間**（Yo 已決定不用，閱讀時間是部落格的做法，不適合歌詞網站）。
- 完成後在 `README.md`「網站異動紀錄」加一筆，並回報 Yo。

### 7.3 回頭修第 13–24 首（文字＋圖片），照第 1–12 首的方法

- 背景：Yo 指出第 1–12 首（日和與 Yo 一首一首做出來的）比較好，第 13–24 首由團隊做的，文字較缺人味、圖片太一致化。先把方法寫進規格（§3 人味、圖片兩條），再照方法回頭修。
- 文字：每首的貼文與置頂引用補人味——照 §3 人味規則，寫心得體會，不要只寫歌詞分析。改動前先對照該首歌詞與旋律，改完給 Yo 確認再上線（不要自行定稿）。
- 圖片：每首插圖照 §3 圖片規則重做或重修——從歌詞、旋律、櫻井想表達的東西出發，角度、光源、風格每首不同，不套模板。風格可自由變化（簡單線條彩色化、普普風都可以），只要配合那首歌。
- 完成後在 `README.md`「網站異動紀錄」加一筆，並回報 Yo。
