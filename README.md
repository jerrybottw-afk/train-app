# 台灣鐵路即時時刻查詢系統

本專案為台灣鐵路（台鐵）即時時刻查詢的 Python 網頁爬蟲教學實戰範例，包含**核心爬蟲模組**、**命令列介面（CLI）**以及 **Tkinter 桌面圖形介面（GUI）** 三個檔案，透過向台鐵官方時刻查詢端點發送即時 POST 請求，擷取並解析最新列車班次資訊。

---

## 專案結構

```text
app/
├── train.py      # 台鐵時刻爬蟲核心模組（站點擷取與雙模 HTML 解析）
├── app.py        # 命令列互動查詢程式（CLI）
└── gui_train.py  # Tkinter 桌面圖形介面查詢系統（純函式 + 多執行緒）
```

---

## 檔案說明

### 1. `train.py` — 核心爬蟲模組
- **`get_all_stations()`**：從台鐵首頁（`#cityHot` 區塊）自動擷取熱門車站中文名稱與官方代碼映射；若無網路連線或網站維護，會自動回退至內建的 22 個常用車站備援字典。
- **`get_train_data(startStation, endStation, rideDate, startTime="00:00", endTime="23:59")`**：向台鐵時刻查詢端點發送 POST 請求，並依回傳頁面結構自動切換解析模式：
  - **表格版型**（`table.itinerary-controls` / `tr.trip-column`）
  - **卡片版型**（`div.bk_3_list.columns` / `div.bk_3bg2`）
- 支援單獨執行以測試站點清單載入是否正常。

### 2. `app.py` — 命令列查詢系統（CLI）
- 匯入 `train.py` 的 `get_all_stations` 與 `get_train_data`。
- 啟動後會顯示部分可查詢站點範例，並提供連續查詢迴圈：
  - 輸入出發站（輸入 `-1` 離開系統）與到達站
  - 輸入乘車日期（直接按 `Enter` 預設為今日 `YYYY/MM/DD`）
  - 輸入起始與終止時間（直接按 `Enter` 預設為 `00:00` ~ `23:59`）

### 3. `gui_train.py` — Tkinter 桌面圖形介面版
專為初學者設計的獨立單檔 GUI 範例，具備以下設計特點：
- **純函式架構（無 Class / OOP）**：以函式搭配 Tkinter 元件完成介面與流程控制。
- **獨立爬蟲函式 `fetch_trains_from_web()`**：內建 27 個常用車站代碼對照表（`STATIONS_MAP`），同樣支援表格版型與卡片版型解析，擷取車次、車種、出發時間、抵達時間、行車時間與全票票價。
- **多執行緒防卡死**：使用 `threading.Thread` 在背景執行網路請求，並透過 `root.after(0, ...)` 切回主執行緒更新 `ttk.Treeview` 表格。
- **介面防呆機制**：
  - 檢查出發站與抵達站是否相同、乘車日期是否為空。
  - 查詢期間自動停用「查詢即時車次」按鈕並更新底部狀態列提示。
  - 提供 `⇄` 按鈕快速對調起訖站，結果表格採斑馬紋交替底色並附帶垂直捲動軸。

---

## 環境需求與安裝

本專案使用 Python 3 執行（Tkinter 為 Python 標準函式庫之一，需確認系統 Python 環境已包含 Tk 支援），並依賴以下第三方套件：

- `requests`
- `beautifulsoup4`
- `lxml`
- `urllib3`

可使用 `pip` 安裝相依套件：

```bash
pip install requests beautifulsoup4 lxml urllib3
```

---

## 使用方式

請先切換至專案目錄後，依需求執行對應程式：

### 啟動 Tkinter 圖形介面（推薦）
```bash
python gui_train.py
```

### 啟動命令列查詢介面（CLI）
```bash
python app.py
```

### 測試核心爬蟲站點載入
```bash
python train.py
```

---

## 注意事項

1. **官方網站變動風險**：本專案直接爬取台鐵官方網頁端點，並於表單中使用固定 `_csrf` 欄位值；若台鐵官方更新查詢介面、HTML 結構或強化 CSRF／連線驗證機制，可能導致查詢失敗或無資料。
2. **SSL 憑證設定**：程式碼中為避免教學環境終端機出現憑證警告雜訊，發送請求時設定了 `verify=False` 並關閉 `InsecureRequestWarning`，實際正式環境建議改為啟用完整憑證驗證。
3. **日期與預售限制**：乘車日期格式為 `YYYY/MM/DD`；若輸入日期超過台鐵開放查詢或預售範圍，可能查無班次。
