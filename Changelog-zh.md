> 以其他語言檢視本頁： \
> [[English|Changelog]]

## 1.0.19

* 重新編譯模組以確保與遊戲版本 1.7.0f1 相容。
* 添加韓文翻譯。［由 [lion mitchell](https://crowdin.com/profile/acelion19)、[Pectus Solentis](https://crowdin.com/profile/solentis) 和 [m](https://crowdin.com/profile/qqqssss) 提供］
* 更新 QGIS 預製樣式表至 1.0.19 版本。

## 1.0.18

* 修正 Norm16 格式 GeoTIFF 檔案毀損的問題。
* 修正分區名稱為較長的 UTF-8 字串時，`NativeText` 建構式無法執行的問題。［[\#7](https://github.com/taipei-native/Carto/issues/7) · 由 [ydcn221](https://github.com/ydcn221) 回報］

## 1.0.17

* 重新編譯模組以確保與遊戲版本 1.6.2f1 相容。

## 1.0.16

* 重新編譯模組以確保與遊戲版本 1.6.0f1 相容。

## 1.0.15

* 修正日誌檔案中未標註 Road Speed Adjuster 版本狀態的問題。
* 添加供外部組件使用的 API 入口。［由 [cabbagemw](https://github.com/williamlang) 和 microscraft 建議］［由 cabbagemw 貢獻］

## 1.0.14

* 修正「無分區」類型的分類與密度屬性被錯誤標註的情況。
* 修正模組無法適當處理分區預製組件遺失的問題。［由 [DrMikaT](https://forum.paradoxplaza.com/forum/members/drmikat.1944995/) 回報］

## 1.0.13

* 重新編譯模組以確保與遊戲版本 1.5.7f1 相容。

## 1.0.12

* 修正裝飾性建築及子建築未放置於路旁時，其行政區皆會被標記為「非建制地區」的問題。［由 [GasolinemoonKK](https://forum.paradoxplaza.com/forum/members/gasolinemoonkk.1953696/) 回報］

## 1.0.11

* 添加荷蘭文翻譯。［由 [GeraspteGatenKaas](https://crowdin.com/profile/gerasptegatenkaas) 提供］
* 新增輸出資料夾位置的選項，可在開啟進階模式時的一般分頁找到該設定。［由 [jeruziv](https://forum.paradoxplaza.com/forum/members/jeruziv.1948474/) 建議］

## 1.0.10

* 添加法文翻譯。［由 [Morgan · Toverux](https://mods.paradoxplaza.com/authors/toverux) 和 [Wateir](https://crowdin.com/profile/wateir) 提供］

## 1.0.9

* 修正 QGIS 預製樣式表未解壓縮至資料夾的問題。由於遊戲解壓縮檔案的程式於 1.5.2f1 版本後失效，Carto 改為自行管理解壓縮流程。［由 [suzur](https://forum.paradoxplaza.com/forum/members/suzur.1933472/) 和 [FindRainNYs](https://forum.paradoxplaza.com/forum/members/findrainnys.1843117/) 回報］

## 1.0.8

* 重新編譯模組以確保與遊戲版本 1.5.2f1 相容。

## 1.0.7

* 新增對 [Road Speed Adjuster](https://mods.paradoxplaza.com/mods/125866/Windows) 模組的支援。
* 改進自製分區缺少資產包資訊的錯誤處理。［由 [Excellent Guy](https://forum.paradoxplaza.com/forum/members/excellent-guy.1563249/) 和 atlas_north 回報］
* 修正使用 Road Builder 製作的自行車道路時，與其連接的路口內部未正確描繪的問題。

### 1.0.7.1

* 修正原生容器未拋棄的問題。

## 1.0.6

* 修正遊戲版本 1.4.2f1 的相容問題。
* 新增對自行車道及相關設施的支援。
* 更新 QGIS 預製樣式表至 1.0.6.1 版本。

## 1.0.5

* 修正遊戲版本 1.3.6f1 的相容問題。
* 新增對渡輪航線與站點的支援。 \
  *此更新僅以修正設定載入問題為主，針對 B&P 資產的完整支援將於未來更新。*

## 1.0.4

* 修正即使勾選「輸出高程」時，高程仍不會被輸出的問題。［由 Hamid Jalili 回報］

## 1.0.3

* 修正輸出主建築未連接至任何道路的整合運輸站點時，會發生缺少翻譯條目的錯誤。［由 [HZSS](https://forum.paradoxplaza.com/forum/members/hzss.1841769/) 回報］

## 1.0.2

* 修正當城市或地圖名稱為空值時，輸出時會發生 `ArgumentNullException` 的錯誤。［[\#3](https://github.com/taipei-native/Carto/issues/3) · 由 [zkywalker230061](https://github.com/zkywalker230061) 回報］

## 1.0.1

* 重新添加遺失的螢幕截圖。

## 1.0

### 新增內容

### 新圖徵類型

* **運輸路線** — 作為獨立的圖徵類型，並擁有以下屬性： \
    顏色、長度、車型、名稱、物體、乘客、路線、站點、運輸、使用率、載具 與 重量。
* **特化工業區**與**垃圾掩埋場** — 作為建築圖徵的一部分。
* **跑道**、**滑行道**與**航道** — 作為網路圖徵的一部分。

### 新屬性

* 新增 17 種屬性： \
  <u>年齡</u>、<u>勞工</u>、<u>車道</u>、<u>速限</u>、車型、乘客、<u>利潤</u>、路線、<u>性別比</u>、站點、運輸、使用率、載具、<u>車流</u>、<u>薪資</u>、重量 與 <u>分區名稱</u>。 \
  *底線屬性表示僅添加至 1.0 版本前的既有圖徵。*
* 新增屬性值： \
  分類［僅建築圖徵］，共 10 種：
  * *Abandoned*、*Condemned*、*Destroyed*、*Farmland*、*Fishery*、*Forestry*、*Landfill*、*OilField*、*Quarry* 與 *Ranch*。

  分類［僅網路圖徵］，共 4 種：
  * *Bus*、*Runway*、*Taxiway* 與 *Waterway*。

  分類［僅興趣點圖徵］：
  * *IndustrialFish*。

  物體，共 11 種：
  * *Extractor*、*Landfill*、*POIPrivate*、*POIPublic*、*POITransport*、*POIUtility*、*RouteCargo*、*RoutePassenger*、*Runway*、*Taxiway* 與 *Waterway*。

### 效能提升

本次更新大幅提升檔案輸出的效率：

* GeoJSON： \
  與 0.3.7 版本相比，節省 **95% – 99% 時間**。 \
  ⏱️ 範例： 450,000 分區單元 \
  → 由 **13 分鐘** 縮短至 **7 秒**
* ESRI Shapefile： \
  與 0.3.7 版本相比，節省 **80% – 90% 時間**。 \
  ⏱️ 範例： 450,000 分區單元 \
  → 由 **2 分鐘** 縮短至 **4 秒**

下表為新舊版本的效能基準測試：

<img alt="1.0 版本的效能基準測試表。" src="./src/Benchmark.png" width=600 />

*時間格式：`mm:ss.sss`* \
*測試電腦規格：i7-13700 / RTX 4070 / 32G* \
*「Unit Time Ratio」表示 1.0 版本相對於 0.3.7 版本所花的時間比例。*

| 存檔   | 人口        | 里程碑    | 解鎖面積       |
| ------ | ---------: | --------: | ------------: |
| Save A |    628,000 |        20 |    257.55 km² |
| Save B |    157,000 |        18 |    205.52 km² |
| Save C |     52,000 |        12 |     11.02 km² |

### 使用者體驗

* 允許同時輸出向量與網格資料。
* 將欄位選擇器移至獨立的**屬性**分頁。
* 允許控制圖徵內子類型的輸出狀態。
* 增加日文翻譯。

### 投影

* 支援新的投影法：
  * **UTM**（通用橫麥卡托投影）
  * 自訂**橫麥卡托投影**

### 雜項

* 新增控制向量圖徵坐標點高程輸出的選項。
* 新增輸出最小化 GeoJSON 的選項。
* 新增將資產包視為風格的選項。
* 新增控制道路分級方式的選單。［由 PanzerKommando 建議］
* 新增控制輸出完成音效與視窗的選項。
* 新增三個控制分類與分區顯示模式的選單。

### 破壞性變更

### 項目更名

* 邊界（*Edge*，原空間欄位）→ 邊界（**Boundary**）
* 高度（*Height*，原非空間欄位）→ 高程（**Elevation**）
* *Map Tile*（原`物體`欄位值）→ **MapTile**
* *非空間欄位* → **屬性**
* *空間欄位* → **幾何**

### 項目移除

* 中心（*Center*，原非空間欄位）— 不再需要以遊戲內坐標系統紀錄的中點位置。
* *POI*（原`物體`欄位值）— 由四個子分類替代，包括： *POIPrivate*、*POIPublic*、*POITransport* 與 *POIUtility*。

## 0.3.7

* 修正區域、建築與網路圖徵頂點未按照特定順序排列的問題。現在這些圖徵的頂點順序與 GeoJSON 標準（RFC 7946，2016年；逆時鐘）及 ESRI Shapefile 標準（1998年；順時鐘）一致。［由 [Baka-gourd](https://mods.paradoxplaza.com/authors/Baka-gourd) 回報］

## 0.3.6

* 修正圓環與停車巷道路間錯誤的過度形狀。［由 [mikeymike316](https://forum.paradoxplaza.com/forum/members/mikeymike316.1333599/) 回報］
* 重新編寫生成圓環邊界的演算法。

## 0.3.5

* 修正遊戲版本 1.3.3f1 更新後，輸出的 GeoTIFF 檔案中出現負數深度的情形。［由 [Excellent Guy](https://forum.paradoxplaza.com/forum/members/excellent-guy.1563249/) 回報］

## 0.3.4

* 重新編譯模組，確保模組可與遊戲版本 1.3 相容。
* 將 .NET Framework 的版本自 4.7.2 升級至 4.8。
* 清理專案檔案，維持與模組模板的一致性。

## 0.3.3

* 確保輸出建築時能夠適當處理分區預製組件遺失的情況。
* 修正部分停車巷道路與有頂人行天橋的多邊形缺少兩個頂點的問題。［由 jefferyharrell 回報］
* 修正部分網路圖徵的分類欄位因為 UI 目錄分頁重新排列而錯誤標記的問題。［由 [Excellent Guy](https://forum.paradoxplaza.com/forum/members/excellent-guy.1563249/) 回報］

## 0.3.2

* 修正模組無法適當處理預製組件遺失的情況。［由 [kang93jun](https://forum.paradoxplaza.com/forum/members/kang93jun.1790931/) 回報］
* 添加輸出完成的音效。［由 kiyokawa1900 建議］

## 0.3.1

* 修正模組無法在遊戲版本 1.2 正常執行的問題。［由 [Ardarin_yt](https://forum.paradoxplaza.com/forum/members/ardarin_yt.1824088/) 回報］
* 曾為模組已知問題之一的 SettingsUIHideByCondition 屬性不正常行為，[已在 1.2.0f1 補丁中由遊戲開發者修復](https://forum.paradoxplaza.com/forum/threads/detailers-patch-2-1-2-0f1-patch-notes.1720277/)。

## 0.3

* 現在 Carto 可以輸出興趣點（Point of interests，POI）圖徵，並包含以下欄位：
  * 一個**空間欄位**：<u>位置</u>。
  * 兩個**非空間欄位**：地址 與 分類。
* 新增「興趣點分類格式」選項（雜項 > 興趣點分類格式），使用者可以選擇「所有分類」或是「單一分類」，前者表示分類欄位將會輸出所有適合的分類，而後者僅會輸出最佳分類。預設為「所有分類」。
* 新增「輸出附屬建築升級興趣點」選項（選項 > 輸出附屬建築升級興趣點），使用者可以決定是否獨立輸出附屬建築的興趣點。預設為關閉。
* 新增三個 QGIS 預製樣式（Plan、Street 和 Topo），使用者可以在 `ModsData\Carto\Styles` 目錄中找到他們。

註記：<u>底線</u>表示為新欄位。

## 0.2.5

* 修正 ArcGIS 無法讀取包含句點（.）欄位檔案的問題，現在這些欄位的分隔符號被替換為底線（_）。［由 [load-ing](https://forum.paradoxplaza.com/forum/members/load-ing.1818892/) 回報］
* 新增兩個可用於自訂名稱格式的變數：{Date} 和 {Time} ；前者表示遊戲內日期，後者表示遊戲內時間。

## 0.2.4

* 修正網路圖徵的邊緣欄位無法被 ArcGIS 等軟體讀取的問題。［由 [Cities Skylines 光光](https://www.youtube.com/@CS_LightLight) 回報］
* 修正部分小徑末端連接道路處的鋸齒。
* 嘗試修正網路圖徵的邊緣欄位輸出含有無效多邊形的錯誤，當道路以極其尖銳的角度相連的情況下，仍有可能產生微型（< 1公尺）的自我相交（Self-intersection）錯誤。

## 0.2.3

* 修正當輸出時存在至少一個「無法找到符合對象實體」的已選取圖徵時，輸出流程會被終止的錯誤。這些圖徵現在會被忽略，並且使用者會在輸出完成時被告知忽略的檔案。［由 [@Allegretic](https://mods.paradoxplaza.com/authors/Allegretic) 回報］

## 0.2.2

* 區域圖徵新增四個**非空間**欄位，包括：<u>公司</u>、員工、家庭 與 居民。
* 建築圖徵新增一個**非空間**欄位：主題。
* 新增「使用手冊」按鈕（一般 > 使用手冊），使用者可以從瀏覽器開啟此頁面。
* 新增「計入無家可歸居民」選項（雜項 > 計入無家可歸居民），使用者可以選擇是否在計算居民或家庭欄位時排除無家可歸者；預設開啟。
* 修正 `ModsData\Carto\Shapefile` 資料夾不存在時，無法輸出的錯誤。
* 移除 `*.prj` 檔案開頭的 UTF-8 BOM 與排版，使 ArcGIS Pro 可以正確辨識 Shapefile 的座標系統。
* 添加輸出成功視窗，提醒使用者已經輸出完成。
* 添加對以 Road Builder 模組製作的網路的支援。

註記：<u>底線</u>表示為新欄位。

## 0.2.1

* 現在 Carto 可以輸出可遊玩區域之外的世界高度圖（World Heightmap）。
  * 地形圖徵新增一個**空間**欄位：世界高程。
  * 水體圖徵新增一個**空間**欄位：世界深度。
* 新增「GeoTIFF 格式」選項（雜項 > GeoTIFF 格式），使用者可以選擇要將 GeoTIFF 輸出為 Int16（16位元整數）、Norm16 *（16位元標準化整數）或 Float32（32位元浮點數）格式；預設為 Int16。
* 重寫 Shapefile 的輸出模式。現在 dBASE 檔案中的字串欄位長度不再是固定的254位元組，而是根據所有資料轉換之位元組最長者計算，平均可以減少 80% 的檔案大小。
* 重新整理選項頁面。一般分頁中增加了「版本」資訊，而原先在一般分頁的「啟用所有欄位」按鈕被移至雜項分頁。
* 添加輸出警告視窗，能夠協助使用者排除遇到的問題。
* 添加簡體中文（zh-HANS）與繁體中文（zh-HANT）翻譯。

註記：Norm16 實際上是 UInt16 格式，此處為配合遊戲內程式碼稱呼而沿襲此用法。

## 0.2

* 現在 Carto 可以輸出建築圖徵，並且可以從自訂輸出分頁中調整這些欄位的狀態。
  * 建築圖徵適用的**空間**欄位包括：邊緣。
  * 建築圖徵適用的**非空間**欄位包括：<u>地址</u>、資產、<u>品牌</u>、分類、<u>員工</u>、<u>家庭</u>、<u>等級</u>、物體、<u>產品</u>、<u>居民</u>與<u>分區</u>。
* 分區的「分類」欄位現在被稱為「分區」。
* 部分通用類別被集中遷移至的 Carto.Domain 與 Carto.Utils.ExportUtils 命名空間。

註記：<u>底線</u>表示為新欄位。

## 0.1.2

* 現在 Carto 可以輸出分區的空間欄位：邊緣。
  * Carto.Systems.ZoningSystem.GetZoningProperties() 現在整合到了 Carto.Utils.ExportUtils 內。
  * 移除遊戲載入後會自動呼叫前述方法的行為。
* 修正當 Zone Color Changer 模組啟用時，無法輸出遊戲內原始分區顏色的錯誤。
* 新增雜項分頁，並且添加了兩個設定：
  * 新增「輸出無分區單元」選項（雜項 > 輸出無分區單元），使用者可以選擇不輸出沒有任何分區的單元以降低檔案大小；預設關閉。
  * 新增「使用 Zone Color Changer 的顏色」選項（雜項 > 使用 Zone Color Changer 的顏色），使用者可以選擇使用在 Zone Color Changer 中設定的顏色；預設開啟。

## 0.1.1

* 現在 Carto 可以輸出分區的非空間欄位，包括：分類、<u>顏色</u>、<u>密度</u>、物體與<u>主題</u>。
  * 目前當載入遊戲時便會自動呼叫 Carto.Systems.ZoningSystem.GetZoningProperties() 方法，會在日誌（Log）中留下分區的資訊。
  * 目前無法輸出分區的空間欄位。
* 使用 System.Reflection 以整合 Zone Color Changer 模組中使用者設定的分區顏色資訊。

註記：<u>底線</u>表示為新欄位。

## 0.1

* Carto 的第一個公開儲存庫版本。
