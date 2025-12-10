產品需求文檔 (PRD) 與邏輯分析報告。
第一部分：產品價值與功能介紹
1. App 的核心功能與價值
核心功能：這是一個「網頁容器 (Web Container)」，能將任何靜態 HTML 代碼封裝成一個看起來像原生 App 的應用程式。
核心價值：「賦能與自定義」。讓不懂 App 開發的使用者，也能將自己寫的（或是 AI 生成的）HTML 工具，以全螢幕、無瀏覽器網址列的方式在手機上運行，並且擁有自訂的桌面圖示。
2. App 解決的問題
解決「瀏覽器干擾」：一般用手機瀏覽器跑 HTML 工具會有網址列、工具列，佔用空間且容易誤觸跳出，缺乏「App 感」。
解決「開發門檻高」：開發一個原生 App 並上架需要付費開發者帳號、審核時間及繁雜的技術，此工具提供了「零成本、秒級部署」的替代方案。
解決「客製化需求」：使用者希望桌面上的工具圖示是自己喜歡的圖片，而非網站預設的 Logo。
3. 主要使用流程（簡潔步驟）
設定外觀：在瀏覽器打開網頁，上傳喜歡的圖片作為 App 圖示。
加入主畫面：依照指示將網頁「加入主畫面」（Add to Home Screen）。
注入靈魂：從桌面點擊新產生的圖示打開 App，貼上 HTML 代碼或上傳 .html 檔案。
開始使用：點擊儲存，App 瞬間變身為你設定的工具，全螢幕運行。
4. 使用者角度的優點與賣點
極致輕量：無需下載數十 MB 的安裝包，這只是一個幾 KB 的網頁。
高度隱私：所有代碼與圖片都儲存在手機本地 (LocalStorage)，不會上傳伺服器，斷網也能用。
沈浸體驗：採用 iOS 26 風格的毛玻璃 UI，支援全螢幕顯示 (Standalone Mode)，視覺體驗極佳。
防呆機制：內建「隱藏重置功能」（左上角連點三下），防止因為寫入錯誤代碼導致 App 當機無法修復。
5. App 介紹文（給一般使用者）
【Web Container】由你定義的專屬 App 容器
曾經寫好了一個實用的 HTML 小工具，或用 AI 生成了一個計算機，卻只能在充滿雜亂網址列的瀏覽器裡使用嗎？
Web Container 是一個黑科技「空殼 App」，它把創造權交還給你。只需三步：上傳圖示、加入主畫面、貼上代碼，你的 HTML 瞬間變身為手機桌面上的一個原生 App。支援全螢幕運行、斷網使用，且資料完全儲存在你手機裡。
不再受限於商店，現在就讓你的創意在手機上完美運行！
第二部分：App 使用邏輯與流程圖
1. 使用者旅程 (User Journey)
階段一：配置 (Browser Mode)
使用者透過連結進入網頁。
使用者上傳圖片，網頁即時生成 PWA 需要的 Manifest 與 Icon。
使用者依照引導，將網頁加入主畫面。
(此階段鎖定 HTML 輸入功能，強制引導安裝)。
階段二：初始化 (Standalone Mode - 首次)
使用者從桌面點擊 App 圖示進入。
App 偵測到已安裝，解鎖 HTML 輸入介面。
使用者貼上代碼或上傳檔案。
按下「Save & Launch」。
階段三：運行 (Standalone Mode - 日常)
App 讀取本地儲存的代碼。
透過 Iframe 全螢幕渲染工具。
(如需修改) 使用者觸發隱藏重置開關，回到階段二。
2. App 內部流程圖邏輯
該 App 的運作核心在於狀態偵測與本地存儲的交互。
輸入 (Input)：
圖片檔案 (Image File) -> 轉為 Base64 字串。
網頁原始碼 (HTML String) -> 純文字。
處理 (Process)：
環境判斷：檢查 display-mode: standalone。
PWA 註冊：動態生成 manifest.json 與註冊 sw.js (Service Worker) 以支援離線與圖示顯示。
資料持久化：使用 localStorage 存取 my_pwa_icon 和 my_pwa_html。
渲染機制：將 HTML 字串轉為 Blob URL，賦予給 iframe src，實現沙盒隔離運行。
輸出 (Output)：
瀏覽器模式：顯示配置 UI。
App 模式：顯示全螢幕的使用者自定義工具。
3. 模組連接關係
Icon Manager：負責接收圖片 -> 更新 <link rel="apple-touch-icon"> 與 <link rel="manifest"> -> 確保「加入主畫面」時圖示正確。
Mode Detector：負責切換 UI。若是瀏覽器，顯示「安裝教學」；若是 App，顯示「代碼編輯器」或「執行畫面」。
Storage Engine：作為中樞，負責在瀏覽器模式（存圖示）與 App 模式（讀圖示、存讀代碼）之間傳遞資料。
Emergency Reset：獨立監聽模組，掛載於最上層，攔截點擊事件以觸發重置。
4. 邏輯流程圖 (Mermaid Chart)
code
Mermaid
graph TD
    A[使用者打開網頁] --> B{檢查顯示模式}
    
    %% 瀏覽器模式路徑
    B -- Browser Mode --> C[顯示配置介面]
    C --> D[使用者上傳圖示]
    D --> E[轉換 Base64 並存入 LocalStorage]
    E --> F[動態更新 Manifest 和 Apple Touch Icon]
    F --> G[顯示安裝教學 iOS/Android]
    G --> H((使用者點擊加入主畫面))
    
    %% App 模式路徑
    B -- Standalone Mode --> I{檢查是否有已存 HTML?}
    
    %% 首次進入 App
    I -- 無資料 --> J[顯示代碼載入介面]
    J --> K[使用者貼上代碼 / 上傳檔案]
    K --> L[點擊 Save & Launch]
    L --> M[存入 LocalStorage]
    M --> N[重新整理頁面]
    
    %% 日常使用 App
    I -- 有資料 --> O[隱藏配置介面]
    O --> P[讀取 LocalStorage HTML]
    P --> Q[轉換為 Blob URL]
    Q --> R[Iframe 全螢幕渲染 App]
    
    %% 重置機制
    R --> S{左上角點擊 3 次?}
    S -- Yes --> T[彈出確認視窗]
    T -- 確認重置 --> U[清除 HTML 資料]
    U --> N
    S -- No --> R