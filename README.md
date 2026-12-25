# 川魚堂｜等鍋滾的 3 分鐘

> 熬一鍋湯要很久，等鍋滾只需要一場小挑戰。

為 **川魚堂 藥膳火鍋** 打造的單頁式純前端互動小遊戲，無須自建傳統資料庫，所有玩家來訪次數、郵戳時間與雙圖鑑收集進度皆儲存於瀏覽器 `localStorage`，支援手機直式瀏覽與 9:16 IG 限動郵票收藏卡分享。

![川魚堂｜等鍋滾的 3 分鐘 三欄總覽](./report-assets/report1-cover-16x9.png)

## 線上展示連結（Demo）

- **玩家小遊戲展示**：https://sirius5acma.github.io/chuanyutang-3min/
- **免寫程式｜雙圖鑑與題庫管理示範（Demo）**：https://sirius5acma.github.io/chuanyutang-3min/editor.html

> [!IMPORTANT]
> **部署與權限說明（目前 GitHub Pages 僅供展示）**  
> 本專案目前部署於 **GitHub Pages**，並一併開放 `editor.html` 頁面，**僅為了展示「不需改寫程式碼即可擴充酒酒圖鑑、美食圖鑑與題目」的操作流程**（該頁面為純前端產生器，無法直接寫入伺服器）。  
> **正式投入營運上線時，強烈建議改部署至 Vercel**，並將後台編輯頁移出公開路徑或加上權限保護，避免任何外部訪客開啟。

---

## 顧客體驗與品牌價值循環

![顧客體驗與品牌價值循環流程](./report-assets/flow-experience.png)

---

## 核心介面展示

### 1. 首頁雙郵票入口 × 不限時深夜趣味問答
- 採用 **Style B 溫潤宣紙・當代台式漢方茶館** 美學，以貓貓與美食雙郵票層疊作為視覺入口。
- 移除了容易帶來壓迫感的倒數計時與自動跳題，讓客人在等鍋滾的 3 分鐘內悠閒閱讀川魚堂冷知識（無牛油麻辣、限量 20 鍋、原型菜盤、凌晨 01:00 營業）。
- 來訪次數採 **每營業日（凌晨 04:00 換日）計 1 次**，當晚仍可無限再玩抽卡。

![首頁入口與不限時深夜問答解析](./report-assets/screen-quiz-and-home.png)

### 2. 9:16 動態郵戳收藏卡（酒酒墨綠 × 美食暖銅）
- 融合 **台式郵票齒孔相框＋即時動態圓形郵戳＋復古票根撕口底部**，`SR / SSR` 搭配灑金宣紙金箔點綴。
- 抽卡當下自動抓取本地日期與時間蓋進圓形郵戳，並支援純前端一鍵匯出 9:16 高解析 PNG 分享至 IG 限動（`@riverfishsugar`）。

![9:16 動態郵戳收藏卡對比](./report-assets/screen-cards-dual.png)

### 3. 雙圖鑑郵票冊（🐾 酒酒值班冊 × 🍲 深夜美食帖）
- 共 14 張初始卡片（酒酒 8 張＋美食 6 張），每張已解鎖卡片皆永久保留獲得當下的郵戳日期與時間，點開可重新檢視大卡與存圖。

![雙圖鑑郵票冊分冊收錄](./report-assets/screen-collection-dual.png)

### 4. 免寫程式雙圖鑑與題庫擴充工具（Demo 示範）
- 所有卡片與題庫資料抽離為 [`data/cards.json`](./data/cards.json) 與 [`data/questions.json`](./data/questions.json)，圖片放於 [`images/`](./images/)，透過視覺化表單即可新增卡片、即時預覽並匯出 JSON。

![免寫程式雙圖鑑與題庫管理示範後台](./report-assets/screen-editor.png)

---

## 開發迭代歷程（v1 → v4）

![v1 暗黑版與最終版 Style B 宣紙雙郵票 Before / After 對比](./report-assets/before-after-v1-vs-final.png)

![v1 到 v4 產品迭代演進歷程](./report-assets/flow-iteration.png)

---

## 正式上線部署建議：改用 Vercel

1. **搭配 Private 私有倉庫保護程式碼與素材**：GitHub Pages 免費方案僅支援公開倉庫；改用 **Vercel** 可直接連結 Private 私有倉庫並自動部署，兼顧安全與維護便利性。
2. **為管理後台加上權限保護（不對外公開）**：上線至 Vercel 後，可將編輯工具改為受 **Vercel Password Protection / 帳密登入驗證** 保護的獨立管理頁，或直接串接 **Notion / Airtable / Google Sheets** 等私有內容管理工具，讓授權人員免寫程式就能安全更新卡片與題目。
3. **可選「限店內遊玩」機制**：正式營運可透過 Vercel 環境開關啟用 **店內桌牌動態 QR Code / NFC** 或 **GPS 地理圍欄＋櫃檯今日暗號備案**，讓店外僅能瀏覽圖鑑、入座點鍋才能抽卡。

---

## 門市資訊

- **川魚堂 藥膳火鍋**
- 營業時間：`17:00–01:00`（週三公休）
- 交通位置：秀朗橋站 2 號出口
- Instagram：`@riverfishsugar`
