# 川魚堂｜等鍋滾的 3 分鐘

> 熬一鍋湯要很久，等鍋滾只需要一場小挑戰。

為 **川魚堂 藥膳火鍋** 打造的單頁式純前端互動小遊戲，無須自建傳統資料庫，所有玩家來訪次數、郵戳時間與雙圖鑑收集進度皆儲存於瀏覽器 `localStorage`，支援手機直式瀏覽與 9:16 IG 限動郵票收藏卡分享。

## 線上展示連結（Demo）

- **玩家小遊戲展示**：`https://sirius5acma.github.io/chuanyutang-3min/`
- **免寫程式｜雙圖鑑與題庫管理示範（Demo）**：`https://sirius5acma.github.io/chuanyutang-3min/editor.html`

> [!IMPORTANT]
> **部署與權限說明（目前 GitHub Pages 僅供展示）**  
> 本專案目前部署於 **GitHub Pages**，並一併開放 `editor.html` 頁面，**僅為了展示「不需改寫程式碼即可擴充酒酒圖鑑、美食圖鑑與題目」的操作流程**（該頁面為純前端產生器，無法直接寫入伺服器）。  
> **正式投入營運上線時，強烈建議改部署至 Vercel**，並將後台編輯頁移出公開路徑或加上權限保護，避免任何外部訪客開啟。

## 正式上線部署建議：改用 Vercel

1. **搭配 Private 私有倉庫保護程式碼與素材**：GitHub Pages 免費方案僅支援公開倉庫；改用 **Vercel** 可直接連結 Private 私有倉庫並自動部署，兼顧安全與維護便利性。
2. **為管理後台加上權限保護（不對外公開）**：
   - 本專案已將雙圖鑑與題庫抽離為獨立資料檔 [`data/cards.json`](./data/cards.json) 與 [`data/questions.json`](./data/questions.json)，圖片放於 [`images/`](./images/)。
   - 上線至 Vercel 後，可將編輯工具改為受 **Vercel Password Protection / 帳密登入驗證** 保護的獨立管理頁，或直接串接 **Notion / Airtable / Google Sheets** 等私有內容管理工具，讓授權人員免寫程式就能安全更新卡片與題目。
3. **自訂網域與全球 CDN**：自動配置 HTTPS，並可綁定店內專屬短網域印成桌上 QR Code。

## 專案結構

- `index.html`：主互動網頁（Style B 溫潤宣紙介面、不限時深夜問答、動態郵戳 9:16 票根收藏卡與一鍵匯出 PNG、酒酒×美食雙圖鑑郵票冊、每營業日凌晨 04:00 換日計次）
- `editor.html`：免寫程式視覺化雙圖鑑／題庫管理示範頁（僅供 Demo 展示，正式上線請移至受保護環境）
- `data/cards.json`：雙圖鑑資料（`collection: "jiujiu"` 酒酒值班冊 8 張＋`collection: "food"` 深夜美食帖 6 張，增減卡片會自動適配總數）
- `data/questions.json`：深夜趣味情境題庫（每次開局隨機抽取 3 題不重複題目）
- `images/`：卡面照片素材（`placeholder-cat.jpg` 與 `placeholder-food.jpg` 皆附頂部「佔位專用」浮水印，正式上線時替換為各張實拍照即可）

## 門市資訊

- **川魚堂 藥膳火鍋**
- 營業時間：`17:00–01:00`（週三公休）
- 交通位置：秀朗橋站 2 號出口
- Instagram：`@riverfishsugar`
