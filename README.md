<p align="center">
  <img src="docs/images/logo.png" width="128" alt="YAUDIO">
</p>

<h1 align="center">YAUDIO</h1>

<p align="center">
  <b>YouTube 與 Spotify，一鍵存成音樂和影片</b><br>
  無廣告・無追蹤・介面簡單，給家人也能輕鬆使用
</p>

<p align="center">
  <a href="https://github.com/eric20070817-code/YAUDIO/releases/latest"><b>⬇ 下載最新版</b></a>
  ・Windows 10 / 11
</p>

---

![YAUDIO 主畫面](docs/images/screenshot-download.png)

## ✨ 特色

- **貼上連結，按下載，就好了**：不用註冊、沒有廣告、不會跳出奇怪的視窗
- **YouTube**：影片、Shorts、整份播放清單都可以
- **Spotify**：貼上歌曲、專輯或歌單連結，自動找到同一首歌，並附上封面、歌名、歌手、專輯
- **高音質**：MP3 320kbps，也有 WAV、FLAC、Apple 無損
- **iPhone 友善**：AAC、Apple 無損、一鍵做成 iPhone 鈴聲、存進相簿的 iPhone 相容影片
- **480p 到 4K**：影片畫質自己選
- **自動更新**：有新版本時會詢問，按一下就自動更新

## 📥 下載與安裝

1. 到 [**Releases**](https://github.com/eric20070817-code/YAUDIO/releases/latest) 下載 **`YAUDIO-Setup.exe`**
2. 點兩下執行，一路按「下一步」
3. 桌面會出現 YAUDIO 圖示，打開就能用

> **出現藍色「Windows 已保護您的電腦」？**
> 這是因為軟體沒有購買付費的數位簽章，不是病毒。請按 **「其他資訊」→「仍要執行」**。

> **第一次打開**會自動下載需要的工具，約 1 分鐘，請保持網路連線。左下角出現綠色「已就緒」就可以開始用。

## 🎵 怎麼用

| 步驟 | 做什麼 |
|:---:|---|
| 1 | 在 YouTube 或 Spotify 複製網址 |
| 2 | 打開 YAUDIO（會自動貼上），或按「貼上」 |
| 3 | 選「音樂」或「影片」，不確定就用預設的 MP3 / MP4 |
| 4 | 按「下載」，完成後檔案在「下載 › YAUDIO」資料夾 |

<table>
  <tr>
    <td width="50%"><img src="docs/images/screenshot-spotify.png" alt="Spotify 下載"><p align="center">貼上 Spotify 連結，自動附封面與歌名</p></td>
    <td width="50%"><img src="docs/images/screenshot-queue.png" alt="下載清單"><p align="center">下載清單：進度、速度、一鍵播放</p></td>
  </tr>
</table>

## 🎚 支援格式

**音樂**

| 格式 | 適合 |
|---|---|
| MP3 高音質（320kbps） | 手機、電腦、車上都能聽（推薦） |
| AAC | iPhone、Apple Music，檔案最小 |
| Apple 無損（ALAC） | iPhone、Mac 上最好的音質 |
| WAV 無損 | 保留原始音質、剪輯用 |
| FLAC 無損 | 保留原始音質又省空間 |
| iPhone 鈴聲（M4R） | 自動剪在 40 秒內，直接設成鈴聲 |

**影片**：MP4、iPhone 相容（存進相簿）、MOV（Mac 剪輯）、MKV（原始畫質）
**畫質**：480p、720p、1080p、2K、4K

## 🧰 其他實用功能

- 一次貼上多個連結，依序下載；也可以從瀏覽器直接把連結拖進視窗
- 只下載影片中的某一段（輸入開始、結束時間）
- 中文字幕
- 下載紀錄：搜尋、點一下就播放
- Spotify 歌單備份：CSV（Excel 能開）與 M3U8 播放清單
- 下載完成通知、下載中不讓電腦睡著
- 錯誤訊息用白話說明，可以重試的會自動重試
- 下載元件每天自動更新，YouTube 改版也能繼續用
- 全螢幕時介面自動放大

![設定頁](docs/images/screenshot-settings.png)

## ❓ 常見問題

<details>
<summary><b>顯示「私人影片，無法下載」</b></summary>

這部影片設為私人、會員限定或有年齡限制，無法下載。
</details>

<details>
<summary><b>本來可以下載，突然都失敗</b></summary>

YouTube 偶爾會改版。到「設定」按「立即更新」，更新下載元件後再試一次。
</details>

<details>
<summary><b>「無損」音質會比原本好嗎？</b></summary>

不會。無損會完整保留來源的音質，但不會比來源更好。一般聽歌用 MP3 就很夠了。
</details>

<details>
<summary><b>Spotify 的歌是從哪裡下載的？</b></summary>

YAUDIO 只從 Spotify 讀取歌名、歌手和封面，音樂本身是從 YouTube 找同一首歌下載。極少數情況可能找到不同版本（例如現場版）。
</details>

<details>
<summary><b>怎麼移除？</b></summary>

開始功能表 → YAUDIO → 解除安裝。已經下載的音樂和影片不會被刪除。
</details>

## 🔒 隱私

YAUDIO 不收集任何資料、沒有帳號、沒有廣告。只會連線到你貼上的網站，以及 GitHub（檢查更新）和下載工具的官方來源。

## 🛠 技術

| 部分 | 使用 |
|---|---|
| 介面 | HTML / CSS / JavaScript（Microsoft Edge WebView2） |
| 程式 | C#（.NET Framework 4.8） |
| 下載 | [yt-dlp](https://github.com/yt-dlp/yt-dlp) |
| 轉檔 | [FFmpeg](https://ffmpeg.org/) |
| 安裝程式 | [NSIS](https://nsis.sourceforge.io/) |

## ⚠️ 使用聲明

請只下載你有權使用的內容，並遵守 YouTube、Spotify 及當地法律的相關規定。本軟體僅供個人學習與備份使用。

---

<p align="center">Made with ❤️ by <a href="https://github.com/eric20070817-code">YAOCHING</a></p>
