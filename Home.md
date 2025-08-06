<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./src/Banner-Dark.png">
        <source media="(prefers-color-scheme: light)" srcset="./src/Banner-Bright.png">
        <img alt="Carto Logo" src="./src/Banner-Bright.png" width=300>
    </picture>
    <br />
    [[中文|Home-zh]] · [[日本語|Home-ja]]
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
> This manual applies to version **1.0**. \
> *Looking for older versions? See: [0.2](https://github.com/taipei-native/Carto/wiki/Home/595dbe898804208c411b969809ad12729d1df5d9) · [0.3](https://github.com/taipei-native/Carto/wiki/Home/3274fae4b2cb3832ada269b2116b2d59fd05cc86)*

## News

### Meet Carto 1.0

*Taipei Native — August 12, 2025*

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
| Vector | GeoJSON,<br/>Shapefile | Areas, buildings, networks, points of interests (POIs), routes, and zoning cells. |
| Raster | GeoTIFF         | Elevation and water depths. |

#### Vector Format Comparison

| Format | Extension | Description | Specification |
| ------ | --------- | ----------- | ------------- |
| GeoJSON | `.geojson` | The format is simple and lightweight and can be edited using a general text editor. It's suitable for storing and exchanging small amounts of data, but lacks indexing on each feature (metadata is hard to work with), resulting in low search and rendering efficiency. | [RFC 7946](https://datatracker.ietf.org/doc/html/rfc7946) (2016) |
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

## Set export features

The second tab is the **Feature** tab, where you can choose which types of in-game data to export.

![The Feature tab.](./src/Tab-Feature-en.png)

All features are enabled by default. You can selectively disable or enable them based on your needs.

| Feature Name | Data Type | Includes | Preview |
| ------------ | --------- | -------- | ------- |
| Area         | Vector    | <ul> <li>Districts</li> <li>Map Tiles</li> </ul> | <img alt="Areas" src="./src/Features-Area.png" width=200 /> |
| Building     | Vector    | <ul> <li>Buildings</li> <li>Landfills</li> <li>Specialized Industry</li> </ul> | <img alt="Buildings" src="./src/Features-Building.png" width=200 /> |
| Network      | Vector    | <ul> <li>Paths</li> <li>Roads</li> <li>Runways and Taxiways</li> <li>Seaways</li> <li>Tracks</li> </ul> | <img alt="Networks" src="./src/Features-Network.png" width=200 /> |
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
> Coming from version 0.x? \
> The terms *spatial field* and *non-spatial field* have been renamed to **geometry** and **attribute** respectively in version 1.0, to improve clarity.

![The comparison of vector and raster properties.](./src/Properties-Info-en.png)

## Set projection options

## Set miscellaneous options

## Export files

## Post-export: Now what?

## Styling examples

## Feedback and contact

## See also
