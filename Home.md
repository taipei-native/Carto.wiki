<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github.com/taipei-native/Carto/wiki/src/Banner-Dark.png">
        <source media="(prefers-color-scheme: light)" srcset="https://github.com/taipei-native/Carto/wiki/src/Banner-Bright.png">
        <img alt="Carto Logo" src="https://github.com/taipei-native/Carto/wiki/src/Banner-Bright.png" width=300>
    </picture>
    <br />
    [[中文|Home-zh]]
</p>

**Carto** is a mod for *Cities: Skylines II* that extracts spatial data from your city and converts it into standard geospatial file formats. These files can be used in Geographic Information Systems (GIS) like QGIS or viewed online, allowing you to visualize and analyze your city like a real-world urban dataset.

This manual is organized into chapters covering each part of Carto’s workflow. If you’re looking for a step-by-step guide to create maps using Carto and QGIS, head over to the [[Tutorial]] page.

---

**Contents**

* [News](#news)
* [Install Carto](#install-carto)
* [Choose file format options](#choose-file-format-options)
* [Set export features](#set-export-features)
* [Customize geometries and attributes](#customize-geometries-and-attributes)
* [Set projection options](#set-projection-options)
* [Set miscellaneous options](#set-miscellaneous-options)
* [Export files](#export-files)
* [Post-export: Now what?](#post-export-now-what)
* [Styling examples](#styling-examples)
* [Feedback and contact](#feedback-and-contact)
* [See also](#see-also)

---

> [!TIP]
> This manual applies to version **1.0.19**. \
> *Looking for older versions? See: [0.2](https://github.com/taipei-native/Carto/wiki/Home/595dbe898804208c411b969809ad12729d1df5d9) · [0.3](https://github.com/taipei-native/Carto/wiki/Home/3274fae4b2cb3832ada269b2116b2d59fd05cc86)*

## News

### Meet Carto 1.0

*Taipei Native — August 15, 2025*

After a long wait, Carto’s biggest update yet is here! Version 1.0 is a complete rewrite focused on performance improvements and new features. For full details, check out the [[Changelog]].

## Install Carto

You can install Carto via [Paradox Mods](https://mods.paradoxplaza.com/mods/87428/Windows), the official distribution platform. The mod can be added either through the in-game panel or directly from their website. For enhanced convenience, you may also use [Skyve](https://mods.paradoxplaza.com/mods/75804/Windows), which allows you to download mods without launching the game and provides compatibility information.

Once installed, the mod loads automatically when you launch the game. To open Carto, select **Options** (⚙️) → **Carto** in-game. You can also search for Carto in the navigation bar on the left, then click the text to access settings.

## Choose file format options

In the **General** tab, you can configure export file formats, naming conventions, and export the files.

![The General tab.](./src/Tab-General-en.png)

### File formats

There are two main types of spatial data: **vector** and **raster**.

* Vector data represents geometries using points, lines, and polygons.
* Raster data stores pixel values in a grid, commonly used for terrain and other continuous surfaces.

Depending on the selected feature type, Carto supports the following file formats:

| Type | Supported Formats | Applicable Feature Types |
| ---- | ----------------- | ------------------------ |
| Vector | GeoJSON,<br/>Shapefile | Areas, buildings, networks, points of interests (POIs), transport routes, and zoning cells. |
| Raster | GeoTIFF         | Elevation and water depths. |

#### Vector Format Comparison

| Format | Extension | Description | Specification |
| ------ | --------- | ----------- | ------------- |
| GeoJSON | `.geojson` | The format is simple and lightweight and can be edited using a general text editor. It’s suitable for storing and exchanging small amounts of data, but lacks indexing on each feature (metadata is hard to work with), resulting in low search and rendering efficiency. | [RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946) (2016) |
| Shapefile | `.shp`, `.shx`,<br/>`.dbf`, etc. | The format is not easy to edit as it’s in binary format, and also requires multiple [sidecar files](https://en.wikipedia.org/wiki/Sidecar_file). However, the efficiency of reading and rendering is higher since the features are pre-indexed (more metadata fields used). | [ESRI](https://www.esri.com/content/dam/esrisites/sitecore-archive/Files/Pdfs/library/whitepapers/pdfs/shapefile.pdf) (1998) |

#### GeoTIFF Encoding Options

In the **GeoTIFF File Format** dropdown, choose how raster data is encoded:

| Abbreviation | Full Name | Description |
| ------------ | --------- | ----------- |
| Int16        | 16-bit Integer | The default option that provides a reasonable ratio between the details and the file size. |
| Norm16       | 16-bit Normalized Number | The option that normalizes Int16’s data. *This can be used as the heightmap in the map editor.* |
| Float32      | 32-bit Float Number | The option includes extra information in decimals, *but the file size is twice as big.* |

### Naming convensions

By default, file names follow the **Feature Type format**. You can change this to:

* **City Name + Feature Type** (e.g., `My City_Area_Boundary.shp`)
* **Map Name + Feature Type** (e.g., `Magnolia County_Building_Boundary.geojson`)
* **Custom**, if you want to customize the file names.

![The Custom Name field.](./src/Option-Custom-Name-en.png)

You can use *tokens* in the **Custom Name** field to include specific information in your file names:

| Token | Description | Example |
| ----- | ----------- | ------- |
| `{Feature}` | The feature type with its geometry type. | `Area_Boundary` |
| `{City}` | The city name. | `My city` |
| `{Map}` | The map name. | `Magnolia County` |
| `{Date}` | The in-game date that follows [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard. | `2027-04` |
| `{Time}` | The in-game time using `HHmm` format. | `1505` |
| `{Now}` | The system timestamp using `yyyy-MM-dd-HH-mm` format. | `2025-08-12-17-22` |
| `{UTCNow}` | Same as `{Now}`, but in UTC time. | `2025-08-12-09-22` |

> [!IMPORTANT]
>
> * Tokens are case-sensitive.
> * If multiple files are exported using the same custom name, only the last one will be saved — earlier files will be **overwritten**.

### Export directory

Click the **Show Advanced** button in the top-right corner to show the **Export Directory** settings.

## Set export features

The second tab is the **Feature** tab, where you can choose which types of in-game data to export.

![The Feature tab.](./src/Tab-Feature-en.png)

All features are enabled by default. You can selectively disable or enable them based on your needs.

| Feature Name | Data Type | Includes | Preview |
| ------------ | --------- | -------- | ------- |
| Area         | Vector    | <ul> <li>Districts</li> <li>Map Tiles</li> <li>Park Districts</li> </ul> | <img alt="Areas" src="./src/Features-Area.png" width=200 /> |
| Building     | Vector    | <ul> <li>Buildings</li> <li>Landfills</li> <li>Specialized Industry</li> </ul> | <img alt="Buildings" src="./src/Features-Building.png" width=200 /> |
| Network      | Vector    | <ul> <li>Paths and Bike Paths</li> <li>Roads</li> <li>Runways and Taxiways</li> <li>Seaways</li> <li>Tracks</li> </ul> | <img alt="Networks" src="./src/Features-Network.png" width=200 /> |
| POI (Points of Interest) | Vector | <ul> <li>Private Facility POI</li> <li>Public Facility POI</li> <li>Transportation POI</li> <li>Utility Facility POI</li> </ul> | <img alt="POIs" src="./src/Features-POI.png" width=200 /> |
| Transport Route | Vector | <ul> <li>Cargo Route</li> <li>Passenger Route</li> </ul> | <img alt="Routes" src="./src/Features-Route.png" width=200 /> |
| Zoning       | Vector    | <ul> <li>Zoning Cells</li> </ul> | <img alt="Zonings" src="./src/Features-Zoning.png" width=200 /> |
| Terrain      | Raster    | <ul> <li>Terrain</li> </ul> | <img alt="Terrain" src="./src/Features-Terrain.png" width=200 /> |
| Water Bodies | Raster    | <ul> <li>Water Bodies</li> </ul> | <img alt="Water bodies" src="./src/Features-Water.png" width=200 /> |

> [!TIP]
>
> POI Types Explained:
>
> * **Private Facilities**: Shops, factories, etc.
> * **Public Facilities**: Police stations, fire stations, schools, etc.
> * **Transport Facilities**: Bus stops, train stations, and related infrastructure.
> * **Utility Facilities**: Infrastructure, such as power plants, water pumping stations, etc.

### Advanced mode

Click the **Show Advanced** button in the top-right corner to further refine what to export. This allows you to select or deselect individual subtypes within each feature category.

![The advanced mode.](./src/Tab-Feature-Advanced-en.png)

## Customize geometries and attributes

The third tab is the **Properties** tab. Here, you can configure the geometry type and select specific attribute fields for each feature type.

![The Properties tab.](./src/Tab-Properties-en.png)

Each exportable feature may contain up to two types of properties:

* **Geometry** — Defines the shape of the feature:
  * Vector data: Can be exported as points, lines, or polygons.
  * Raster data: Refers to the measured instance (e.g., elevation or water depth).
* **Attribute** — Additional data associated with the feature, such as name, population, income, traffic stats, etc.
  * Only available to vector data.

> [!IMPORTANT]
> **Coming from version 0.x?** \
> The terms *spatial field* and *non-spatial field* have been renamed to **geometry** and **attribute** respectively in version 1.0, to improve clarity.

![The comparison of vector and raster properties.](./src/Properties-Info-en.png)

### List of geometries

Carto supports three vector geometries and four raster geometries:

#### Vector data

| Name | Version | Feature | Type | Description |
| ---- | ------- | ------- | ---- | ----------- |
| Boundary | 0.1+ | `Area`, `Building`, <br/>`Network`, `Zoning` | Polygon | The outer edge of a feature. <ul> <li>For `Building` features, this represents *the collision area of the building.*</li> <li>For `Network` features, this represents *the surface area of the networks.*</li> </ul> |
| Centerline | 0.1+ | `Network`, <br/>`Transport Route` | Line | The centerline of the network, commonly used in network analysis. |
| Location | 0.3+ | `POI` | Point | The geographic position of a feature. |

> [!IMPORTANT]
> **Coming from version 0.x?** \
> The term *edge* has been renamed to **boundary** to avoid confusion with the graph theory concept (edges between nodes). \
> The new name better differentiates it from the *centerline*.

#### Raster data

| Name | Version | Feature | Resolution | Description |
| ---- | ------- | ------- | ---------- | ----------- |
| Depth | 0.1+   | `Water Bodies` | 7m × 7m | The depth of the water bodies in meters. |
| Elevation | 0.1+ | `Terrain` | 3.5m × 3.5m | The elevation of the terrain. *Note: this is relative to the in-game origin, not sea level.* |
| World Depth | 0.1+ | `Water Bodies` | 14m × 14m | The depth of the water bodies with the region outside of the playable area (world) included. <br/>Since the depth of the dummy water bodies outside of the playable area is obtained by the difference between the sea level and the terrain, you should only use the value outside of the playable area, in case you want to merge it with regular depth data. |
| World Elevation | 0.1+ | `Terrain` | 14m × 14m | The elevation of the terrain with the region outside of the playable area (world) included. <br/>Since the terrain data from the world heightmap isn’t updated by the game, you should only use the value outside of the playable area, in case you want to merge it with regular elevation data. |

> [!TIP]
> For **Depth** and **World Depth**, land areas (depth ≤ 0m) are replaced with nodata values, depending on the [GeoTIFF Format](#geotiff-encoding-options) you choose.

### List of attributes

Carto supports 40 attributes. *Raster features don’t have attributes*.

| Name | Version | Feature | Data Type | Description |
| ---- | ------- | ------- | --------- | ----------- |
| Address | 0.2+ | `Building`, `POI` | Composite (String, Integer) | The in-game address of the structure. This attribute is a **composite attribute**. Three fields will be exported: <ul> <li>GeoJSON: `Address_District`, `Address_Street`, `Address_Number`.</li> <li>Shapefile: `Addr_dist`, `Addr_strt`, `Addr_nmbr`.</li> </ul> The objects doesn’t belong any districts will be classified as **(Unincorporated Area)**, and the ones without a house number are assigned the default of 0. |
| Age | 1.0+     | `Area`, `Building` | Float | The average resident age in **years**. |
| Area | 0.1+    | `Area`  | Float | The total area in **square meters** (m²). |
| Asset | 0.1+   | `Building`, `Network` | String | The title of the asset. |
| Brand | 0.2+   | `Building` | String | The name of the enterprise renting the property. |
| Category | 0.1+ | `Building`, `Network`, <br/>`POI` | String | The sub-type of the in-game objects. <ul> <li>See the [Category List](Values#category) for all possible values.</li> <li>A feature can have multiple categories when the [Category Display Mode](#display-modes) dropdown is set to *All*. These values are separated by commas.</li> </ul> |
| Color | 0.1.1+  | `Transport Route`, `Zoning` | String | The route or zoning color. <br/>When the [Use Zone Color Changer’s Colors](#use-zone-color-changers-colors) option is enabled, the value will be replaced by the mod’s current settings.  |
| Company | 0.2.2+ | `Area` | Integer | Number of companies in the area. <br/>Carto regards a factory or a store as one company, even under the same brand. |
| Density | 0.1.1+ | `Zoning` | String | The development intensity of the zoning type. <br/>Values: <ul> <li>`Generic` — *Unspecified*</li> <li>`Low`</li> <li>`Medium`</li> <li>`High`</li> </ul> |
| Direction | 0.1+ | `Network` | String | The direction in which vehicles move. <br/>Values: <ul> <li>`Both`</li> <li>`Backward`</li> <li>`Forward`</li> </ul> |
| Elevation | 0.1+ | `Building`, `Network` | Float | The average elevation in **meters** (m). |
| Employee | 0.2+ | `Area`, `Building` | Integer | The number of workers *employed* in the area. <br/>[See Labor vs. Employee.](#employee-labor-disambiguation) |
| Form | 0.1+    | `Network` | String | The form of the network. <br/>Values: <ul> <li>`Normal` — *Ground level*</li> <li>`Elevated`</li> <li>`Tunnel`</li> </ul> |
| Household | 0.2+ | `Area`, `Building` | Integer | The number of households. <br/>When the [Count Homeless Residents](#count-homeless-residents) option is enabled, the homeless living in the parks are included. |
| Labor | 1.0+   | `Area`, `Building` | Integer | The number of employed residents. <br/>[See Labor vs. Employee.](#employee-labor-disambiguation) |
| Lane | 1.0+    | `Network` | Integer | The number of motorized vehicle lanes. |
| Length | 0.1+  | `Network`, `Transport Route` | Float | The length in **meters** (m). |
| Level | 0.2+   | `Building` | Integer | The building upgrade level. |
| Limit | 1.0+   | `Network` | Float | The speed limit in **kilometers per hour** (km/h). |
| Model | 1.0+   | `Transport Route` | String | The asset title of the vehicles on the route. |
| Name | 0.1+    | `Area`, `Building`, <br/>`Network`, `POI`, <br/>`Transport Route`, `Zoning` | String | The name of the feature. |
| Object | 0.1+  | `Area`, `Building`, <br/>`Network`, `POI`, <br/>`Transport Route`, `Zoning` | String | The general classification of in-game objects. <br/>See the [Object List](Values#object) for all possible values. |
| Passenger | 1.0+ | `Transport Route` | Integer | The number of the passengers. |
| Product | 0.2+ | `Building` | String | The merchandise sold by stores or factories. |
| Profit | 1.0+  | `Area`, `Building` | Float | The average profit of companies in **¢ per month** (¢/month). |
| Resident | 0.2+ | `Area`, `Building` | Integer / Composite (Integer) | The number of residents. <ul> <li>When the [Count Homeless Residents](#count-homeless-residents) option is enabled, the homeless living in the parks are included.</li> <li>Split by gender if [Separate by Gender](#separate-by-gender) is enabled:</li> <ul> <li>GeoJSON: `Resident_Female`, `Resident_Male`</li> <li>Shapefile: `Rsdt_fmle`, `Rsdt_male`</li> </ul> </ul> |
| Route | 1.0+   | `Transport Route` | String | The route number or acronym. <br/>When the [Use Extended Transport Manager Acronyms](#use-extended-transport-manager-acronyms) option is enabled, the values are replaced by those defined in Extended Transport Manager. |
| Sex Ratio | 1.0+ | `Area`, `Building` | Float | The male-to-female ratio in **percentage** (%). |
| Stop | 1.0+    | `Transport Route` | Integer | The number of stops on the route. |
| Theme | 0.1.1+  | `Building`, `Zoning` | String | The style of the assets. <br/>When [Treat Asset Packs as Themes](#treat-asset-packs-as-themes) option is enabled, the asset pack names are included. |
| Transport | 1.0+ | `Transport Route` | String | The transport mode of the route. <br/>See the [Transport List](Values#transport) for all possible values. |
| Unlocked | 0.1+ | `Area` | Boolean / Integer | The purchase status of the map tiles. <ul> <li>When exported to GeoJSON: boolean (`true`, `false`)</li> <li>When exported to Shapefile: integer (`1`, `0`)</li> </ul> |
| Usage | 1.0+   | `Transport Route` | Float | The usage rate of the route in **percentage** (%). |
| Vehicle | 1.0+ | `Transport Route` | Integer | The number of the vehicles on the route. |
| Volume | 1.0+  | `Network` | Float | The traffic volume in **cars per hour** (cars/h) at **12PM**. |
| Wage | 1.0+    | `Area`, `Building` | Float | The average wage of labors in **¢ per month** (¢/month). <br/>When [Include Only Taxable Income](#include-only-taxable-income) option is enabled, shows taxable income instead of gross. |
| Weight | 1.0+  | `Transport Route` | Integer | The total cargo weight in **grams** (g). |
| Width | 0.1+   | `Network` | Float | The width in **meters** (m). |
| Zone | 1.0+    | `Building` | String | The name of the zoning type. |
| Zoning | 0.2+  | `Building`, `Zoning` | String | The classification of designated development purposes. <br/>Values: <ul> <li>`None`</li> <li>`Commercial`</li> <li>`Industrial`</li> <li>`Office`</li> <li>`Residential`</li> </ul> A feature can have multiple categories when the [Zoning Display Mode](#display-modes) dropdown is set to *All*. These values are separated by commas. |

> [!IMPORTANT]
> **Coming from version 0.x?** \
> The *Height* attribute has been renamed to **Elevation** to better reflect its meaning and to align with the raster geometry term.

<a id="employee-labor-disambiguation"></a>

> [!TIP]
> Difference between Employee and Labor:
>
> * **Employee** — Number of people *working in* the area or building.
> * **Labor** — Number of employed people *living in* the area or building.

## Set projection options

The fourth tab is the **Projection** tab, where you can configure how your map data is projected onto real-world coordinates. To achieve accurate geospatial alignment, two key pieces of information are required: the coordinates of the map center and the **coordinate reference system** (CRS).

By default, Carto uses **WGS84**, but you can also select **UTM** (Universal Transverse Mercator) or define a custom **Transverse Mercator** projection.

### WGS84

![The Projection tab in WGS84 mode.](./src/Tab-Projection-en.png)

In WGS84 mode, you must enter the *longitude* (X coordinate) and *latitude* (Y coordinate) of your map center. You can use online tools like Google Maps to determine these coordinates. Leaving both values at `0` disables projection.

To find coordinates, right-click any location on Google Maps, then copy the coordinates that display.

![Copying the coordinate on Google Maps.](./src/Projection-Google-Maps-en.png)

> [!NOTE]
> While listed under the *Projection* dropdown, WGS84 is **not technically a projection**. \
> It refers to a *Geographic Coordinate System* (GCS) based on the WGS84 datum.

### UTM

![The Projection tab in UTM mode.](./src/Tab-Projection-UTM-en.png)

This mode uses the WGS84 / UTM projection system (EPSG codes: `32601–32660` for the northern hemisphere and `32701–32760` for the southern hemisphere). In addition to map center coordinates, you need to specify:

* Hemisphere (northern or southern)
* UTM zone number

Learn more: [Wikipedia – UTM](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system)

### Transverse Mercator

![The Projection tab in Transverse Mercator mode.](./src/Tab-Projection-TM-en.png)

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

## Set miscellaneous options

The final tab is the **Miscellaneous** tab, which includes additional configuration options grouped into three sections: *File*, *Geometry*, and *Attribute*.

![The Miscellaneous tab](./src/Tab-Misc-en.png)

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
  *The table of each education level’s exemption, as of game version 1.6.2f1:*

  | Education Level | Exemption (¢/month) |
  | --------------- | ------------------: |
  | Uneducated      |              ¢ 1200 |
  | Poorly educated |              ¢ 1500 |
  | Educated        |              ¢ 2000 |
  | Well educated   |              ¢ 2500 |
  | Highly educated |              ¢ 3000 |

#### Mod Integration

These options only appear when the respective mods are detected.

<a id="use-zone-color-changers-colors"></a>

* **Color: Use Zone Color Changer Colors** – Appears when [Zone Color Changer](https://mods.paradoxplaza.com/mods/81568/Windows) ([GitHub](https://github.com/JadHajjar/ZoneColorChanger-CSII)) is loaded. \
  *Overrides zoning colors with those defined by the mod.*

<a id="use-extended-transport-manager-acronyms"></a>

* **Route: Use Extended Transport Manager Acronyms** – Appears when [Extended Transport Manager](https://mods.paradoxplaza.com/mods/74238/Windows) ([GitHub](https://github.com/klyte45/CS2-ExtendedTransportManager)) is loaded. \
  *Replaces route numbers with the acronyms defined by the mod.*

## Export files

Click **Export Files** on the General tab to export in-game objects and data. Once the export finishes, click **Open Export Directory** to access the output folder (default to `C:\Users\<UserName>\AppData\LocalLow\Colossal Order\Cities Skylines II\ModsData\Carto`, or [define your own](#export-directory)). Since Carto can only collect the relevant data after a save is loaded or an editor is launched, *Export Files remains disabled until the condition is met.*

You can reset all settings by clicking **Reset Settings**. To prevent accidental clicks, a confirmation dialog displays.

## Post-export: Now what?

After you export the files, how do you view and use the data?

### Use Carto data with GIS software

We recommend GIS software because it provides not only a powerful platform to view and edit the data, but also a set of tools to perform in-depth geographical analysis:

* [QGIS](https://www.qgis.org/) is free, open-source software with numerous plug-ins developed and maintained by volunteers, which is why it’s recommended. Here’s a [[step-by-step tutorial|Tutorial]] to export maps with Carto and QGIS.
* [ArcGIS Pro](https://pro.arcgis.com/en/pro-app/latest/get-started/get-started.htm) is paid software developed by Esri. Compared to its online version (ArcGIS Online), the desktop version has many more analysis tools you can choose from (recommended if you have a license).

### Use Carto data with online viewers

If you want to visualize the exported files but don’t have access to GIS software, you can use these sites to upload and view your geospatial data:

* [mapshaper](https://mapshaper.org/) supports GeoJSON and Shapefile. You can import multiple layers and the file-loading process is efficient. (Recommended)
* [geojson.io](https://geojson.io/) supports GeoJSON. You can edit the shape and change the color at the same time. (Recommended)
* [ArcGIS Online](https://maps.arcgis.com/apps/mapviewer/index.html) supports GeoJSON, Shapefile, and GeoTIFF. However, you have to purchase the license to access the features. (Not recommended if you don’t have a license.)
* [Survey Transfer](https://app.surveytransfer.net/) supports GeoJSON, Shapefile, and GeoTIFF. The website requires you to register your account only with a 14-day free trial. (Not recommended)

### Use Carto data with geospatial libraries

If you want to develop an application that works with the data, consider these libraries:

* [GDAL](https://github.com/OSGeo/gdal) is a library that serves as a convertor between multiple geospatial data formats.
* [GeoPandas](https://github.com/geopandas/geopandas) is a Python library where you can access data by the class `GeoDataFrame`.
* [sf](https://github.com/r-spatial/sf) is an R library where you can access data by the class `sf` (simple feature).

You can find more information on this topic at [Awesome GIS](https://github.com/sshuair/awesome-gis).

## Styling examples

You can change the display of data like points of interest using Carto styles in tools like QGIS.

* A classic street map using Area, Building, Network (Boundary), POI, Terrain, and Water Bodies features:

  <img alt="Classic street map." src="./src/Example-1.png" width=600 />

* A map showing the output value of each district in the city, using Area features only: \
  *The ouput value is defined as Company attribute × Profit attribute.*

  <img alt="Economy report map." src="./src/Example-2.png" width=600 />

* A map showing the fierce competition of the beverage industry in the city, using Area, Building, and Water Bodies features:

  <img alt="Beverage industry map." src="./src/Example-3.png" width=600 />

* This is an example showing that you can use Building, Network, and Zoning features to assist your georeferencing process:

  <img alt="Application in georeferencing." src="./src/Example-4.png" width=600 />

## Feedback and contact

You can reach me at:

* 🌐 [Paradox Forum](https://forum.paradoxplaza.com/forum/threads/carto.1699089/)
* 🛜 [Cities: Skylines Modding](https://discord.gg/HTav7ARPs2) - *English ONLY*
* 🛜 [Cities: Skylines Taiwan Assets](https://discord.gg/Gz4K66jT64) - *Chinese preferred*
* 📧 [4alpelna4lve@gmail.com](mailto:4alpelna4lve@gmail.com)

 Use GitHub’s [issues](https://github.com/taipei-native/Carto/issues) or [discussions](https://github.com/taipei-native/Carto/discussions) to start a more in-depth discussion or report complicated bugs, as it isn’t easy to track them between threads.

## See also

* [[Carto/GIS tutorial|Tutorial]]
* [[Changelog|Changelog]]
* [[Attribute value List|Values]]
