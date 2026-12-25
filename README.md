# 蘇家萱的作品集

## 上傳到 GitHub 的資料夾結構

請將解壓縮後的所有檔案與資料夾，一起放在 GitHub Repository 根目錄。結構如下：

- `index.html`：首頁
- `gallery.html`：作品分類與作品展示
- `style.css`：網站樣式
- `script.js`：選單、圖片檢視等互動
- `images/`：十張作品圖片，圖片直接放在這個資料夾內
- `videos/`：動畫影像 MP4，影片直接放在這個資料夾內

## 圖片檔名（請完全照打）

色彩學：
- `color-01.jpg`
- `color-02.webp`

多媒材：
- `mixed-01.jpg`
- `mixed-02.jpg`

數位繪畫：
- `publishing-01.jpg`
- `publishing-02.webp`
- `publishing-03.webp`
- `publishing-04.webp`

素描：
- `sketch-01.webp`
- `sketch-02.webp`

圖片要直接放進 `images`，不要再多建立一層資料夾。副檔名也要一致（例如 `.jpg` 不可以改成 `.png`，除非同時修改 `gallery.html` 裡的路徑）。

## 動畫影像影片檔名

把 MP4 直接放進 `videos` 資料夾，四個位置已經預先設定：

- `video-01.mp4`（已放入收到的第一部影片）
- `video-02.mp4`
- `video-03.mp4`
- `video-04.mp4`

之後只要把影片放進 `videos` 資料夾，並改成對應檔名即可。網站使用內建影片播放器，支援播放、音量及全螢幕。請使用 MP4 格式，並保留聲音軌。

## GitHub Pages 部署

1. 解壓縮 ZIP。
2. 將裡面的所有檔案、`images` 資料夾及 `videos` 資料夾一起上傳到 Repository 根目錄。
3. 選擇覆蓋舊版同名檔案。
4. 到 Settings → Pages。
5. Build and deployment 選擇 Deploy from a branch。
6. 選擇 `main` 與 `/(root)`，按 Save。

注意：資料夾名稱、檔案名稱及副檔名必須完全一致，GitHub Pages 的路徑會區分大小寫。
