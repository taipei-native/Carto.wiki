<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./src/Banner-Dark.png">
        <source media="(prefers-color-scheme: light)" srcset="./src/Banner-Bright.png">
        <img alt="Carto Logo" src="./src/Banner-Bright.png" width=300>
    </picture>
    <br />
    [[English|Home]] · [[日本語|Home-ja]]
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
> 這篇手冊適用於版本 **1.0**。 \
> 過時版本： *[0.2](https://github.com/taipei-native/Carto/wiki/Home/595dbe898804208c411b969809ad12729d1df5d9) · [0.3](https://github.com/taipei-native/Carto/wiki/Home/3274fae4b2cb3832ada269b2116b2d59fd05cc86)*

## 新聞

### 瞧瞧 Carto 1.0

*Taipei Native — 2025 年 8 月 15 日*

經過了漫長的等待，Carto 截至目前為止最大的更新來啦！版本 1.0 除了將模組完全重寫之外，也包含了效能提升與全新功能，詳情請參閱 [[更新紀錄|Changelong-zh]] 。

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

## 圖徵設定

第二個分頁是**圖徵**分頁，你可以在此選擇輸出的圖徵類型。

![圖徵分頁。](./src/Tab-Feature-zh.png)

所有的圖徵預設都會被輸出，你也可以自行勾選需要的圖徵種類：

| 圖徵名稱 | 資料類型 | 內容 | 預覽 |
| ------------ | --------- | -------- | ------- |
| 區域         | 向量    | <ul> <li>行政區</li> <li>地圖區塊</li> </ul> | <img alt="區域" src="./src/Features-Area.png" width=200 /> |
| 建築     | 向量    | <ul> <li>建築物</li> <li>垃圾掩埋場</li> <li>特化工業區</li> </ul> | <img alt="建築" src="./src/Features-Building.png" width=200 /> |
| 網路      | 向量    | <ul> <li>人行道</li> <li>道路</li> <li>跑道與滑行道</li> <li>航道</li> <li>軌道</li> </ul> | <img alt="網路" src="./src/Features-Network.png" width=200 /> |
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
| 邊界 | 0.1+ | `區域`, `建築`, <br/>`網路`, `分區` | 多邊形 | 圖徵的外圍輪廓。<ul> <li>對 `建築` 圖徵而言，這表示建築的「碰撞區域」。</li> <li>對 `網路` 圖徵而言，這表示網路的「占地範圍」。</li> </ul> |
| 中心線 | 0.1+ | `網路`, <br/>`路線` | 線 | 網路的中心線，常用於路網分析。 |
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
| 地址 | 0.2+ | `建築`、`興趣點` | 複合（字串、整數） | Address | The in-game address of the structure. This attribute is a **composite attribute**. Three fields will be exported: <ul> <li>GeoJSON: `Address_District`, `Address_Street`, `Address_Number`.</li> <li>Shapefile: `Addr_dist`, `Addr_strt`, `Addr_nmbr`.</li> </ul> The objects doesn’t belong any districts will be classified as **(Unincorporated Area)**, and the ones without a house number are assigned the default of 0. |
| 年齡 | 1.0+     | `區域`、`建築` | 浮點數 | Age | The average resident age in **years**. |
| 面積 | 0.1+    | `區域`  | 浮點數 | Area | The total area in **square meters** (m²). |
| 資產 | 0.1+   | `建築`、`網路` | 字串 | Asset | The title of the asset. |
| 品牌 | 0.2+   | `建築` | 字串 | Brand | The name of the enterprise renting the property. |
| 分類 | 0.1+ | `建築`、`網路`、<br/>`興趣點` | 字串 | Category | The sub-type of the in-game objects. <ul> <li>See the [Category List](Values#category) for all possible values.</li> <li>A feature can have multiple categories when the [Category Display Mode](#display-modes) dropdown is set to *All*. These values are separated by commas.</li> </ul> |
| 顏色 | 0.1.1+  | `路線`、`分區` | 字串 | Color | The route or zoning color. <br/>When the [Use Zone Color Changer’s Colors](#use-zone-color-changers-colors) option is enabled, the value will be replaced by the mod’s current settings.  |
| 公司 | 0.2.2+ | `區域` | 整數 | Company | Number of companies in the area. <br/>Carto regards a factory or a store as one company, even under the same brand. |
| 密度 | 0.1.1+ | `分區` | 字串 | Density | The development intensity of the zoning type. <br/>Values: <ul> <li>`Generic` — *Unspecified*</li> <li>`Low`</li> <li>`Medium`</li> <li>`High`</li> </ul> |
| 方向 | 0.1+ | `網路` | 字串 | Direction | The direction in which vehicles move. <br/>Values: <ul> <li>`Both`</li> <li>`Backward`</li> <li>`Forward`</li> </ul> |
| 高程 | 0.1+ | `建築`, `網路` | 浮點數 | Elevaton | The average elevation in **meters** (m). |
| 員工 | 0.2+ | `區域`, `建築` | 整數 | Employee | The number of workers *employed* in the area. <br/>[See Labor vs. Employee.](#employee-labor-disambiguation) |
| 形式 | 0.1+    | `網路` | 字串 | Form | The form of the network. <br/>Values: <ul> <li>`Normal` — *Ground level*</li> <li>`Elevated`</li> <li>`Tunnel`</li> </ul> |
| 家庭 | 0.2+ | `區域`, `建築` | 整數 | Household | The number of households. <br/>When the [Count Homeless Residents](#count-homeless-residents) option is enabled, the homeless living in the parks are included. |
| 勞工 | 1.0+   | `區域`, `建築` | 整數 | Labor | The number of employed residents. <br/>[See Labor vs. Employee.](#employee-labor-disambiguation) |
| 車道 | 1.0+    | `網路` | 整數 | Lane | The number of motorized vehicle lanes. |
| 長度 | 0.1+  | `網路`, `路線` | 浮點數 | Length | The length in **meters** (m). |
| 等級 | 0.2+   | `建築` | 整數 | Level | The building upgrade level. |
| 速限 | 1.0+   | `網路` | 浮點數 | Limit | The speed limit in **kilometers per hour** (km/h). |
| 車型 | 1.0+   | `路線` | 字串 | Model | The asset title of the vehicles on the route. |
| 名稱 | 0.1+    | `區域`, `建築`, <br/>`網路`, `興趣點`, <br/>`路線`, `分區` | 字串 | Name | The name of the feature. |
| 物體 | 0.1+  | `區域`, `建築`, <br/>`網路`, `興趣點`, <br/>`路線`, `分區` | 字串 | Object | The general classification of in-game objects. <br/>See the [Object List](Values#object) for all possible values. |
| 乘客 | 1.0+ | `路線` | 整數 | Passenger | The number of the passengers. |
| 產品 | 0.2+ | `建築` | 字串 | Product | The merchandise sold by stores or factories. |
| 利潤 | 1.0+  | `區域`, `建築` | 浮點數 | Profit | The average profit of companies in **¢ per month** (¢/month). |
| 居民 | 0.2+ | `區域`, `建築` | 整數／複合（整數） | Resident | The number of residents. <ul> <li>When the [Count Homeless Residents](#count-homeless-residents) option is enabled, the homeless living in the parks are included.</li> <li>Split by gender if [Separate by Gender](#separate-by-gender) is enabled:</li> <ul> <li>GeoJSON: `Resident_Female`, `Resident_Male`</li> <li>Shapefile: `Rsdt_fmle`, `Rsdt_male`</li> </ul> </ul> |
| 路線 | 1.0+   | `路線` | 字串 | Route | The route number or acronym. <br/>When the [Use Extended Transport Manager Acronyms](#use-extended-transport-manager-acronyms) option is enabled, the values are replaced by those defined in Extended Transport Manager. |
| 性別比 | 1.0+ | `區域`, `建築` | 浮點數 | SexRatio | The male-to-female ratio in **percentage** (%). |
| 站點 | 1.0+    | `路線` | 整數 | Stop | The number of stops on the route. |
| 風格 | 0.1.1+  | `建築`, `分區` | 字串 | Theme | The style of the assets. <br/>When [Treat Asset Packs as Themes](#treat-asset-packs-as-themes) option is enabled, the asset pack names are included. |
| 運輸 | 1.0+ | `路線` | 字串 | Transport | The transport mode of the route. <br/>See the [Transport List](Values#transport) for all possible values. |
| 解鎖 | 0.1+ | `區域` | 布林／整數 | Unlocked | The purchase status of the map tiles. <ul> <li>When exported to GeoJSON: 布林 (`true`, `false`)</li> <li>When exported to Shapefile: 整數 (`1`, `0`)</li> </ul> |
| 使用率 | 1.0+   | `路線` | 浮點數 | Usage | The usage rate of the route in **percentage** (%). |
| 載具 | 1.0+ | `路線` | 整數 | Vehicle | The number of the vehicles on the route. |
| 車流 | 1.0+  | `網路` | 浮點數 | Volume | The traffic volume in **cars per hour** (cars/h) at **12PM**. |
| 薪資 | 1.0+    | `區域`, `建築` | 浮點數 | Wage | The average wage of labors in **¢ per month** (¢/month). <br/>When [Include Only Taxable Income](#include-only-taxable-income) option is enabled, shows taxable income instead of gross. |
| 重量 | 1.0+  | `路線` | 整數 | Weight | The total cargo weight in **grams** (g). |
| 寬度 | 0.1+   | `網路` | 浮點數 | Width | The width in **meters** (m). |
| 分區名稱 | 1.0+    | `建築` | 字串 | Zone | The name of the zoning type. |
| 分區 | 0.2+  | `建築`, `分區` | 字串 | Zoning | The classification of designated development purposes. <br/>Values: <ul> <li>`None`</li> <li>`Commercial`</li> <li>`Industrial`</li> <li>`Office`</li> <li>`Residential`</li> </ul> A feature can have multiple categories when the [Zoning Display Mode](#display-modes) dropdown is set to *All*. These values are separated by commas. |

> [!IMPORTANT]
> **Coming from version 0.x?** \
> The *Height* attribute has been renamed to **Elevation** to better reflect its meaning and to align with the raster geometry term.

<a id="employee-labor-disambiguation"></a>

> [!TIP]
> Difference between Employee and Labor:
>
> * **Employee** — Number of people *working in* the area or building.
> * **Labor** — Number of employed people *living in* the area or building.

## 投影設定

The fourth tab is the **Projection** tab, where you can configure how your map data is projected onto real-world coordinates. To achieve accurate geospatial alignment, two key pieces of information are required: the coordinates of the map center and the **coordinate reference system** (CRS).

By default, Carto uses **WGS84**, but you can also select **UTM** (Universal Transverse Mercator) or define a custom **Transverse Mercator** projection.

### WGS84

![The Projection tab in WGS84 mode.](./src/Tab-Projection-zh.png)

In WGS84 mode, you must enter the *longitude* (X coordinate) and *latitude* (Y coordinate) of your map center. You can use online tools like Google Maps to determine these coordinates. Leaving both values at `0` disables projection.

To find coordinates, right-click any location on Google Maps, then copy the coordinates that display.

![Copying the coordinate on Google Maps.](./src/Projection-Google-Maps-zh.png)

> [!NOTE]
> While listed under the *Projection* dropdown, WGS84 is **not technically a projection**. \
> It refers to a *Geographic Coordinate System* (GCS) based on the WGS84 datum.

### UTM

![The Projection tab in UTM mode.](./src/Tab-Projection-UTM-zh.png)

This mode uses the WGS84 / UTM projection system (EPSG codes: `32601–32660` for the northern hemisphere and `32701–32760` for the southern hemisphere). In addition to map center coordinates, you need to specify:

* Hemisphere (northern or southern)
* UTM zone number

Learn more: [Wikipedia – UTM](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system)

### Transverse Mercator

![The Projection tab in Transverse Mercator mode.](./src/Tab-Projection-TM-zh.png)

This mode allows full control over projection parameters using a custom [Transverse Mercator projection](https://en.wikipedia.org/wiki/Transverse_Mercator_projection) (TM). You’ll need to specify:

* Reference ellipsoid
* Projection origin coordinates (longitude and latitude)
* False easting and false northing
* Scale factor
* (Optional) Helmert transformation parameters to convert the custom datum to WGS84

If you’re unsure of any values, check the OGC WKT (Well-Known Text) definition for your projection using [epsg.io](https://epsg.io) or [SpatialReference.org](https://spatialreference.org/).

> [!NOTE]
> These sites may list incorrect transformation parameters—if in doubt, refer to your GIS software (e.g. QGIS, ArcGIS).

> [!IMPORTANT]
> Carto supports Transverse Mercator projections that meet the following criteria:
>
> * Uses **meters** (EPSG: 9001) as the linear unit and **degrees** (EPSG: 9102) as the angular unit.
> * Defines the **X-axis as easting** (east) and the **Y-axis as northing** (north).

> [!WARNING]
> To reproject GeoTIFFs using a custom TM projection, Carto relies on the non-standard GDAL GeoKey [GeogTOWGS84GeoKey](https://github.com/opengeospatial/geotiff/issues/6) (ID: 2062). \
> **Compatibility is not guaranteed.** Some GIS tools may not recognize or correctly interpret it.

<details>
<summary>Expand to view configuration examples.</summary>

#### Example 1 - TWD97 / TM2 zone 121 (EPSG: 3826)

[**EPSG: 3826**](https://epsg.io/3826) is the official projection for Taiwan since the early 2000s. The WKT snippet looks like this:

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

From this, we extract:

* Reference ellipsoid: `GRS 1980` (EPSG: 7019). Found under GEOGCS → DATUM → SPHEROID.
* Origin longitude: `121`. Found in the PARAMETER with the name `central_meridian`.
* Origin latitude: `0`. Found in the PARAMETER with the name `latitude_of_origin`.
* False easting: `250000`. Found in the PARAMETER with the name `false_easting`.
* False northing: `0`. Found in the PARAMETER with the name `false_northing`.
* Scale factor: `0.9999`. Found in the PARAMETER with the name `scale_factor`.
* Transform parameter: none. You can either leave it empty, or fill with `0 0 0 0 0 0 0`.

#### Example 2 - Hong Kong 1980 Grid System (EPSG: 2326)

[**EPSG: 2326**](https://epsg.io/2326) has this definition:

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

* Reference ellipsoid: `International 1924` (EPSG: 7022)
* Origin longitude: `114.178555555556`
* Origin latitude: `22.3121333333333`
* False easting: `836694.05`
* False northing: `819069.8`
* Scale factor: `1`
* Transform parameter: `-162.619 -276.959 -161.764 0.067753 -2.243648 -1.158828 -1.094246`. Found under GEOGCS → DATUM → TOWGS84.

#### Example 3 - Lunar Transverse Mercator

Let’s say you’re building a city… on the Moon. There’s no EPSG code, and Carto doesn’t include lunar ellipsoids by default. Fortunately, the [Lunar Transverse Mercator (LTM)](https://doi.org/10.5066/P13YPWQD) system, released by USGS in 2024, provides a solution. To define a custom ellipsoid (e.g. the 2015 ellipsoid defined by IAU) in Carto:

1. Set **Reference Ellipsoid** to `Custom`.
2. Enter `1737400` for the semi-major axis, and `0` for the inverse flattening.

Then, configure the rest of the projection parameters as per USGS documentation.

</details>

## 雜項設定

The final tab is the **Miscellaneous** tab, which includes additional configuration options grouped into three sections: *File*, *Geometry*, and *Attribute*.

![The Miscellaneous tab](./src/Tab-Misc-zh.png)

### File options

* **Output Elevation** – Includes elevation (Z value) in each vector vertex. \
  *Note: this may significantly increase the file size.*
* **Output Minimized GeoJSON** – Removes unnecessary whitespace and line breaks from the GeoJSON output to reduce file size. \
  *Note: Some GIS tools may have trouble reading minimized files.*
* **Play Completion Sound** and **Show Completion Dialog** – Toggles for audio and visual notifications upon export completion.

### Geometry options

* **Export Inactive Routes** – Includes disabled transport routes in the export.
* **Export Service Upgrade Building POIs** – Exports service upgrade buildings as individual POI features.
* **Export Unzoned Cells** – Exports all zoning cells, including unzoned ones. This may **greatly increase the file size** depending on the save data.

### Attribute options

<a id="calculate-map-tile-statistics"></a>

* **Calculate Map Tile Statistics** – Generates statistical data for each map tile, including attributes: \
  `Age`, `Company`, `Employee`, `Household`, `Labor`, `Profit`, `Resident`, `Sex Ratio` & `Wage`. \
  *Disabling this produces results compatible with version 0.x.*

<a id="count-homeless-residents"></a>

* **Count Homeless Residents** – Includes homeless citizens in the `Household` and `Resident` attributes. \
  *Since game version 1.2.0f1 (December 11, 2024), [the homeless citizens are considered as valid population](https://forum.paradoxplaza.com/forum/threads/detailers-patch-2-1-2-0f1-patch-notes.1720277). Disable this for compatibility with earlier versions.*

<a id="display-modes"></a>

* **Display Mode** dropdowns, namely: \
  *Category: Building Display Mode*, *Category: Network Display Mode*, *Category: POI Display Mode*, and *Zoning: Display Mode*. \
  *All* exports all valid categories (comma-separated); *Single* exports only the most appropriate one per feature.

<a id="road-classification"></a>

* **Category: Road Classification** – Defaults to *Vanilla*, which uses the game’s built-in hierarchy. \
  Other options include *Speed Limit* and *Width*, defined as:

  | Category | Speed Limit (km/h) | Width (m) |
  | -------- | -----------------: | --------: |
  | `Small`  |               < 50 |      < 24 |
  | `Medium` |              50–60 |     24–32 |
  | `Large`  |               ≥ 60 |      ≥ 32 |

<a id="treat-pets-as-passengers"></a>

* **Passenger: Treat Pets as Passengers** – Includes pets when calculating total passenger counts per route. \
  *Yes, the game does count pets as passengers (as of version 1.3.3f1).*

<a id="separate-by-gender"></a>

* **Resident: Separate by Gender** – Splits the Resident attribute into two fields for male and female populations.
  * GeoJSON field names: `Resident_Female` & `Resident_Male`.
  * Shapefile field names: `Rsdt_fmle` & `Rsdt_male`.

<a id="treat-asset-packs-as-themes"></a>

* **Theme: Treat Asset Packs as Themes** – Assigns the same Theme attribute to all buildings and zoning cells from the same asset pack, using the pack’s name.

<a id="include-only-taxable-income"></a>

* **Wage: Include Only Taxable Income** – Replaces gross income with taxable income in the Wage attribute. \
  Formula: Taxable Income = Gross Income − Exemptions. \
  *The table of each education level’s exemption, as of game version 1.3.3f1:*

  | Education Level | Exemption (¢/month) |
  | --------------- | ------------------: |
  | Uneducated      |              ¢ 1500 |
  | Poorly educated |              ¢ 1800 |
  | Educated        |              ¢ 2100 |
  | Well educated   |              ¢ 2400 |
  | Highly educated |              ¢ 2700 |

#### Mod Integration

These options only appear when the respective mods are detected.

<a id="use-zone-color-changers-colors"></a>

* **Color: Use Zone Color Changer Colors** – Appears when [Zone Color Changer](https://mods.paradoxplaza.com/mods/81568/Windows) ([GitHub](https://github.com/JadHajjar/ZoneColorChanger-CSII)) is loaded. \
  *Overrides zoning colors with those defined by the mod.*

<a id="use-extended-transport-manager-acronyms"></a>

* **Route: Use Extended Transport Manager Acronyms** – Appears when [Extended Transport Manager](https://mods.paradoxplaza.com/mods/74238/Windows) ([GitHub](https://github.com/klyte45/CS2-ExtendedTransportManager)) is loaded. \
  *Replaces route numbers with the acronyms defined by the mod.*

## 輸出檔案

Click **Export Files** on the General tab to export in-game objects and data. Once the export finishes, click **Open Export Directory** to access the output folder (`C:\Users\<UserName>\AppData\LocalLow\Colossal Order\Cities Skylines II\ModsData\Carto`). Since Carto can only collect the relevant data after a save is loaded or an editor is launched, *Export Files remains disabled until the condition is met.*

You can reset all settings by clicking **Reset Settings**. To prevent accidental clicks, a confirmation dialog displays.

## 輸出完了，然後呢？

After you export the files, how do you view and use the data?

### Use Carto data with GIS software

We recommend GIS software because it provides not only a powerful platform to view and edit the data, but also a set of tools to perform in-depth geographical analysis:

* [QGIS](https://www.qgis.org/) is free, open-source software with numerous plug-ins developed and maintained by volunteers, which is why it’s recommended. Here’s a [[step-by-step tutorial|Tutorial]] to export maps with Carto and QGIS.
* [ArcGIS Pro](https://pro.arcgis.com/en/pro-app/latest/get-started/get-started.htm) is paid software developed by Esri. Compared to its online version (ArcGIS Online), the desktop version has many more analysis tools you can choose from (recommended if you have a license).

### Use Carto data with online viewers

If you want to visualize the exported files but don’t have access to GIS software, you can use these sites to upload and view your geospatial data:

* [mapshaper](https://mapshaper.org/) supports GeoJSON and Shapefile. You can import multiple layers and the file-loading process is efficient. (Recommended)
* [geojson.io](https://geojson.io/) supports GeoJSON. You can edit the shape and change the color at the same time. (Recommended)
* [Survey Transfer](https://app.surveytransfer.net/) supports GeoJSON, Shapefile, and GeoTIFF. The website requires you to register your account only with a 14-day free trial. (Not recommended)
* [ArcGIS Online](https://maps.arcgis.com/apps/mapviewer/index.html) supports GeoJSON, Shapefile, and GeoTIFF. However, you have to purchase the license to access the features. (Not recommended if you don’t have a license.)

### Use Carto data with geospatial libraries

If you want to develop an application that works with the data, consider these libraries:

* [GDAL](https://github.com/OSGeo/gdal) is a library that serves as a convertor between multiple geospatial data formats.
* [GeoPandas](https://github.com/geopandas/geopandas) is a Python library where you can access data by the class `GeoDataFrame`.
* [sf](https://github.com/r-spatial/sf) is an R library where you can access data by the class `sf` (simple feature).

You can find more information on this topic at [Awesome GIS](https://github.com/sshuair/awesome-gis).

## 使用範例

You can change the display of data like points of interest using Carto styles in tools like QGIS.

* A classic street map using Area, Building, Network (Edge), POI, Terrain, and Water Bodies features:

  <img alt="Classic street map." src="./src/Example-1.png" width=600 />

* A map showing the output value of each district in the city, using Area features only: \
  *The ouput value is defined as Company attribute × Profit attribute.*

  <img alt="Economy report map." src="./src/Example-2.png" width=600 />

* A map showing the fierce competition of the beverage industry in the city, using Area, Building, and Water Bodies features:

  <img alt="Beverage industry map." src="./src/Example-3.png" width=600 />

* This is an example showing that you can use Building, Network, and Zoning features to assist your georeferencing process:

  <img alt="Application in georeferencing." src="./src/Example-4.png" width=600 />

## 回饋與聯繫

You can reach me at:

* 🌐 [Paradox Forum](https://forum.paradoxplaza.com/forum/threads/carto.1699089/)
* 🛜 [Cities: Skylines Modding](https://discord.gg/HTav7ARPs2) - *English ONLY*
* 🛜 [Cities: Skylines Taiwan Assets](https://discord.gg/Gz4K66jT64) - *Chinese preferred*
* 📧 [4alpelna4lve@gmail.com](mailto:4alpelna4lve@gmail.com)

 Use GitHub’s [issues](https://github.com/taipei-native/Carto/issues) or [discussions](https://github.com/taipei-native/Carto/discussions) to start a more in-depth discussion or report complicated bugs, as it isn’t easy to track them between threads.

## 參見

* [[Carto/GIS tutorial|Tutorial]]
* [[Changelog|Changelog]]
* [[Attribute value List|Values]]
