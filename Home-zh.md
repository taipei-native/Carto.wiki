<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./src/Banner-Dark.png">
        <source media="(prefers-color-scheme: light)" srcset="./src/Banner-Bright.png">
        <img alt="Carto Logo" src="./src/Banner-Bright.png" width=300>
    </picture>
    <br />
    [[English|Home]]
</p>

**Carto** 是一個 Cities: Skylines II 的遊戲模組，能夠萃取遊戲中建造的城市的空間資訊，並輸出為地理空間檔案。這些資訊可用於分析與視覺化城市概況，並且可在地理資訊系統（GIS）或線上使用。

這篇使用手冊按照 Carto 的操作流程整理為數個章節。如果你正在尋找使用 Carto 與 QGIS 創造地圖的教學，請前往 [[教學|Tutorial-zh]] 頁面。

---

**目次**

* [新聞](#新聞)
* [安裝](#安裝)
* [檔案格式設定](#檔案格式設定)
* [圖徵設定](#圖徵設定)
* [幾何與屬性設定](#幾何與屬性設定)
* [投影設定](#投影設定)
* [雜項設定](#雜項設定)
* [輸出檔案](#輸出檔案)
* [輸出完了，然後呢？](#輸出完了然後呢)
* [使用範例](#使用範例)
* [回饋與聯繫](#回饋與聯繫)
* [參見](#參見)

---

> [!TIP]
> 這篇手冊適用於版本 **1.0.19**。 \
> 過時版本： *[0.2](https://github.com/taipei-native/Carto/wiki/Home/595dbe898804208c411b969809ad12729d1df5d9) · [0.3](https://github.com/taipei-native/Carto/wiki/Home/3274fae4b2cb3832ada269b2116b2d59fd05cc86)*

## 新聞

### 瞧瞧 Carto 1.0

*Taipei Native — 2025 年 8 月 15 日*

經過了漫長的等待，Carto 截至目前為止最大的更新來啦！版本 1.0 除了將模組完全重寫之外，也包含了效能提升與全新功能，詳情請參閱 [[更新紀錄|Changelog-zh]] 。

## 安裝

你可以在 [Paradox Mods](https://mods.paradoxplaza.com/mods/87428/Windows) 上安裝 Carto，該平臺為 Carto 的唯一正式發布渠道。你可以透過遊戲內嵌入介面或他們的官網，將 Carto 加入至遊玩集（Playset）。透過 [Skyve](https://mods.paradoxplaza.com/mods/75804/Windows) 安裝也是個不錯的選擇，它不僅省去了啟動遊戲的麻煩，還會提供最新的相容性資訊。一旦模組安裝完成，模組將在遊戲啟動後自動載入。你可以依序點擊**選項**（⚙️）→ **Carto** 開啟 Carto 的設定介面。

## 檔案格式設定

第一個分頁是**一般**分頁，你可以在此調整檔案格式、檔案命名方式與輸出檔案。

![一般分頁。](./src/Tab-General-zh.png)

### 檔案格式

空間資料大致可分為兩種，分別是**向量**（vector）與**網格**（raster）。

* 向量資料表示由點、線、多邊形組成的幾何圖形。
* 網格資料則是由矩陣表示的連續平面，通常用於表示高程、雨量等資料。

根據你所選擇的圖徵（feature）類型，Carto 提供以下檔案格式：

| 類型 | 檔案格式 | 適用圖徵 |
| ---- | ----------------- | ------------------------ |
| 向量 | GeoJSON、<br/>Shapefile | 區域、建築、網路、興趣點（POI）、運輸路線、分區單元 |
| 網格 | GeoTIFF         | 水深、高程 |

#### 向量格式比較

| 格式 | 副檔名 | 說明 | 標準 |
| ------ | --------- | ----------- | ------------- |
| GeoJSON | `.geojson` | 可用一般文字編輯器編輯的簡單、輕量檔案格式，適合少量資料的儲存與交換。由於圖徵缺少索引，因此搜尋與渲染速度較慢。 | [RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946) (2016) |
| Shapefile | `.shp`、`.shx`、<br/>`.dbf` 等 | 不易編輯的二進位格式，由至少三個附隨檔案（[sidecar files](https://en.wikipedia.org/wiki/Sidecar_file)）組成。預先對圖徵建立索引，因此搜尋與渲染速度較快。 | [ESRI](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf) (1998) |

#### GeoTIFF 格式

以下為 **GeoTIFF 檔案格式**下拉式選單的選項：

| 縮寫 | 全名 | 說明 |
| ------------ | --------- | ----------- |
| Int16        | 16-bit Integer | 預設選項，在資料品質與檔案大小間取得平衡。 |
| Norm16       | 16-bit Normalized Number | 將 Int16 的數值標準化，並可重新匯入至資產編輯器。 |
| Float32      | 32-bit Float Number | 提供至小數點以後的精度，但檔案較大。  |

### 檔案命名格式

預設的命名格式為「**圖徵類型**」，其他選項包括：

* **城市名稱＋圖徵類型** （例如：`我的城市_Area_Boundary.shp`）
* **地圖名稱＋圖徵類型** （例如：`Magnolia County_Building_Boundary.geojson`）
* **自訂**，請參考下方說明。

![自訂格式選項。](./src/Option-Custom-Name-zh.png)

在**自訂格式**輸入框中，可以使用下方列出的代碼，將存檔資訊加入至檔案名稱中：

| 代碼 | 說明 | 範例 |
| ----- | ----------- | ------- |
| `{Feature}` | 圖徵與幾何類型。 | `Area_Boundary` |
| `{City}` | 城市名稱。 | `我的城市` |
| `{Map}` | 地圖名稱。 | `Magnolia County` |
| `{Date}` | 遵循 [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) 標準的遊戲內日期。 | `2027-04` |
| `{Time}` | 使用 `HHmm` 格式的遊戲內時間。 | `1505` |
| `{Now}` | 使用 `yyyy-MM-dd-HH-mm` 格式的現實系統時間戳。 | `2025-08-12-17-22` |
| `{UTCNow}` | 與 `{Now}` 相似，但使用 UTC 時間的時間戳。 | `2025-08-12-09-22` |

> [!IMPORTANT]
>
> * 代碼區分大小寫。
> * 若多個檔案以相同的自訂名稱輸出，僅有最後一個檔案會被保存，其餘將被覆寫。

### 輸出位置

點擊畫面右上角的「**顯示進階**」按鈕後，分頁最上方將出現更改輸出目錄的選項（**輸出位置**）。

## 圖徵設定

第二個分頁是**圖徵**分頁，你可以在此選擇輸出的圖徵類型。

![圖徵分頁。](./src/Tab-Feature-zh.png)

所有的圖徵預設都會被輸出，你也可以自行勾選需要的圖徵種類：

| 圖徵名稱 | 資料類型 | 內容 | 預覽 |
| ------------ | --------- | -------- | ------- |
| 區域         | 向量    | <ul> <li>行政區</li> <li>地圖區塊</li> <li>公園行政區</li> </ul> | <img alt="區域" src="./src/Features-Area.png" width=200 /> |
| 建築     | 向量    | <ul> <li>建築物</li> <li>垃圾掩埋場</li> <li>特化工業區</li> </ul> | <img alt="建築" src="./src/Features-Building.png" width=200 /> |
| 網路      | 向量    | <ul> <li>人行道與自行車道</li> <li>道路</li> <li>跑道與滑行道</li> <li>航道</li> <li>軌道</li> </ul> | <img alt="網路" src="./src/Features-Network.png" width=200 /> |
| 興趣點 | 向量 | <ul> <li>私人設施興趣點</li> <li>公共設施興趣點</li> <li>交通運輸興趣點</li> <li>公用事業興趣點</li> </ul> | <img alt="興趣點" src="./src/Features-POI.png" width=200 /> |
| 路線 | 向量 | <ul> <li>貨運路線</li> <li>客運路線</li> </ul> | <img alt="路線" src="./src/Features-Route.png" width=200 /> |
| 分區       | 向量    | <ul> <li>分區單元</li> </ul> | <img alt="分區" src="./src/Features-Zoning.png" width=200 /> |
| 地形      | 網格    | <ul> <li>地形</li> </ul> | <img alt="地形" src="./src/Features-Terrain.png" width=200 /> |
| 水體 | 網格    | <ul> <li>水體</li> </ul> | <img alt="水體" src="./src/Features-Water.png" width=200 /> |

> [!TIP]
>
> POI 種類說明：
>
> * **私人設施興趣點**：店舖與工廠等。
> * **公共設施興趣點**：警察局、消防局、學校等。
> * **交通運輸興趣點**：公車站、火車站等運輸設施。
> * **公用事業興趣點**：包括發電廠、抽水站等基礎設施。

### 進階模式

點擊畫面右上角的「**顯示進階**」按鈕後，你可以進一步控制每種圖徵下的子物件輸出狀態。

![進階模式。](./src/Tab-Feature-Advanced-zh.png)

## 幾何與屬性設定

第三個分頁是**屬性**分頁，可在此設定各圖徵的幾何與屬性欄位。

![屬性分頁。](./src/Tab-Properties-zh.png)

Carto 的每種圖徵包含至多兩種欄位：

* **幾何** — 定義圖徵的形狀。
  * 向量：根據情況可被輸出為點、線、多邊形。
  * 網格：根據測量項目命名，如水深、高程等。
* **屬性** — 與圖徵連結的額外資料，例如其名稱、人口、收入、交通量等。
  * 僅向量圖徵有屬性欄位。

> [!IMPORTANT]
> **你是來自 0.x 版本的使用者嗎？** \
> 為增加識別度，「空間欄位」與「非空間欄位」在 1.0 版本分別被重新命名為**幾何**與**屬性**。

![幾何與向量欄位的比較。](./src/Properties-Info-zh.png)

### 幾何列表

Carto 支援 3 種向量幾何與 4 種網格幾何欄位。

#### 向量

| 名稱 | 版本 | 圖徵 | 類型 | 說明 |
| ---- | ------- | ------- | ---- | ----------- |
| 邊界 | 0.1+ | `區域`、`建築`、<br/>`網路`、`分區` | 多邊形 | 圖徵的外圍輪廓。<ul> <li>對 `建築` 圖徵而言，這表示建築的「碰撞區域」。</li> <li>對 `網路` 圖徵而言，這表示網路的「占地範圍」。</li> </ul> |
| 中心線 | 0.1+ | `網路`、<br/>`路線` | 線 | 網路的中心線，常用於路網分析。 |
| 位置 | 0.3+ | `興趣點` | 點 | 圖徵的地理位置。 |

#### 網格

| 名稱 | 版本 | 圖徵 | 解析度 | 說明 |
| ---- | ------- | ------- | ---------- | ----------- |
| 深度 | 0.1+   | `水體` | 7m × 7m | 以公尺計算的水深。 |
| 高程 | 0.1+ | `地形` | 3.5m × 3.5m | 地形的高程。**注意**：這是由遊戲內原點而非海平面計算的高度。|
| 世界深度 | 0.1+ | `水體` | 14m × 14m | 包含不可遊玩的外圍區域（世界）的水深。<br/>世界水體深度是直接由海平面減去世界高度圖的數值，因此與一般水體深度合併時，只應使用可遊玩區域外的數值。 |
| 世界高程 | 0.1+ | `地形` | 14m × 14m | 包含不可遊玩的外圍區域（世界）的高程。<br/>由於遊戲並不會將可遊玩區域內的變動更新至世界高度圖中，因此與一般高程合併時，只應使用可遊玩區域外的數值。 |

> [!TIP]
> **深度**與**世界深度**的陸地部分（深度 ≤ 0 公尺）會被「無資料值」替代，其值由 [GeoTIFF 格式](#geotiff-格式) 決定。

### 屬性列表

Carto 支援多達 40 種屬性。**網格圖徵並沒有屬性。**

| 名稱 | 版本 | 圖徵 | 型別 | 輸出名稱 | 說明 |
| ---- | ------- | ------- | --------- | ---- | ----------- |
| 地址 | 0.2+ | `建築`、`興趣點` | 複合（字串、整數） | Address | 結構物的遊戲內地址。這是一個**複合屬性**，實際上將輸出三個欄位： <ul> <li>GeoJSON：`Address_District`、`Address_Street`、`Address_Number`。</li> <li>Shapefile：`Addr_dist`、`Addr_strt`、`Addr_nmbr`。</li> </ul> 不屬於任何一個行政區的地址將被標示為「**(非建制區域)**」，而沒有門牌號碼的地址將被標註為 0。 |
| 年齡 | 1.0+     | `區域`、`建築` | 浮點數 | Age | 居民的<u>平均</u>年齡。 |
| 面積 | 0.1+    | `區域`  | 浮點數 | Area | 以**平方公尺**（m²）計算的總面積。 |
| 資產 | 0.1+   | `建築`、`網路` | 字串 | Asset | 資產名稱。 |
| 品牌 | 0.2+   | `建築` | 字串 | Brand | 租用建築的企業名稱。 |
| 分類 | 0.1+ | `建築`、`網路`、<br/>`興趣點` | 字串 | Category | 遊戲內物體的進一步分類。 <ul> <li>所有可能的數值請參考[分類列表](Values-zh#分類)。</li> <li>當[分類顯示模式](#display-modes)被設為「所有」時，各數值間將以逗號分隔。</li> </ul> |
| 顏色 | 0.1.1+  | `路線`、`分區` | 字串 | Color | 路線或分區顏色。<br/>開啟[使用 Zone Color Changer 分區顏色](#use-zone-color-changers-colors)時，顏色將被替換為該模組之設定。 |
| 公司 | 0.2.2+ | `區域` | 整數 | Company | 公司數量。 <br/>Carto 將一棟使用中的商業或工業建築視為一間公司，無論建築是否由同一品牌經營。 |
| 密度 | 0.1.1+ | `分區` | 字串 | Density | 分區類型的發展強度。 <br/>所有數值：<ul> <li>`Generic` — 通用，無區分</li> <li>`Low`</li> <li>`Medium`</li> <li>`High`</li> </ul> |
| 方向 | 0.1+ | `網路` | 字串 | Direction | 載具行進的方向。 <br/>所有數值：<ul> <li>`Both`</li> <li>`Backward`</li> <li>`Forward`</li> </ul> |
| 高程 | 0.1+ | `建築`、`網路` | 浮點數 | Elevaton | 以**公尺**（m）計算的平均高程。 |
| 員工 | 0.2+ | `區域`、`建築` | 整數 | Employee | 當地受雇工人的數量。 <br/>參見[勞工 vs. 員工](#employee-labor-disambiguation)。 |
| 形式 | 0.1+    | `網路` | 字串 | Form | 網路的格式。 <br/>所有數值：<ul> <li>`Normal` — 平面</li> <li>`Elevated`</li> <li>`Tunnel`</li> </ul> |
| 家庭 | 0.2+ | `區域`、`建築` | 整數 | Household | 家庭數量。 <br/>開啟[計入無家可歸者](#count-homeless-residents)時，將納入無家可歸者的家庭數量。 |
| 勞工 | 1.0+   | `區域`、`建築` | 整數 | Labor | 當地受雇居民的數量。 <br/>參見[勞工 vs. 員工](#employee-labor-disambiguation)。 |
| 車道 | 1.0+    | `網路` | 整數 | Lane | 機動車輛車道的數量。 |
| 長度 | 0.1+  | `網路`、`路線` | 浮點數 | Length | 以**公尺**（m）計算的長度。 |
| 等級 | 0.2+   | `建築` | 整數 | Level | 建築升級進度。 |
| 速限 | 1.0+   | `網路` | 浮點數 | Limit | 以**每小時公里數**（km/h）計算的速度限制。 |
| 車型 | 1.0+   | `路線` | 字串 | Model | 路線所使用的車型資產名稱。 |
| 名稱 | 0.1+    | `區域`、`建築`、<br/>`網路`、`興趣點`、<br/>`路線`、`分區` | 字串 | Name | 圖徵名稱。 |
| 物體 | 0.1+  | `區域`、`建築`、<br/>`網路`、`興趣點`、<br/>`路線`、`分區` | 字串 | Object | 遊戲內物體的概括分類。 <br/>所有可能的數值請參考[物體列表](Values-zh#物體)。 |
| 乘客 | 1.0+ | `路線` | 整數 | Passenger | 乘客數量。 |
| 產品 | 0.2+ | `建築` | 字串 | Product | 店鋪或工廠生產的商品。 |
| 利潤 | 1.0+  | `區域`、`建築` | 浮點數 | Profit | 以**每月收入**（₡/month）計算的公司<u>平均</u>利潤。 |
| 居民 | 0.2+ | `區域`、`建築` | 整數／複合（整數） | Resident | 居民數量。 <ul> <li>開啟[計入無家可歸者](#count-homeless-residents)時，將納入無家可歸者的居民數量。</li> <li>開啟[依性別統計](#separate-by-gender)時，將變為複合屬性，並輸出以下欄位：</li> <ul> <li>GeoJSON：`Resident_Female`、`Resident_Male`</li> <li>Shapefile：`Rsdt_fmle`、`Rsdt_male`</li> </ul> </ul> |
| 路線 | 1.0+   | `路線` | 字串 | Route | 路線編號或縮寫。 <br/>開啟[使用 Extended Transport Manager 縮寫](#use-extended-transport-manager-acronyms)時，編號將被替換為該模組之設定。 |
| 性別比 | 1.0+ | `區域`、`建築` | 浮點數 | SexRatio | 以**百分比**（%）計算的男性人口對女性人口比例。 |
| 站點 | 1.0+    | `路線` | 整數 | Stop | 路線的站點數量。 |
| 風格 | 0.1.1+  | `建築`、`分區` | 字串 | Theme | 資產的風格。 <br/>開啟[納入資產包](#treat-asset-packs-as-themes)時，Carto 將資產包視為風格，並將其名稱列入屬性欄位中。|
| 運輸 | 1.0+ | `路線` | 字串 | Transport | 路線的運輸模式。 <br/>所有可能的數值請參考[運輸列表](Values-zh#運輸)。 |
| 解鎖 | 0.1+ | `區域` | 布林／整數 | Unlocked | 地圖區塊的購買狀態。 <ul> <li>輸出為 GeoJSON 時：布林 (`true`、`false`)</li> <li>輸出為 Shapefile 時：整數 (`1`、`0`)</li> </ul> |
| 使用率 | 1.0+   | `路線` | 浮點數 | Usage | 以**百分比**（%）計算的路線使用率。 |
| 載具 | 1.0+ | `路線` | 整數 | Vehicle | 路線上的載具數量。 |
| 車流 | 1.0+  | `網路` | 浮點數 | Volume | **中午 12 時**的**每小時**車流量（car/h）。 |
| 薪資 | 1.0+    | `區域`、`建築` | 浮點數 | Wage | 勞工的**每月平均薪資**（₡/month）。 <br/>開啟[僅計入應納稅所得](#include-only-taxable-income)時，將總所得替換為應納稅所得。 |
| 重量 | 1.0+  | `路線` | 整數 | Weight | 以**公克**（g）計算的貨物重量。 |
| 寬度 | 0.1+   | `網路` | 浮點數 | Width | 以**公尺**（m）計算的寬度。 |
| 分區名稱 | 1.0+    | `建築` | 字串 | Zone | 分區類型的名稱。 |
| 分區 | 0.2+  | `建築`、`分區` | 字串 | Zoning | 指定的開發用途。<br/>所有數值：<ul> <li>`None`</li> <li>`Commercial`</li> <li>`Industrial`</li> <li>`Office`</li> <li>`Residential`</li> </ul>當[分區顯示模式](#display-modes)被設為「所有」時，各數值間將以逗號分隔。 |

> [!IMPORTANT]
> **你是來自 0.x 版本的使用者嗎？** \
> 「高度」欄位已更名為**高程**屬性，使其定義更加準確。

<a id="employee-labor-disambiguation"></a>

> [!TIP]
> 勞工與員工屬性的區別：
>
> * **員工** — 在區域或建築內**就業**的人數。
> * **勞工** — 在區域或建築內**居住**的就業者人數。

## 投影設定

第四個分頁是**投影**分頁，在此可調整空間資料的投影中心與坐標參考系統（CRS）。

Carto 預設使用 **WGS84**，但你也可以選擇 **UTM**（通用橫麥卡托投影）或自訂的**橫麥卡托投影**。

### WGS84

![WGS84 模式的投影分頁。](./src/Tab-Projection-zh.png)

在 WGS84 模式下，你必須輸入地圖中心的經度（X 坐標）與緯度（Y 坐標）。如果沒有特定要投影的地點，兩欄填 `0` 即可。

你可以透過 Google Maps 找出一個地點的經緯度。如下圖所示，在地圖空白處點擊右鍵後，選擇選單中的數字串即可複製其坐標。請注意圖中的坐標順序為「緯度、經度」（即 Y 坐標、X 坐標）。

![由 Google Maps 複製坐標。](./src/Projection-Google-Maps-zh.png)

> [!NOTE]
> 儘管列在「投影」選單中，**WGS84 實際上並不是一種投影法**。 \
> 它是對「基於 WGS84 大地基準的地理坐標系統」的簡便稱呼。

### UTM

![UTM 模式的投影分頁。](./src/Tab-Projection-UTM-zh.png)

UTM 模式使用 WGS84 / UTM 投影法（北半球為 EPSG: `32601-32660`、南半球為 EPSG: `32701-32760`），除了坐標外你還需要提供：

* 坐標所在的半球
* UTM 分區編號

瞭解詳情：[維基百科 – UTM](https://zh.wikipedia.org/wiki/通用横轴墨卡托投影)

### 橫麥卡托投影

![橫麥卡托投影模式的投影分頁。](./src/Tab-Projection-TM-zh.png)

你也可以使用自訂的[橫麥卡托投影](https://zh.wikipedia.org/wiki/橫軸麥卡托投影)。除了坐標外，你需要提供：

* 參考橢球體
* 投影原點坐標（經緯度）
* 東距與北距偏移
* 尺度係數
* （選填）赫爾默特轉換（Helmert transformation）的參數，用於將目前的大地基準轉換至 WGS84。

如果你不確定上述數值為何，你可以在 [epsg.io](https://epsg.io) 或 [SpatialReference.org](https://spatialreference.org/) 查看投影的 OGC WKT 投影法定義。

> [!NOTE]
> 上述網站可能會提供不正確的轉換係數。若對係數有疑問時，你可以與 GIS 軟體（如 QGIS、ArcGIS）內的資訊互相比對。

> [!IMPORTANT]
> Carto 支援符合以下條件的橫麥卡托投影：
>
> * 長度單位為**公尺**（EPSG: 9001），角度單位為**度**（EPSG: 9102）。
> * **X 軸為東西向**（正方向往東），**Y 軸為南北向**（正方向往北）。

> [!WARNING]
> 為將 GeoTIFF 投影至自訂的橫麥卡托投影中，Carto 使用了非標準的 GDAL 地理鍵 [GeogTOWGS84GeoKey](https://github.com/opengeospatial/geotiff/issues/6)（代號：2062）。 \
> 在此情況下，**Carto 無法保證檔案的相容性** – 部分 GIS 工具可能無法讀取這類檔案。

<details>
<summary>展開設定範例</summary>

#### 範例 1 － TWD97 橫麥卡托二度分帶［121 分帶］（EPSG: 3826）

[**EPSG: 3826**](https://epsg.io/3826) 是臺灣自 2000 年代初以來常用的投影之一，其 WKT 定義如下：

```text
PROJCS["TWD97 / TM2 zone 121",
    GEOGCS["TWD97",
        DATUM["Taiwan_Datum_1997",
            SPHEROID["GRS 1980",6378137,298.257222101],
            TOWGS84[0,0,0,0,0,0,0]],
        PRIMEM["Greenwich",0,
            AUTHORITY["EPSG","8901"]],
        UNIT["degree",0.0174532925199433,
            AUTHORITY["EPSG","9122"]],
        AUTHORITY["EPSG","3824"]],
    PROJECTION["Transverse_Mercator"],
    PARAMETER["latitude_of_origin",0],
    PARAMETER["central_meridian",121],
    PARAMETER["scale_factor",0.9999],
    PARAMETER["false_easting",250000],
    PARAMETER["false_northing",0],
    UNIT["metre",1,
        AUTHORITY["EPSG","9001"]],
    AXIS["Easting",EAST],
    AXIS["Northing",NORTH],
    AUTHORITY["EPSG","3826"]]
```

據此，可獲得以下資訊：

* 參考橢球體：`GRS 1980`（EPSG: 7019）。可在 GEOGCS → DATUM → SPHEROID 中找到。
* 原點經度：`121`。在名為 `central_meridian` 的 PARAMETER 屬性中找到。
* 原點緯度：`0`。在名為 `latitude_of_origin` 的 PARAMETER 屬性中找到。
* 東距偏移：`250000`。在名為 `false_easting` 的 PARAMETER 屬性中找到。
* 北距偏移：`0`。在名為 `false_northing` 的 PARAMETER 屬性中找到。
* 尺度係數：`0.9999`。在名為 `scale_factor` 的 PARAMETER 屬性中找到。
* 轉換係數：無。你可以留空，或是填入 `0 0 0 0 0 0 0`。

#### 範例 2 - 香港 1980 方格網（EPSG: 2326）

[**EPSG: 2326**](https://epsg.io/2326) 是香港自 1980 年代以來常用的投影之一，其定義如下：

```text
PROJCS["Hong Kong 1980 Grid System",
    GEOGCS["Hong Kong 1980",
        DATUM["Hong_Kong_1980",
            SPHEROID["International 1924",6378388,297],
            TOWGS84[-162.619,-276.959,-161.764,0.067753,-2.243648,-1.158828,-1.094246]],
        PRIMEM["Greenwich",0,
            AUTHORITY["EPSG","8901"]],
        UNIT["degree",0.0174532925199433,
            AUTHORITY["EPSG","9122"]],
        AUTHORITY["EPSG","4611"]],
    PROJECTION["Transverse_Mercator"],
    PARAMETER["latitude_of_origin",22.3121333333333],
    PARAMETER["central_meridian",114.178555555556],
    PARAMETER["scale_factor",1],
    PARAMETER["false_easting",836694.05],
    PARAMETER["false_northing",819069.8],
    UNIT["metre",1,
        AUTHORITY["EPSG","9001"]],
    AUTHORITY["EPSG","2326"]]
```

可獲得以下資訊：

* 參考橢球體：`International 1924`（EPSG: 7022）
* 原點經度：`114.178555555556`
* 原點緯度：`22.3121333333333`
* 東距偏移：`836694.05`
* 北距偏移：`819069.8`
* 尺度係數：`1`
* 轉換係數：`-162.619 -276.959 -161.764 0.067753 -2.243648 -1.158828 -1.094246`。可在 GEOGCS → DATUM → TOWGS84 中找到。

#### 範例 3 - 月球橫麥卡托投影

假設你的城市坐落於地球以外的星球上（例如月球）。你應該如何將城市投影至月球上呢？EPSG 中並沒有對應的投影法代號，而 Carto 中也沒有月球的橢球體…… 所幸 USGS（美國地質調查局）於 2024 年擬定的[月球橫麥卡托投影（LTM）](https://doi.org/10.5066/P13YPWQD)提供了解方。若要在 Carto 中使用自訂的橢球體（例如 IAU 定義的 2015 年月球橢球體），請參考下列步驟：

1. 將**參考橢球體**設為`自訂`。
2. 在「半長軸」輸入 `1737400`，在「扁平率倒數」輸入 `0`。

接著再按照 USGS 的說明文件輸入其餘設定。

</details>

## 雜項設定

最後一個分頁是**雜項分頁**，這些設定根據其影響的項目分為三類：檔案、幾何和屬性。

![雜項分頁。](./src/Tab-Misc-zh.png)

### 檔案

* **輸出高程** – 輸出每個坐標點的高程（Z 值）。 \
  *注意：這可能會顯著增加檔案大小。*
* **輸出最小化 GeoJSON** – 移除 GeoJSON 中無謂的空白與換行以壓縮檔案。 \
  *注意：部分 GIS 工具可能無法讀取最小化 GeoJSON。*
* **播放提示音效**及**顯示完成對話框** – 設定輸出完成後的音訊與視覺提示。

### 幾何

* **輸出關閉路線** – 輸出目前關閉的路線。
* **輸出子建築興趣點** – 將服務升級子建築輸出為獨立興趣點圖徵。
* **輸出無分區單元** – 輸出所有分區單元，即使沒有指定分區。 \
  *注意：根據存檔情況，這可能會大幅增加檔案大小。*

### 屬性

<a id="calculate-map-tile-statistics"></a>

* **計算地圖區塊統計資訊** – 為每個地圖區塊圖徵計算以下屬性數值： \
  `年齡`、`公司`、`員工`、`家庭`、`勞工`、`利潤`、`居民`、`性別比`與`薪資`。 \
  *關閉此選項以獲得與 0.x 版本一致的結果。*

<a id="count-homeless-residents"></a>

* **計入無家可歸者** – 計算`家庭`與`居民`屬性時，加入無家可歸者的數量。 \
  *自遊戲 1.2.0f1 版本（2024 年 12 月 11 日）以來，[無家可歸者被視為城市的有效人口](https://forum.paradoxplaza.com/forum/threads/detailers-patch-2-1-2-0f1-patch-notes.1720277)。關閉此選項以獲得與先前版本一致的結果。*

<a id="display-modes"></a>

* **顯示模式**選單，包含以下選項： \
  *分類：建築顯示模式*、*分類：網路顯示模式*、*分類：興趣點顯示模式* 與 *分區：顯示模式*。 \
  `所有`將輸出所有適用的類別，並以逗號分隔；`單一`將輸出最適合該圖徵的類別。

<a id="road-classification"></a>

* **分類：道路分級方式** – 預設為`原版`，使用遊戲預設的分級方式。 \
  其他選項包含`速限`與`路幅`，其定義如下表所示：

  | 分類 | 速限（km/h） | 路幅（m） |
  | -------- | ------: | --------: |
  | `Small`  |    < 50 |      < 24 |
  | `Medium` |   50–60 |     24–32 |
  | `Large`  |    ≥ 60 |      ≥ 32 |

<a id="treat-pets-as-passengers"></a>

* **乘客：計入寵物** – 將寵物視為一般乘客，加入路線的乘客總量中。 \
  *是的，遊戲將寵物視為一般乘客（截至 1.3.3f1 版本）。*

<a id="separate-by-gender"></a>

* **居民：依性別統計** – 將`居民`屬性分為女性與男性兩欄統計。
  * GeoJSON 欄位名稱：`Resident_Female` 與 `Resident_Male`。
  * Shapefile 欄位名稱：`Rsdt_fmle` 與 `Rsdt_male`。

<a id="treat-asset-packs-as-themes"></a>

* **風格：納入資產包** – 使用資產包名稱為建築或分區單元指定`風格`屬性。

<a id="include-only-taxable-income"></a>

* **薪資：僅計入應納稅所得** – 將總所得替換為應納稅所得。 \
  公式：應納稅所得 = 總所得 − 免稅額 \
  *截至 1.6.2f1 版本，各教育水準居民的免稅額：*

  | 教育水準 | 免稅額（₡／月） |
  | ------- | -------------: |
  | 未受教育 |         ₡ 1200 |
  | 教育不良 |         ₡ 1500 |
  | 受過教育 |         ₡ 2000 |
  | 教育良好 |         ₡ 2500 |
  | 高等教育水準 |      ₡ 3000 |

#### 模組整合

以下設定僅會在偵測到對應模組後出現：

<a id="use-zone-color-changers-colors"></a>

* **顏色：使用 Zone Color Changer 分區顏色** – 當 [Zone Color Changer](https://mods.paradoxplaza.com/mods/81568/Windows) ([GitHub](https://github.com/JadHajjar/ZoneColorChanger-CSII)) 載入後出現。 \
  *將分區的顏色欄位替換為 Zone Color Changer 模組中指定的色彩。*

<a id="use-extended-transport-manager-acronyms"></a>

* **路線：使用 Extended Transport Manager 縮寫** – 當 [Extended Transport Manager](https://mods.paradoxplaza.com/mods/74238/Windows) ([GitHub](https://github.com/klyte45/CS2-ExtendedTransportManager)) 載入後出現。 \
  *將路線的路線欄位替換為 Extended Transport Manager 模組指定的縮寫。*

## 輸出檔案

點擊一般分頁中的「**輸出檔案**」按鈕即可輸出檔案。輸出完成後，點擊「**檢視輸出位置**」按鈕即可開啟輸出的資料夾（預設為 `C:\Users\<UserName>\AppData\LocalLow\Colossal Order\Cities Skylines II\ModsData\Carto`，[你也可以更改成其他位置](#輸出位置)）。由於 Carto 僅能在存檔或編輯器載入後收集必要的資訊，因此「輸出檔案」按鈕在載入前無法選取。

點擊「**重置設定**」按鈕可重置所有設定。為防止誤觸，點擊後將會出現一個確認視窗。

## 輸出完了，然後呢？

檔案輸出完成後，你應該如何使用與檢視這些資料呢？

### GIS 軟體

GIS 軟體是最為推薦的途徑，因為它不僅是檢視與編輯空間資料的平臺，也提供了一系列深度分析的工具。

* [QGIS](https://www.qgis.org/) 是一款免費、開源的軟體，且擁有眾多由志願者維護的插件，是 Carto 最推薦的平臺。詳情請參考[使用 Carto 與 QGIS 製作地圖](Tutorial-zh)的教學。
* [ArcGIS Pro](https://pro.arcgis.com/en/pro-app/latest/get-started/get-started.htm) 是 Esri 開發的付費軟體。與其線上版本（ArcGIS Online）相比，桌面版本提供了更多分析工具。（如果你有使用憑證的話，推薦）

### 線上檢視器

如果你想要檢視輸出的檔案，卻苦於無法使用 GIS 軟體，你可以參考下列的網站：

* [mapshaper](https://mapshaper.org/) 支援 GeoJSON 與 Shapefile 格式。該網站支援多圖層檢視，且載入速度很快。（推薦）
* [geojson.io](https://geojson.io/) 支援 GeoJSON。該網站支援編輯圖形邊界，並允許設定簡單的樣式。（推薦）
* [ArcGIS Online](https://maps.arcgis.com/apps/mapviewer/index.html) 支援 GeoJSON、Shapefile 與 GeoTIFF，但是需要購買使用憑證。（除非你有憑證，否則不推薦）
* [Survey Transfer](https://app.surveytransfer.net/) 支援 GeoJSON、Shapefile 與 GeoTIFF。該網站僅提供新註冊帳號 14 天免費試用。（不推薦）

### 程式套件

如果你想要開發使用 Carto 輸出資料的應用程式，你可以參考下列的套件：

* [GDAL](https://github.com/OSGeo/gdal) 是地理空間檔案格式的轉換器。
* [GeoPandas](https://github.com/geopandas/geopandas) 是一個 Python 套件，你可以使用 `GeoDataFrame` 類別存取圖徵。
* [sf](https://github.com/r-spatial/sf) 是一個 R 套件，你可以使用 `sf` 類別存取圖徵。

更多資訊請參閱 [Awesome GIS](https://github.com/sshuair/awesome-gis)。

## 使用範例

你可以在 QGIS 等軟體中對各種圖徵套用樣式，如下方展示的範例：

* 一張經典街道圖，使用區域、建築、網路、興趣點、地形、水體等圖徵：

  <img alt="經典的街道圖。" src="./src/Example-1.png" width=600 />

* 展示城市中各行政區產出值的地圖，僅使用區域圖徵： \
  *產出值定義為 公司 × 利潤。*

  <img alt="經濟報告地圖。" src="./src/Example-2.png" width=600 />

* 展示城市中飲料行業激烈競爭的地圖，使用區域、建築與水體圖徵：

  <img alt="飲料產業地圖。" src="./src/Example-3.png" width=600 />

* 你也可以使用建築、網路、分區等圖徵輔助空間對位：

  <img alt="空間對位的應用。" src="./src/Example-4.png" width=600 />

## 回饋與聯繫

你可以透過下列途徑提供回饋及聯繫我：

* 🌐 [Paradox Forum](https://forum.paradoxplaza.com/forum/threads/carto.1699089/)
* 🛜 [Cities: Skylines Modding](https://discord.gg/HTav7ARPs2) – *僅英文*
* 🛜 [Cities: Skylines Taiwan Assets](https://discord.gg/Gz4K66jT64) – *偏好中文*
* 📧 [4alpelna4lve@gmail.com](mailto:4alpelna4lve@gmail.com)

 請使用 GitHub 的[問題](https://github.com/taipei-native/Carto/issues)或[討論區](https://github.com/taipei-native/Carto/discussions)回報複雜的錯誤或開啟深度討論；討論串並不適合追蹤這些內容。

## 參見

* [[Carto／QGIS 教學|Tutorial-zh]]
* [[更新紀錄|Changelog-zh]]
* [[屬性數值列表|Values-zh]]
