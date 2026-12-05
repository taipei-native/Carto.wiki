> View this page in other language: \
> [[中文|Changelog-zh]]

## 1.0.19

* Rebuilt the mod for game version 1.7.0f1.
* Added Korean translations. [Credit: [lion mitchell](https://crowdin.com/profile/acelion19), [Pectus Solentis](https://crowdin.com/profile/solentis) & [m](https://crowdin.com/profile/qqqssss)]
* Updated QGIS style presets to version 1.0.19.

## 1.0.18

* Fixed the exported Norm16 GeoTIFF files were corrupted.
* Fixed an issue where the `NativeText` constructor failed when a zoning type had a title containing a long UTF-8 string. [[\#7](https://github.com/taipei-native/Carto/issues/7) · Reported by [ydcn221](https://github.com/ydcn221)]

## 1.0.17

* Rebuilt the mod for game version 1.6.2f1.

## 1.0.16

* Rebuilt the mod for game version 1.6.0f1.

## 1.0.15

* Fixed the version of Road Speed Adjuster was not evaluated in the log file.
* Added an API entry point for external assemblies. [Suggested by [cabbagemw](https://github.com/williamlang) and microscraft] [Credit: cabbagemw]

## 1.0.14

* Fixed cases where unzoned zoning types were tagged with incorrect category and density attributes.
* Fixed the zoning type collection process failing to gracefully handle missing prefabs.  [Reported by [DrMikaT](https://forum.paradoxplaza.com/forum/members/drmikat.1944995/)]

## 1.0.13

* Rebuilt the mod for game version 1.5.7f1.

## 1.0.12

* Fixed the district data of decorative and sub buildings is marked as unincorporated area when they are not placed along a road. [Reported by [GasolinemoonKK](https://forum.paradoxplaza.com/forum/members/gasolinemoonkk.1953696/)]

## 1.0.11

* Added Dutch translations. [Credit: [GeraspteGatenKaas](https://crowdin.com/profile/gerasptegatenkaas)]
* Added an option to select export directory, which is available in the General Tab with the advanced mode on. [Suggested by [jeruziv](https://forum.paradoxplaza.com/forum/members/jeruziv.1948474/)]

## 1.0.10

* Added French translations. [Credit: [Morgan · Toverux](https://mods.paradoxplaza.com/authors/toverux) and [Wateir](https://crowdin.com/profile/wateir)]

## 1.0.9

* Fixed QGIS style presets were not being extracted. Since the game’s built-in unzip utility stopped working after version 1.5.2f1, Carto now handles the extraction process internally. [Reported by [suzur](https://forum.paradoxplaza.com/forum/members/suzur.1933472/) and [FindRainNYs](https://forum.paradoxplaza.com/forum/members/findrainnys.1843117/)]

## 1.0.8

* Rebuilt the mod for game version 1.5.2f1.

## 1.0.7

* Added support for exporting network speed-limit settings from the [Road Speed Adjuster](https://mods.paradoxplaza.com/mods/125866/Windows) mod by DanielVNZ.
* Improved handling of missing asset-pack data in customized zones. [Reported by [Excellent Guy](https://forum.paradoxplaza.com/forum/members/excellent-guy.1563249/) and atlas_north]
* Fixed void geometry appearing at intersections when using bike-only roads created with Road Builder.

### 1.0.7.1

* Fixed the native container not being disposed of correctly.

## 1.0.6

* Fixed several compatibility issues with game version 1.4.2f1.
* Added support for exporting bicycle paths and related facilities.
* Updated QGIS style presets to version 1.0.6.1.

## 1.0.5

* Fixed several compatibility issues with game version 1.3.6f1.
* Added support for exporting ferry routes and stops. \
  *This hotfix primarily addresses settings loading issues; full B&P asset support will be introduced in a future update.*

## 1.0.4

* Fixed the missing elevation values even when the “Output Elevation” option is selected. [Reported by Hamid Jalili]

## 1.0.3

* Fixed the missing localization entry error when exporting integrated transport stops whose main buildings were not connected to any roads. [Reported by [HZSS](https://forum.paradoxplaza.com/forum/members/hzss.1841769/)]

## 1.0.2

* Fixed `ArgumentNullException` when exporting files from saves where the city or map name is null. [[\#3](https://github.com/taipei-native/Carto/issues/3) · Reported by [zkywalker230061](https://github.com/zkywalker230061)]

## 1.0.1

* Re-added the missing screenshots.

## 1.0

### Major Additions

### New Feature Types

* **Transport routes** — Added as a new exportable feature type with the following attributes: \
    Color, Length, Model, Name, Object, Passenger, Route, Stop, Transport, Usage, Vehicle & Weight.
* **Specialized industries** and **landfills** — Now included under the Building feature type.
* **Runways**, **Taxiways**, and **Waterways** — Now included under the Network feature type.

### New Attributes

* Newly added attributes (17 in total): \
  <u>Age</u>, <u>Labor</u>, <u>Lane</u>, <u>Limit</u>, Model, Passenger, <u>Profit</u>, Route, <u>Sex Ratio</u>, Stop, Transport, Usage, Vehicle, <u>Volume</u>, <u>Wage</u>, Weight & <u>Zone</u>. \
  *Underlined attributes are added to the existing features only.*
* New attribute values: \
  Category [building features only] (10 in total):
  * *Abandoned*, *Condemned*, *Destroyed*, *Farmland*, *Fishery*, *Forestry*, *Landfill*, *OilField*, *Quarry* & *Ranch*.

  Category [network features only] (4 in total):
  * *Bus*, *Runway*, *Taxiway* & *Waterway*.

  Category [POI features only]:
  * *IndustrialFish*.

  Object (11 in total):
  * *Extractor*, *Landfill*, *POIPrivate*, *POIPublic*, *POITransport*, *POIUtility*, *RouteCargo*, *RoutePassenger*, *Runway*, *Taxiway* & *Waterway*.

### Performance

Significant optimization has been implemented in file export processes:

* GeoJSON export: \
  Now **saves 95% – 99% of time** compared to v0.3.7. \
  ⏱️ Example: 450,000 zoning cells \
  → Reduced from **13 minutes** → **7 seconds**
* ESRI Shapefile export: \
  Now **saves 80% – 90% of time** compared to v0.3.7. \
  ⏱️ Example: 450,000 zoning cells \
  → Reduced from **2 minutes** → **4 seconds**

See the benchmark comparison below:

<img alt="The version 1.0 benchmark table." src="./src/Benchmark.png" width=600 />

*Time format: `mm:ss.sss`* \
*Test system: i7-13700 / RTX 4070 / 32G* \
*“Unit Time Ratio” shows the average time ratio of v1.0 vs v0.3.7*

| Save   | Population | Milestone | Unlocked Area |
| ------ | ---------: | --------: | ------------: |
| Save A |    628,000 |        20 |    257.55 km² |
| Save B |    157,000 |        18 |    205.52 km² |
| Save C |     52,000 |        12 |     11.02 km² |

### User experience

* Export vector and raster data *simultaneously*.
* Moved field selectors to a new **Properties** tab.
* Individual feature sub-categories can now be toggled.
* Added Japanese translation.

### Projection

* New projection systems supported:
  * **UTM** (Universal Transverse Mercator)
  * Custom **Transverse Mercator** projection

### Miscellaneous

* Option to include elevation (Z-values) in vector exports.
* Option to export minimized GeoJSON.
* Option to treat asset pack as themes.
* Dropdown to control the road classification. [Suggested by PanzerKommando]
* Options to toggle completion sound and completion dialog.
* Three new dropdowns to control display mode for Category and Zoning attributes.

### Breaking Changes

### Renamed Terms

* *Edge* (a spatial field) → **Boundary**
* *Height* (a non-spatial field) → **Elevation**
* *Map Tile* (an Object value) → **MapTile**
* *Non-spatial field* → **Attribute**
* *Spatial field* → **Geometry**

### Removed

* *Center* (a non-spatial field) — Centroid position in in-game coordinates is no longer needed.
* *POI (an Object value)* — Replaced by four sub-categories, namely *POIPrivate*, *POIPublic*, *POITransport* & *POIUtility*.

## 0.3.7

* Fixed vertex ordering for area, building, and network features to ensure all exterior rings follow specific orientation. This change aligns with the GeoJSON standard (RFC 7946, 2016) and the ESRI Shapefile specification (1998), which require opposite winding orders. [Reported by [Baka-gourd](https://mods.paradoxplaza.com/authors/Baka-gourd)]

## 0.3.6

* Fixed invalid transition geometries between roundabouts and parking roads [Reported by [mikeymike316](https://forum.paradoxplaza.com/forum/members/mikeymike316.1333599/)]
* Rewrote the algorithm for generating roundabout boundaries.

## 0.3.5

* Fixed negative water depth values in exported GeoTIFF after 1.3.3f1 patch. [Reported by [Excellent Guy](https://forum.paradoxplaza.com/forum/members/excellent-guy.1563249/)]

## 0.3.4

* Recompiled the mod to ensure compatibility with game version 1.3.
* Upgraded target .NET Framework from 4.7.2 to 4.8.
* Cleaned up the project file for improved consistency with the mod template.

## 0.3.3

* Ensured graceful handling of missing zoning prefabs when exporting buildings.
* Fixed an issue where the polygons of several parking lot roads and the covered pedestrian bridge were missing two vertices. [Reported by jefferyharrell]
* Fixed an issue where the category field of several networks were not tagged correctly due to the tab rearrangement of UI menu. [Reported by [Excellent Guy](https://forum.paradoxplaza.com/forum/members/excellent-guy.1563249/)]

## 0.3.2

* Fixed an issue where the mod didn’t properly handle missing prefabs. [Reported by [kang93jun](https://forum.paradoxplaza.com/forum/members/kang93jun.1790931/)]
* Added a completion sound effect that plays when the export finishes. [Suggested by kiyokawa1900]

## 0.3.1

* Fixed the issue that the mod couldn’t function properly with the game version 1.2. [Reported by [Ardarin_yt](https://forum.paradoxplaza.com/forum/members/ardarin_yt.1824088/)]
* The incorrect behavior of SettingsUIHideByCondition attribute, which was one of the known issues of the mod, [was fixed by the game developers in the patch 1.2.0f1](https://forum.paradoxplaza.com/forum/threads/detailers-patch-2-1-2-0f1-patch-notes.1720277/).

## 0.3

* Now Carto can export points of interest (POIs).
  * The POI feature has the following spatial field: <u>Location</u>.
  * The POI feature has the following non-spatial fields: Address and Category.
* Added POI Category Format option (Miscellaneous Tab > POI Category Format). Users can select from two options: All and Single. The former exports all applicable categories of the POI, and the latter only exports the most applicable one; default to be All.
* Added Export Sub-Building Upgrades’ POIs option (Miscellaneous Tab > Export Sub-Building Upgrades’ POIs). Users can decide whether to export sub-building upgrades as individual POIs or not; default to be false.
* Added three ready-to-use QGIS style presets (Plan, Street & Topo); they can be accessed in the directory `ModsData\Carto\Styles`.

Note: <u>Underlined</u> fields are newly added.

## 0.2.5

* Fixed the issue where ArcGIS Pro could not read files containing periods (.) in the field titles. The separators for these fields are now replaced with underscores (_). [Reported by [load-ing](https://forum.paradoxplaza.com/forum/members/load-ing.1818892/)]
* Added two new tokens to use in the Custom Name field: {Date} & {Time}. The former represents the in-game date, and the latter represents the in-game time.

## 0.2.4

* Fixed the issue where the Edge field of the Network feature could not be read by software such as ArcGIS. [Reported by [Cities: Skylines LightLight](https://www.youtube.com/@CS_LightLight)]
* Fixed the jagged edges of some pathways connecting to the normal roads.
* Tried to fix the problem of the exported Edge field of the Network feature containing invalid polygons. Some micro (< 1m) self-intersections may still appear when the roads are connected at a very sharp angle.

## 0.2.3

* Fixed the bug where the export process stopped when at least one chosen feature doesn’t have matching entities. These features are now ignored and the user will be notified at the end of the export. [Reported by [@Allegretic](https://mods.paradoxplaza.com/authors/Allegretic)]

## 0.2.2

* Added four nonspatial fields to the Area features, including <u>Company</u>, Employee, Household, and Resident.
* Added one nonspatial field to Building features: Theme.
* Added User Manual button (General Tab > User Manual), which allows users to access the manual directly.
* Added Count Homeless Residents option (Miscellaneous Tab > Count Homeless Residents). Users can decide to neglect the homeless when calculating the number of households and residents; default to be true.
* Fix the bug that the mod can not export Shapefiles when the directory `ModsData\Carto\Shapefile` doesn’t exist.
* Remove UTF-8 BOM at the beginning of `.prj` files, so ArcGIS Pro can correctly identify the CRS of the Shapefiles.
* Added the export success dialog.
* Added support for the networks made by Road Builder mod.

Note: <u>Underlined</u> fields are newly added.

## 0.2.1

* Now Carto can export the world heightmap, which covers the area beyond the playable ones.
  * Added a new spatial field for Terrain: World Elevation.
  * Added a new spatial field for Water Bodies: World Depth.
* Added GeoTIFF Format option (Miscellaneous Tab > GeoTIFF Format). Users can choose from three options, they are Int16 (16-bit Integer), Norm16 (16-bit Normalized Number), and Float32 (32-bit Float Number); default to be Int16.
* Rewrite the method to export Shapefiles. Now the string field in the dBASE file is not fixed to 254 bytes but dynamically calculated, which can reduce the file size by 80% on average.
* Reorganize the options. Version is now added to the General Tab, and the Enable All Fields button is migrated to the Miscellaneous Tab.
* Added the export warning dialog, which is aimed at helping users avoid predictable errors.
* Added Simplified Chinese (zh-HANS) and Traditional Chinese (zh-HANT) translations.

## 0.2

* Now Carto can export buildings, users can configure them in the Custom Export Tab.
  * The Building feature has the following spatial field: Edge.
  * The Building feature has the following nonspatial fields: <u>Address</u>, Assets, <u>Brand</u>, <u>Employee</u>, <u>Household</u>, <u>Level</u>, Object, <u>Product</u>, <u>Resident</u>, and <u>Zoning</u>.
* The Category field of the zoning is now renamed as the Zoning field.
* Several generic classes migrated to Carto.Domain and Carto.Utils.ExportUtils namespaces.

Note: <u>Underlined</u> fields are newly added.

## 0.1.2

* Now Carto can export the spatial field of zonings (Edge).
  * Carto.Systems.ZoningSystem.GetZoningProperties() is now integrated into Carto.Utils.ExportUtils.
  * Remove the behavior of calling the method mentioned on the game loaded.
* Fix the bug that vanilla zone colors can not be exported once the Zone Color Changer is enabled.
* Added Miscellaneous Tab and two options：
  * Added Export Unzoned Zoning Cells option. Users can decide not to export empty cells to reduce the file size; default to be false.
  * Added Use Zone Color Changer’s Color option. Users can decide to export Zone Color Changer’s colors instead of vanilla’s; default to be true.

## 0.1.1

* Now Carto can export the nonspatial fields of zonings, including Category, <u>Color</u>, <u>Density</u>, Object, and <u>Theme</u>.
  * Carto.Systems.ZoningSystem.GetZoningProperties() method will be called once the game is loaded, which leaves the information of each zoning type.
  * Carto can not export zoning’s spatial field at the moment.
* By using System.Reflection, Carto can integrate the zoning color information set in the Zone Color Changer mod.

Note: <u>Underlined</u> fields are newly added.

## 0.1

* Carto’s first public repository version.
