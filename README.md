# AI 智慧物流路徑優化系統

以自然語言描述配送任務，系統會使用 **Gemini** 擷取訂單與車輛資料、將地址轉成座標，再交由 **Google Route Optimization API** 依車輛載重等限制安排配送順序。結果會顯示在 Streamlit 網頁介面，包含配送站點、預估時間、地圖和 Google Maps 導航連結。

> **重要：**這個專案不只需要 Gemini API。完整路線規劃還需要 Google Maps Geocoding API 金鑰，以及啟用 Route Optimization API 並完成身分驗證的 Google Cloud 專案。

## 功能一覽

- 以自然語言輸入車輛、貨物、地址、載重和時間等配送需求。
- 使用 Gemini 將文字轉成結構化訂單與車輛資料。
- 使用 Google Maps Geocoding API 將地址轉換為經緯度。
- 使用 Google Route Optimization API，依載重與時間限制規劃路線；目前每個配送點固定停留 30 分鐘，預設出發時間為台灣時間 08:30。
- 在 Streamlit 顯示行程、地圖、距離與 Google Maps 導航連結。

## 系統流程

```mermaid
flowchart LR
    A[輸入配送需求] --> B[Gemini 擷取訂單與車輛資料]
    B --> C[Geocoding API 地址轉座標]
    C --> D[Route Optimization API 規劃路線]
    D --> E[Streamlit 顯示行程與地圖]
    D --> F[產生 Google Maps 導航連結]
```

## 專案檔案

| 檔案 | 功能 |
| --- | --- |
| `app.py` | Streamlit 網頁入口；接收配送需求、呼叫各服務，並顯示路線、地圖與結果。 |
| `main.py` | 命令列流程入口；輸入配送描述後執行解析、地理編碼及路線規劃。 |
| `extractor.py` | 使用 LangChain 和 Gemini，將自然語言需求擷取為結構化資料。 |
| `geocoder.py` | 使用 Google Maps Geocoding API，將地址轉換為經緯度。 |
| `optimizer.py` | 組合車輛和配送資料，呼叫 Google Route Optimization API。 |
| `models.py` | 定義 Pydantic 資料模型，描述並驗證訂單、車輛和出發時間欄位。 |
| `check.py` | 舊版 Gemini 模型清單測試腳本；不是 Web 主流程的一部分。 |
| `requirements.txt` | Python 套件與版本清單。 |
| `.env.example` | 環境變數範本，只含佔位文字；複製成 `.env` 後填入自己的設定。 |
| `.gitignore` | 排除 `.env`、服務帳戶憑證、Python 快取等本機檔案，避免誤提交。 |
| `README.md` | 專案介紹、設定方式與使用說明。 |

## 開始使用

### 事前需求

- Python 3.10 或更新版本。
- Google Cloud 專案與已連結的帳單帳戶。
- Gemini API 金鑰。
- Google Maps Geocoding API 金鑰。
- 用於呼叫 Route Optimization API 的 Google Cloud 憑證。

Google Maps Platform 和 Route Optimization API 的費用及免費額度依 Google 的方案和使用量而定。使用前請查看官方計價資訊並設定預算或配額；Gemini API 的可用額度也請以 Google AI Studio 顯示為準。

### 1. 建立 Google Cloud 專案並啟用帳單

