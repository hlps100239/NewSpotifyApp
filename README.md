# Tunedesk

**重新設計的 Windows Spotify 播放器。** 用你自己的 Spotify 帳號登入，聽的還是 Spotify 的音樂、歌單和收藏，只是換上一個全新的介面：整個畫面的光和顏色跟著正在播放的封面走，歌詞一句一句亮起來，桌面上還有一顆可以放在任何地方的動態島迷你播放器。

> Tunedesk 是個人做的非官方程式，跟 Spotify 公司沒有關係。依 Spotify 開發者條款，只能自己使用、不能拿來賺錢。

**[⬇ 下載最新版](https://github.com/hlps100239/NewSpotifyApp/releases/latest)**　·　Windows 10 / 11（64 位元）　·　需要 Spotify **Premium**

![正在播放](images/now-playing.jpg)

<sub>截圖裡的歌曲、歌手、封面和歌詞都是示範用的虛構資料。</sub>

---

## 它能做什麼

| | |
|---|---|
| **跟 Spotify 帳號完全同步** | 按讚、收藏、建立和編輯播放清單，都直接寫回你的 Spotify 帳號，手機和官方 App 馬上看得到；在手機上切歌，Tunedesk 也會跟著換 |
| **直接在這台電腦播放** | 不用開官方 Spotify 就能出聲；也可以當遙控器，控制手機、喇叭或其他裝置（Spotify Connect） |
| **同步歌詞** | 歌詞來自 [LRCLIB](https://lrclib.net)，找不到時改找網易雲音樂。正在唱的那句會放大發光；點一句就跳到那裡；時間對不上可以微調或換一個版本 |
| **桌面動態島** | 一顆黑色小膠囊，可以放在螢幕上任何地方、可以置頂；滑鼠移上去展開成控制面板；選「歌詞」模式時，下面會掛著大字的桌面歌詞 |
| **全螢幕** | 任何一頁按 `F11` 都能全螢幕；在歌詞頁時只留下封面和大字歌詞 |
| **探索與搜尋** | 歌曲、藝人、專輯、播放清單、Podcast 即時搜尋；16 種心情與曲風一鍵找歌單 |
| **資料庫** | 你的播放清單、專輯、已按讚的歌曲、最近播放、你的熱門歌曲與藝人 |
| **智慧隨機（Tunedesk 版）** | 在你的播放清單或已按讚的歌曲裡，每兩首穿插一首推薦：參考風格、曲風、語言、年代和知名度（聽冷門歌手就推冷門的），大多是你還沒收的歌手；同一首歌（包括別的版本和翻唱）20 首內不會再出現。喜歡就留下，不喜歡就跳過 |
| **加入歌單、播放原版** | 不在你任何一個歌單裡的歌，旁邊都有「＋」可以直接加進歌單；正在播的是翻唱或其他版本、而你的歌單裡有原版時，會告訴你，按「播放原版」就換過去 |
| **五種語言** | 繁體中文、简体中文、English、日本語、한국어，在設定裡切換、不用重開；歌詞裡的中文會跟著介面語言顯示成繁體或簡體 |
| **Windows 整合** | 系統匣、工作列的播放按鈕和進度、鍵盤上的多媒體鍵、可以自訂的全域快捷鍵、開機自動啟動 |

### 畫面

| 歌詞 | 探索 |
|---|---|
| ![歌詞](images/lyrics.jpg) | ![探索](images/explore.jpg) |

| 設定 | 桌面動態島（歌詞模式） |
|---|---|
| ![設定](images/settings.jpg) | ![桌面動態島](images/mini-island.jpg) |

---

## 開始使用（第一次大約 10 分鐘）

### 你需要準備

- Windows 10 或 11（64 位元）
- 一個 **Spotify Premium** 帳號（免費帳號不能用，原因見下面的「常見問題」）
- 網路和一個瀏覽器

### 步驟 1：建立你自己的 Spotify 開發者 App（拿到 Client ID）

Spotify 規定第三方程式要用「開發者 App」登入。每個人都要建一個自己的，免費，只要做一次。

1. 打開 [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)，用你的 Spotify 帳號登入。第一次進去會要你同意開發者條款，有時候還要先驗證 Email。
2. 按 **Create app**，照下面填：
   - **App name**、**App description**：隨便填，例如 `Tunedesk`、`My player`
   - **Redirect URIs**：填 `http://127.0.0.1:43821/callback`，按 **Add**。要一字不差，而且是 `127.0.0.1`，**不能**寫成 `localhost`
   - **Which API/SDKs are you planning to use?**：勾 **Web API** 和 **Web Playback SDK**
   - 勾選同意條款，按 **Save**
3. 建好之後進到這個 App，打開 **Settings**，把 **Client ID**（32 個英文字母和數字）複製起來，等一下要貼進 Tunedesk。

> Client ID 是你自己的，不要貼到網路上或分享給別人。Tunedesk 只需要 Client ID，**不需要** Client secret，也不會問你的 Spotify 密碼。

### 步驟 2：下載並安裝

1. 到 [Releases](https://github.com/hlps100239/NewSpotifyApp/releases/latest) 下載 `Tunedesk.Setup.版本.exe`。
2. 執行安裝檔。因為這個程式沒有向微軟購買程式碼簽章憑證，Windows 可能會跳出藍色的「**Windows 已保護您的電腦**」：按「**其他資訊**」→「**仍要執行**」。
3. 照安裝畫面按下一步即可（可以改安裝位置）。裝好後桌面和開始功能表會有 Tunedesk。

想確認下載的檔案沒有被動過手腳：在下載資料夾開 PowerShell，執行下面的指令，把結果跟 Release 頁面上寫的 SHA-256 比對，要完全一樣。

```powershell
Get-FileHash .\Tunedesk.Setup.*.exe -Algorithm SHA256
```

### 步驟 3：第一次開啟、登入

![第一次開啟的畫面](images/first-run.png)

1. 打開 Tunedesk，會看到上面這個畫面。前兩步就是步驟 1 做過的事；第 2 步的「複製」鍵可以直接複製 Redirect URI。
2. 在第 3 步的框框貼上你的 **Client ID**，按「**用 Spotify 帳號登入**」。
3. 瀏覽器會打開 Spotify 的授權頁面，確認是你的帳號後按「**同意**」。
4. 瀏覽器顯示「**登入成功**」和「可以關掉這個分頁，回到 Tunedesk 了。」就完成了，關掉分頁、回到 Tunedesk 就能開始用。

之後開 Tunedesk 都會自動登入，不用再做一次。

### 步驟 4：開始播放

- 第一次開啟時，Tunedesk 會先下載 Spotify 播放需要的元件（Widevine），需要連網，大約幾秒到一分鐘。準備好之後，裝置清單裡會出現「**這台電腦（Tunedesk）**」。
- 到「探索」搜尋一首歌或一位歌手，按下去就會播。音量和裝置在播放鍵下面。
- 想讓聲音從手機或喇叭出來：在裝置清單選那個裝置，Tunedesk 就變成遙控器。
- 迷你播放器（動態島）在左邊導覽列，或按 `Ctrl+Shift+M`。

---

## 快捷鍵

**Tunedesk 視窗裡：** `空白鍵` 播放 / 暫停 · `Ctrl+←/→` 上一首 / 下一首 · `Shift+←/→` 倒轉 / 快轉 10 秒 · `Ctrl+↑/↓` 音量 · `Ctrl+M` 靜音 · `Ctrl+S` 隨機 · `Ctrl+R` 重複 · `Ctrl+L` 按讚 · `Ctrl+K` 快速搜尋 · `Ctrl+Shift+L` 歌詞 · `Ctrl+Shift+M` 迷你播放器 · `F11` 全螢幕 · `Alt+←/→` 上一頁 / 下一頁

**全域快捷鍵**（Tunedesk 不在前景也有效，可以在設定裡改）：`Ctrl+Alt+Shift+P` 播放 / 暫停 · `Ctrl+Alt+←/→` 上一首 / 下一首 · `Ctrl+Alt+↑/↓` 音量 · `Ctrl+Alt+Shift+L` 按讚 · `Ctrl+Alt+D` 桌面歌詞 · `Ctrl+Alt+Shift+M` 迷你播放器

---

## 常見問題

**沒有 Premium 可以用嗎？**
不行。Spotify 規定建立開發者 App 的帳號必須是 Premium；而且在電腦上播放、還有遙控播放（播放、暫停、切歌、換裝置），Spotify 都只開放給 Premium 帳號。

**登入後說沒有權限（403）？**
到 Developer Dashboard 打開你的 App →「**User Management**」，把你要登入的那個 Spotify 帳號（名字和 Email）加進去；並確認建立 App 的帳號是 Premium。開發模式的 App 最多只能給 5 個帳號使用。

**登入時瀏覽器說 Redirect URI 不對（INVALID_CLIENT / redirect_uri）？**
回 Dashboard 的 App →「Settings」檢查 Redirect URIs，必須是 `http://127.0.0.1:43821/callback`，不能有多的空白或斜線，也不能用 `localhost`。

**按了播放沒有聲音，或一直跳歌？**
先確認裝置清單選的是「這台電腦（Tunedesk）」，並看 Windows 的音量和輸出裝置。如果 Tunedesk 提示「已改成遙控模式」，代表這台電腦暫時不能直接播放，可以先選手機或其他裝置播放。剛開啟時播放元件可能還在下載，等一下再試。

**按讚或某些頁面暫時沒反應，提示稍後再試？**
Spotify 對開發模式的 App 有使用量限制，用太多會被暫停一段時間（有時好幾個小時），播放控制通常不受影響。在「設定」可以看到目前的使用量。

**別人的播放清單看不到歌曲？**
Spotify 只讓第三方程式讀取「你自己建立或共同編輯」的播放清單內容。別人的清單（例如 Spotify 官方歌單）還是可以按播放。

**為什麼沒有好友動態、DJ、Spotify 官方歌詞、Canvas 動畫、離線下載？**
Spotify 沒有開放這些功能給第三方程式。歌詞改用第三方來源，少數歌曲可能找不到或時間對不準，可以在歌詞頁「換一個版本」或微調時間。

**我可以把 Client ID 給朋友用嗎？**
建議每個人建自己的 App。如果要共用，要把朋友的帳號加進你的 App 的 User Management（最多 5 人），而且朋友也要有 Premium。

---

## 隱私

- Tunedesk 沒有自己的伺服器，不收集、不上傳任何使用資料。
- 你的歌單、收藏、播放紀錄都在你的 Spotify 帳號裡，Tunedesk 直接跟 Spotify 讀寫。
- 登入憑證用 Windows 內建的加密（DPAPI）存在你自己的電腦上（`%APPDATA%\Tunedesk`）。
- 會連線的地方只有：Spotify（登入、資料、播放）、LRCLIB 和網易雲音樂（查歌詞，只會送出歌名、歌手、專輯和長度）、Deezer（智慧隨機找相似的歌和曲風，只會送出歌曲的 ISRC 國際標準錄音代碼和歌手名字，不需要帳號），以及下載播放元件（Widevine）。

## 解除安裝

1. Windows「設定」→「應用程式」→「已安裝的應用程式」→ Tunedesk →「解除安裝」。
2. 要連設定和登入資料一起刪掉：刪除 `%APPDATA%\Tunedesk` 資料夾。
3. 要撤銷 Tunedesk 對你 Spotify 帳號的存取：到 Spotify 帳號的 [管理應用程式](https://www.spotify.com/account/apps/) 頁面，對你建立的那個 App 按「移除存取權」。

---

## English (short)

**Tunedesk** is an unofficial, redesigned Spotify player for Windows 10/11. It needs **Spotify Premium** and your own free Spotify developer app:

1. At the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), **Create app** with Redirect URI `http://127.0.0.1:43821/callback` (exactly; `127.0.0.1`, not `localhost`) and tick **Web API** and **Web Playback SDK**. Copy the **Client ID** from the app's Settings.
2. Download the installer from [Releases](https://github.com/hlps100239/NewSpotifyApp/releases/latest). If Windows SmartScreen appears, choose *More info → Run anyway*.
3. Open Tunedesk, paste the Client ID, click the login button and approve in your browser.

The interface is available in English (Settings → Language). Personal, non-commercial use only, as Spotify's developer terms require. Not affiliated with Spotify.
