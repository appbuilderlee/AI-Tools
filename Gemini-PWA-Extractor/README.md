📱 產品需求文檔 (PRD) - Gemini PWA Extractor
1. App 的核心功能與價值
核心功能：這是一個「代碼拆分與打包工具」。它能識別並提取出整合在單一 HTML 檔案中的虛擬檔案（如 manifest.json 和 sw.js），並將其自動打包成符合標準 PWA 結構的 ZIP 壓縮包。
核心價值：「AI 代碼落地化」。Gemini 等 AI 通常只能輸出單一對話框的代碼，此工具填補了「AI 生成代碼」到「實際部署上線」之間的技術鴻溝，讓不懂程式結構的用戶也能一鍵獲得可部署的檔案。
2. App 解決嘅問題
解決「檔案結構混亂」：AI 生成的 PWA 代碼通常混在一起，用戶不知道如何拆分 sw.js 或 manifest.json，導致部署後無法安裝。
解決「Prompt 門檻」：用戶不知道該如何精準指令 AI 生成符合標準的 PWA 代碼。此 App 直接提供標準化 Prompt。
解決「部署繁瑣」：原本需要手動建立資料夾、存檔、改名的過程，現在縮減為「貼上 -> 下載」。
3. 主要使用流程（簡潔步驟）
獲取指令：在 Step 1 點擊「複製指令」，將標準化的 PWA 需求發送給 Gemini。
生成與貼上：將 Gemini 回傳的完整 HTML 代碼複製，貼入 App 的 Step 2 輸入框。
打包下載：點擊「提取並下載 ZIP」，獲得整理好的專案包。
拖曳部署：依照 Step 3 指引，將解壓後的資料夾拖入 Netlify Drop 完成上線。
4. 使用者角度嘅優點與賣點
零代碼基礎友好：使用者不需要懂什麼是 Service Worker，只需要會複製貼上。
標準化輸出：強制規範 AI 的輸出格式，大幅降低 PWA 安裝失敗的機率。
隱私安全：所有解析與打包過程都在瀏覽器本地（Client-side）完成，代碼不會上傳至任何伺服器。
一站式體驗：從 Prompt 提供到部署教學，形成完整的操作閉環。
5. App 介紹文（給一般使用者）
【Gemini PWA Extractor】讓 AI 寫的 App，一秒變現成真！
你用 Gemini 寫好了一個網頁工具，卻不知道怎麼把它變成手機上真正的 App？
這是專為 AI 創作者打造的「部署神器」。我們解決了最麻煩的檔案處理問題——你只需要複製我們提供的指令給 AI，然後將生成的代碼貼回來，這個工具就會自動幫你拆分檔案、配置 PWA 設置，並打包成一個隨時可上線的 ZIP 包。
搭配 Netlify 免費部署，從對話框到手機主畫面，只需 3 分鐘。無需懂程式，創意即刻落地！
⚙️ App 邏輯與流程分析報告
1. 使用者旅程 (User Journey)
啟動階段：使用者打開網頁，切換語言（中/英），閱讀標題了解工具用途。
交互階段 (Prompt)：使用者在 Step 1 複製預設 Prompt，切換視窗至 Gemini 進行對話生成。
處理階段 (Extract)：使用者帶著生成好的代碼回到 Step 2，貼上並點擊下載。
交付階段 (Deploy)：瀏覽器下載 ZIP 檔，使用者解壓後，點擊 Step 3 的連結前往 Netlify 進行最終部署。
2. App 內部流程圖邏輯
此 App 是一個典型的 I-P-O (Input-Process-Output) 系統，完全在前端運作。
輸入 (Input)：
使用者剪貼簿中的 HTML 字串（由 Gemini 生成）。
處理 (Process)：
DOM 解析：使用 DOMParser 將字串轉為虛擬 DOM。
特徵識別：搜尋所有帶有 type="text/file" 且包含 data-filename 屬性的 <script> 標籤。
數據清洗：提取 Script 內容，針對 manifest.json 自動修正 start_url 路徑。
主體重構：移除上述特殊 Script 標籤，保留純淨的 HTML 結構。
壓縮打包：呼叫 JSZip 庫，建立虛擬資料夾，將 index.html、manifest.json、sw.js 寫入。
輸出 (Output)：
生成二進制 Blob 物件，觸發瀏覽器下載 .zip 檔案。
3. 模組連接關係
Prompt Module (Step 1)：
功能：提供標準化輸入。
連接：其輸出的 Prompt 決定了 Step 2 能否正確解析。這是邏輯的起點。
Parser Engine (Core)：
功能：核心解析器。
連接：接收 Step 2 的 textarea 輸入，依賴 JSZip 庫進行輸出。若解析不到特定標籤，會回傳錯誤訊息至 UI。
UI Controller：
功能：管理語言切換 (I18N)、狀態顯示（成功/失敗訊息）、複製回饋。
連接：貫穿整個 App，確保用戶知道當前發生什麼事。
4. 邏輯流程圖 (Mermaid Chart)
code
Mermaid
graph TD
    Start[使用者打開 App] --> UI_Init[初始化 UI / 載入語言包]
    
    subgraph Step 1: 獲取指令
    UI_Init --> CopyPrompt[使用者點擊複製 Prompt]
    CopyPrompt --> UserToAI[使用者前往 Gemini 生成代碼]
    end
    
    subgraph Step 2: 處理代碼
    UserToAI --> PasteCode[使用者貼上 HTML 代碼]
    PasteCode --> ClickDownload[點擊提取下載]
    ClickDownload --> CheckInput{檢查輸入是否為空?}
    
    CheckInput -- 是 --> ErrorMsg[顯示錯誤提示]
    CheckInput -- 否 --> DOMParse[執行 DOMParser 解析 HTML]
    
    DOMParse --> FindScripts{尋找嵌入式 Script?}
    FindScripts -- 沒找到 --> ConfirmRaw[提示：未發現 PWA 文件，是否僅下載 HTML?]
    FindScripts -- 找到 --> ExtractFiles[提取 manifest.json / sw.js]
    
    ExtractFiles --> CleanHTML[移除 Script 標籤，保留純淨 HTML]
    CleanHTML --> ZipPack[JSZip 打包所有檔案]
    ConfirmRaw --> ZipPack
    end
    
    subgraph Step 3: 交付
    ZipPack --> GenBlob[生成 Blob 物件]
    GenBlob --> TriggerDL[觸發瀏覽器下載 .zip]
    TriggerDL --> ShowDeploy[顯示 Netlify 部署指引]
    end