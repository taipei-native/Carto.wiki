> View this page in other language: \
> [[中文|Values-zh]]

This appendix lists all possible values for certain attributes whose value sets are too large to include in the [[Attribute List|Home#list-of-attributes]].

## Category

The possible values of the Category attribute vary depending on the feature type. /
See the sections below for feature-specific lists.

### Building Features

| Value | Version | Type | Note |
| ----- | ------- | ---- | ---- |
| Abandoned | 1.0+ | Status |   |
| Condemned | 1.0+ | Status | The buildings in the wrong zoning type and will be demolished soon. |
| Construction | 0.2+ | Status | The under construction buildings. |
| Destroyed | 1.0+ | Status |   |
| Extension | 0.2+ | Properties | The building upgrades that require main buildings. |
| Extractor | 0.2+ | Properties | The buildings that appear in the specialized industry area. |
| Property | 0.2+ | Properties | The spawnable, mostly private buildings. |
| Public | 0.2+   | Properties | |
| Admin | 0.2+    | Tags | The administrative facilities. |
| Communication | 0.2+ | Tags | |
| Decoration | 0.2+ | Tags |    |
| Disaster | 0.2+ | Tags |      |
| Education | 0.2+ | Tags |     |
| Farmland | 1.0+ | Tags | The specialized industry area that produces *Grain*, *Textile Fiber* (a.k.a. Cotton), or *Vegetables*. |
| Fire  |    0.2+ | Tags |      |
| Fishery |  1.0+ | Tags | The specialized industry area that produces *Fish*. |
| Forestry | 1.0+ | Tags | The specialized industry area that produces *Woods*. |
| Health |   0.2+ | Tags |      |
| Landfill | 1.0+ | Tags | The landfill storage area. |
| Maintenance | 0.2+ | Tags |   |
| Mortuary | 0.2+ | Tags | The deathcare facilities. |
| OilField | 1.0+ | Tags | The specialized industry area that produces *Oil*. |
| Park  |    0.2+ | Tags |      |
| Parking |  0.2+ | Tags |      |
| Police |   0.2+ | Tags |      |
| Post  |    0.2+ | Tags |      |
| Power |    0.2+ | Tags |      |
| Quarry |   1.0+ | Tags | The specialized industry area that produces *Coal*, *Stones*, or *Ore*. |
| Ranch |    1.0+ | Tags | The specialized industry area that produces *Livestocks*. |
| Research | 0.2+ | Tags |      |
| Sewage |   0.2+ | Tags |      |
| Transportation | 0.2+ | Tags | |
| Waste |    0.2+ | Tags |      |
| Water |    0.2+ | Tags |      |
| *None* |   0.2+ |      | The fallback value. |

### Network Features

| Value | Version | Note |
| ----- | ------- | ---- |
| Bicycle | 1.0.6+ | The roads with bicycle lanes. |
| Bus   | 1.0+    | The roads with bus lanes. |
| Highway | 0.1+  |      |
| Large | 0.1+    | Large roads. *Defined by the [Road Classification](https://github.com/taipei-native/Carto/wiki/Home#road-classification) option.* |
| Medium | 0.1+   | Medium roads. *Defined by the Road Classification option.* |
| Pathway | 0.1+  |      |
| Runway | 1.0+   |      |
| Small | 0.1+    | Small roads. *Defined by the Road Classification option.* |
| Subway | 0.1+   |      |
| Taxiway | 1.0+  |      |
| Train | 0.1+    |      |
| Tram  | 0.1+    |      |
| Waterway | 1.0+ |      |
| *None* |   0.1+ | The fallback value. |

### POI Features

| Value | Version | Type | Note |
| ----- | ------- | ---- | ---- |
| IndustrialCoal | 0.3+ | Private | The specialized coal mining industries. |
| IndustrialCotton | 0.3+ | Private | The specialized textile fiber (*Cotton*) farming industries. |
| IndustrialFactory | 0.3+ | Private | The non-specialized industrial factories. |
| IndustrialFish | 1.0+ | Private | The specialized fishery industries. |
| IndustrialGeneric | 0.3+ | Private | The non-specific industrial facilities. |
| IndustrialGrain | 0.3+ | Private | The specialized grain farming industries. |
| IndustrialLivestock | 0.3+ | Private | The specialized livestock farming industries. |
| IndustrialOil | 0.3+ | Private | The specialized oil drilling industries. |
| IndustrialOre | 0.3+ | Private | The specialized ore mining industries. |
| IndustrialStone | 0.3+ | Private | The specialized stone mining industries. |
| IndustrialVegetables | 0.3+ | Private | The specialized vegetable farming industries. |
| IndustrialWarehouse | 0.3+ | Private | The indutrial building that acts like a resource storage. |
| IndustrialWood | 0.3+ | Private | The specialized forestry industries. |
| StoreBank | 0.3+ | Private | The store that sells *Financial*. |
| StoreBar | 0.3+ | Private | The store that sells *Entertainment*. |
| StoreBeverage | 0.3+ | Private | The store that sells *Beverage*. |
| StoreBookStore | 0.3+ | Private | The store that sells *Paper*. |
| StoreCarStore | 0.3+ | Private | The store that sells *Vehicles*. |
| StoreChemicals | 0.3+ | Private | The store that sells *Chemicals*. |
| StoreConvenienceStore | 0.3+ | Private | The store that sells *Convenience Food*. |
| StoreDrugStore | 0.3+ | Private | The store that sells *Pharmaceuticals*. |
| StoreElectronics | 0.3+ | Private | The store that sells *Electronics*. |
| StoreFashionStore | 0.3+ | Private | The store that sells *Textiles*. |
| StoreFood | 0.3+ | Private | The store that sells *Food*. |
| StoreFurniture | 0.3+ | Private | The store that sells *Furniture*. |
| StoreGasStation | 0.3+ | Private | The store that sells *Petrochemicals*. |
| StoreGeneric | 0.3+ | Private | The non-specific commercial facilities. |
| StoreHotel | 0.3+ | Private | The store that sells *Lodging*. |
| StoreMedia | 0.3+ | Private | The store that sells *Media*. |
| StoreOffice | 0.3+ | Private | The non-specific office facilities. |
| StorePlastics | 0.3+ | Private | The store that sells *Plastics*. |
| StoreRecreation | 0.3+ | Private | The store that sells *Recreation*. |
| StoreRestaurant | 0.3+ | Private | The store that sells *Meals*. |
| StoreSoftware | 0.3+ | Private | The store that sells *Software*. |
| StoreTelecom | 0.3+ | Private | The store that sells *Telecom*. |
| Admin | 0.3+ | Public | The administrative facilities. |
| Attraction | 0.3+ | Public | The buildings in the **Landmarks** or **Tourist Attractions** tab under the *Parks & Recreation* tab. |
| Disaster | 0.3+ | Public | |
| EducationCollege | 0.3+ | Public | The college, which provides level 3 education (well educated). |
| EducationElementary | 0.3+ | Public | The elementary school, which provides level 1 education (poorly educated). |
| EducationGeneric | 0.3+ | Public | The non-specific education facilities. |
| EducationHigh | 0.3+ | Public | The high school, which provides level 2 education (educated). |
| EducationUniversity | 0.3+ | Public | The university, which provides level 4 education (highly educated). |
| Fire  | 0.3+ | Public | |
| FireWatchTower | 0.3+ | Public | |
| Health | 0.3+ | Public | |
| Maintenance | 0.3+ | Public | |
| MortuaryCemetery | 0.3+ | Public | The cemetery, where corpses will not be processed. |
| MortuaryCrematorium | 0.3+ | Public | The crematorium, where corpses will be processed through time. |
| MortuaryGeneric | 0.3+ | Public | The non-specific deathcare facilities. |
| Park | 0.3+ | Public | The non-specific parks. |
| Parking | 0.3+ | Public | |
| Police | 0.3+ | Public | |
| Post  | 0.3+ | Public | |
| Prison | 0.3+ | Public | |
| Research | 0.3+ | Public | |
| BicycleStand | 1.0.6+ | Transport | The bicycle stand marker. |
| BuildingBicycle | 1.0.6+ | Transport | The building that provides bicycle parking. |
| BuildingBus | 0.3+ | Transport | The building that provides bus stops. |
| BuildingCargoAirplane | 0.3+ | Transport | The building that provides the apron for cargo airplanes. |
| BuildingCargoShip | 0.3+ | Transport | The building that provides the wharf for cargo ships. |
| BuildingCargoTrain | 0.3+ | Transport | The building that provides the platform for cargo trains. |
| BuildingFerry | 1.0.5+ | Transport | The building that provides the pier for ferries. |
| BuildingHelicopter | 0.3+ | Transport | The building that provides helipad for passenger helicopters *(Reserved)*. |
| BuildingPassengerAirlane | 0.3+ | Transport | The building that provides the apron for passenger airplanes. |
| BuildingPassengerShip | 0.3+ | Transport | The building that provides the wharf for passenger ships. |
| BuildingPassengerTrain | 0.3+ | Transport | The building that provides the platform for passenger trains. |
| BuildingSubway | 0.3+ | Transport | The building that provides subway stops. |
| BuildingTaxi | 0.3+ | Transport | The building that provides taxi stands. |
| BuildingTram | 0.3+ | Transport | The building that provides tram stops. |
| DepotBus | 0.3+ | Transport | The bus depot. |
| DepotFerry | 1.0.5+ | Transport | The ferry depot. |
| DepotSubway | 0.3+ | Transport | The subway yard. |
| DepotTaxi | 0.3+ | Transport | The taxi depot. |
| DepotTrain | 0.3+ | Transport | The rail yard. |
| DepotTram | 0.3+ | Transport | The tram depot. |
| Helipad | 0.3+ | Transport | The landing platform for helicopters. |
| PostBox | 0.3+ | Transport | The functional, placeable postboxes that will be collected by post vans. |
| SpaceCenter | 0.3+ | Transport | The building that launches rockets. |
| StopBus | 0.3+ | Transport | The bus stop’s marker. |
| StopCargoAirplane | 0.3+ | Transport | The cargo airplane stop’s marker. |
| StopCargoShip | 0.3+ | Transport | The cargo ship stop’s marker. |
| StopCargoTrain | 0.3+ | Transport | The cargo train stop’s marker. |
| StopFerry | 1.0.5+ | Transport | The ferry stop’s marker. |
| StopHelicopter | 0.3+ | Transport | The passenger helicopter stop’s marker *(Reserved)*. |
| StopPassengerAirplane | 0.3+ | Transport | The passenger airplane stop’s marker. |
| StopPassengerShip | 0.3+ | Transport | The passenger ship stop’s marker. |
| StopPassengerTrain | 0.3+ | Transport | The passenger train stop’s marker. |
| StopSubway | 0.3+ | Transport | The subway stop’s marker. |
| StopTaxi | 0.3+ | Transport | The taxi stop’s marker. |
| StopTram | 0.3+ | Transport | The tram stop’s marker. |
| TrafficLight | 0.3+ | Transport | |
| TransportationGeneric | 0.3+ | Transport | The non-specific transportation facilities. |
| Communication | 0.3+ | Utility | |
| PowerBattery | 0.3+ | Utility | The battery station, which stores excessive electricity. |
| PowerDam | 0.3+ | Utility | The hydro-electric power plant, which generates electricity through the surface water’s potential energy. |
| PowerGeneric | 0.3+ | Utility | The non-specific electricity facilities. |
| PowerPlant | 0.3+ | Utility | The power plants whose power is not generated from surface water (`PowerDam`) or wind power (`PowerTurbine`). |
| PowerSubstation | 0.3+ | Utility | The transformer station, which converts high voltage electricity to low voltage. |
| PowerTurbine | 0.3+ | Utility | The wind turbine, which generates electricity from the wind power. |
| Sewage | 0.3+ | Utility | |
| UtilityPole | 0.3+ | Utility | The support of the overhead low voltage power lines. |
| UtilityPylon | 0.3+ | Utility | The support of the overhead high voltage power lines. |
| Waste | 0.3+ | Utility | The garbage collection facilities. |
| Water | 0.3+ | Utility | |

> [!TIP]
> **The difference among Building, Depot & Stop**
>
> * The POI with the category “*Building\<VehicleType\>*” represents a building with the *\<VehicleType\>* transportation services. For example, an International Airport building has the value of `BuildingPassengerTrain, BuildingBus, BuildingCargoAirplane, BuildingPassengerAirplane, BuildingTaxi`.
> * The POI with the category “*Depot\<VehicleType\>*” represents a maintenance / storage building for the *\<VehicleType\>*. For example, a Subway Yard building has the value of `DepotSubway`.
> * The POI with the category “*Stop\<VehicleType\>*” represents a stop on the *\<VehicleType\>*’s transportation route. A transportation building can have multiple stops: For example, a Bus Station building without any upgrade has six platforms, which means that there will be six individual points with the value of `StopBus` marking each plaftorm of the bus terminal; a Train Station without any upgrade has three available platforms, so three individual points with the value of `StopPassengerTrain` will be exported.

## Object

| Value | Version | Note |
| ----- | ------- | ---- |
| Building | 0.2+ |      |
| District | 0.1+ |      |
| Extractor | 1.0+ | The specialized industry area. |
| Landfill | 1.0+ |      |
| MapTile  | 1.0+ | Replaces `Map Tile` since 1.0. |
| ParkDistrict | 1.0.19+ | |
| Pathway  | 0.1+ |      |
| POIPrivate | 1.0+ |    |
| POIPublic  | 1.0+ |    |
| POITransport | 1.0+ |  |
| POIUtility | 1.0+ |    |
| Road  |    0.1+ |      |
| RouteCargo | 1.0+ |    |
| RoutePassenger | 1.0+ | |
| Runway |   1.0+ |      |
| Taxiway |  1.0+ |      |
| Track  |   0.1+ |      |
| Waterway | 1.0+ |      |
| Zoning | 0.1.2+ |      |

### Removed Object Values

These are **removed** Object attribute values:

| Value | Version History | Description |
| ----- | --------------: | ----------- |
| Map Tile |  0.1 - 0.3.7 | Replaced by `MapTile`. |
| POI   |     0.3 - 0.3.7 | Split into four sub-categories, including `POIPrivate`, `POIPublic`, `POITransport` & `POIUtility`. |

## Transport

| Value | Version | Note |
| ----- | ------- | ---- |
| Bus   |    1.0+ |      |
| Ferry |  1.0.5+ |      |
| Ship  |    1.0+ |      |
| Subway |   1.0+ |      |
| Train |    1.0+ |      |
| Tram  |    1.0+ |      |
| *None* |   1.0+ | The fallback value. |
