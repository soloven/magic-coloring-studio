# 魔術不超線著色本（Magic Coloring Studio）

完全離線、零外部網路依賴的 HTML5 互動著色繪圖遊戲，支援電腦、手機與平板瀏覽器，並可安裝為離線 PWA App。

## 線上遊玩（GitHub Pages）
- https://soloven.github.io/magic-coloring-studio/

## 安裝為離線 PWA App
- **Android Chrome / Edge**：開啟上方網址後，點擊頂部列「📲 安裝 App」（或瀏覽器選單 →「安裝應用程式」／「加到主畫面」）。
- **電腦 Chrome / Edge**：點擊網址列右側的「安裝」圖示或頂部列「📲 安裝 App」。
- **iPhone / iPad Safari**：開啟上方網址後，點擊底部分享按鈕 →「加入主畫面」。

## 功能特色
- **雙層分離與鎖定線稿**：`colorCanvas`（唯一可繪製／擦除層）、`strokeTempCanvas`（即時筆觸預覽裁切層）與最上層純黑線稿鎖定層 `lineCanvas`（`pointer-events: none`）。
- **BFS 智慧不超線鎖定**：下筆瞬間以迭代式 `Int32Array` BFS 計算單一封閉區域並向黑線邊緣適度擴張 `1px`，油漆桶、畫筆、蠟筆、噴槍與橡皮擦皆受區域遮罩保護不超線。
- **檢視縮放與平移模式**：支援 `100% ~ 400%` 縮放、拖曳平移與滾輪／雙指縮放，切回繪圖模式仍精準換算座標，方便替細小區域上色。
- **離線拍照描繪物體外框線**：支援手機後鏡頭拍照、相簿選圖與安全環境下的即時預覽，內建「物體外框線（Box Blur + Sobel）」與「翻拍線稿掃描（局部自適應二值化）」雙模式、雜點去除與**外框強效封閉（加粗並自動連接 2px 內小缺口）**。
- **內建 55 張閉合向量圖案與自動存檔**：分為可愛動物、海洋與自然、交通與太空、美食甜點、童話與生活 5 大分類（支援分類篩選與快取縮圖）；附收合式工具箱、純 Canvas 2D 調色盤、Web Audio 輕觸音效、PNG 匯出與 `localStorage` 自動存檔。

## 離線單檔使用
也可直接下載並開啟 [magic-coloring-studio.html](./magic-coloring-studio.html) 離線遊玩（`file://` 模式會自動改用動態圖示與 Blob Manifest）。