1. 前往 [Google Cloud Console](https://console.cloud.google.com/) 並登入 Google 帳號。
2. 從上方專案選單建立新專案，或選取要使用的既有專案。
3. 前往 [帳單頁面](https://console.cloud.google.com/billing)，將專案連結至有效的帳單帳戶。
4. 前往「API 和服務」→「程式庫」，啟用 **Route Optimization API** 和 **Geocoding API**。

**驗證：**上方專案選單顯示目標專案，帳單頁面顯示已連結帳單，兩個 API 的頁面顯示已啟用。

> 本專案只用 Geocoding API 取得地址座標；Route Optimization API 使用 Google Cloud OAuth 憑證。除非你另外擴充功能，否則不需要為本專案啟用 Maps JavaScript API、Routes API 或 Places API。

### 2. 設定 Google Cloud 憑證

Route Optimization API 使用 OAuth，不是 Google Maps API 金鑰。呼叫 API 的使用者或服務帳戶需要目標專案上的適當權限。

1. 在 Google Cloud Console 搜尋「IAM 與管理」→「服務帳戶」，確認目前選取的是正確專案。
2. 建立服務帳戶，並依照[官方 Route Optimization API 設定指南](https://developers.google.com/maps/documentation/route-optimization/cloud-setup)授予必要權限。一般呼叫 `OptimizeTours` 可使用 **Route Optimization Editor**（`roles/routeoptimization.editor`）；遵循最小權限原則，不要直接授予 Owner。
3. 本機開發可使用 Application Default Credentials（ADC）：安裝 Google Cloud CLI 後執行：

   ```sh
   gcloud auth application-default login
   ```

4. 若環境不能使用 ADC，再到服務帳戶的「金鑰」分頁建立 JSON 金鑰，下載後妥善保管。不要把金鑰提交到 GitHub；將 `GOOGLE_APPLICATION_CREDENTIALS` 設為該檔案的本機完整路徑。

**驗證：**服務帳戶出現在目標專案的清單中，並具有 Route Optimization API 所需角色。若建立 JSON 金鑰，確認瀏覽器已下載檔案，且「金鑰」分頁顯示啟用中的金鑰；檔案只保存在受信任的本機或秘密管理服務。

### 3. 取得 Gemini API 金鑰

1. 前往 [Google AI Studio](https://aistudio.google.com/)。
2. 開啟 **Dashboard → Projects**。若要使用既有 Google Cloud 專案，先選 **Import projects** 匯入該專案。
3. 開啟 **API Keys**，選取專案並建立 API 金鑰。
4. 將金鑰存入本機 `.env` 的 `GEMINI_API_KEY`，不要貼到程式碼、Issue 或公開儲存庫。

**驗證：**在 AI Studio 確認該專案的 API 金鑰可用；也可送出 Gemini `generateContent` 測試請求，確認收到 HTTP `200` 回應。

### 4. 取得並限制 Google Maps API 金鑰

1. 在 Google Cloud Console 選取目標專案，開啟「API 和服務」→「程式庫」，確認 **Geocoding API** 已啟用；可參考 [Geocoding API 官方設定指南](https://developers.google.com/maps/documentation/geocoding/guides-v3/get-api-key)。
2. 開啟「API 和服務」→「憑證」→「建立憑證」→「API 金鑰」。
3. 編輯金鑰的限制：API 限制只允許 **Geocoding API**。本專案由伺服器端呼叫 Geocoding API；正式部署時，請再依部署環境設定適當的應用程式限制（例如伺服器 IP）。HTTP referrer 限制適用於瀏覽器端呼叫，不適用於這個伺服器端流程。
4. 將金鑰存入本機 `.env` 的 `GOOGLE_MAPS_API_KEY`。

**驗證：**使用程式進行地址查詢時，Geocoding API 能成功回傳座標，且沒有金鑰無效、API 未啟用或權限錯誤。

### 5. 安裝並啟動

在專案根目錄開啟終端機：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

編輯 `.env`，填入以下設定：

```dotenv
GEMINI_API_KEY=你的_Gemini_API_Key
GOOGLE_MAPS_API_KEY=你的_Geocoding_API_Key
GOOGLE_CLOUD_PROJECT=你的_Google_Cloud_Project_ID
GOOGLE_APPLICATION_CREDENTIALS=你的_服務帳戶_JSON_檔案完整路徑
```

若使用 `gcloud auth application-default login` 設定 ADC，請不要設定 `GOOGLE_APPLICATION_CREDENTIALS`；Google Cloud 用戶端會使用 ADC。

啟動 Web 介面：

```powershell
streamlit run app.py
```

在瀏覽器開啟 [http://localhost:8501](http://localhost:8501)，輸入配送需求後按「開始規劃路線」。若要嘗試命令列流程，可執行：

```powershell
python main.py
```

## 機密與費用安全

- `.env` 和服務帳戶 JSON 金鑰只供本機或秘密管理服務使用，**不可提交到 GitHub**。`.gitignore` 已排除這些檔案；公開版本只提供不含真實金鑰的 `.env.example`。
- 若金鑰曾經提交或公開，請立即在對應的 Google 服務中撤銷並重新建立。
- 為 Google Maps API 金鑰設定 API 限制與適合執行環境的應用程式限制，並在 Google Cloud 設定預算和用量告警。
- Gemini、Geocoding 和 Route Optimization 的配額、免費額度與計價方式可能不同，請在各服務的官方控制台確認。
