# Every data set built into Plotlay

The 90 data sets that come with [Plotlay](https://www.getplotlay.com), free on every plan, with nothing to find, download or upload: base maps, terrain for 3D, ABS and US Census boundaries, public data keyed to them, OpenStreetMap on request, state land parcels, live feeds, addresses and places, and the design and building reference. Each has a picture made in Plotlay where it looks its best, its source, licence, coverage, version, limits and the way to open it. **Live version, with the video and a filterable table:** [getplotlay.com/showcase/builtin-data](https://www.getplotlay.com/showcase/builtin-data/)

![A mosaic of twelve pictures made in Plotlay from its built-in data](visuals/hero_16x9.jpg)

[![Open in Plotlay](https://img.shields.io/badge/Open_in-Plotlay-1d4f91)](https://app.plotlay.io/?example=builtin-data&as=client)

The example opens without an account: Greater Sydney's 373 SA2s from the built-in boundaries, with the ABS estimated resident population and income joined, coloured by people per km².

| Family | Sets | What |
|---|---:|---|
| Base maps | 19 | Maps and aerial photos to draw over, Plotlay’s own and open government ones |
| Terrain and land cover | 5 | Ground heights for 3D, contours and value maps, and what covers the ground |
| Official boundaries | 12 | ABS statistical areas, suburbs, postcodes and councils; US states, counties and tracts |
| Public data | 21 | Population, income, housing, work, health and disasters, keyed to the boundaries |
| OpenStreetMap on request | 7 | Buildings and heights, streets, roads, transit routes, land cover and play equipment |
| Land parcels | 5 | Title boundaries from the state cadastres |
| Live feeds | 9 | Fire hotspots, incidents and warnings, read again on a timer |
| Places | 3 | Australian addresses, the world’s airports and the land of the world |
| Design and building reference | 9 | Design codes, the Library, plants, prices, the sun and published models |

## What's here

| File | What |
|---|---|
| [`data/builtin-data.csv`](data/builtin-data.csv) | One row per data set: id, family, name, what it is, coverage, countries, source, licence, the credit Plotlay carries into exports, version, limits, where it is in the app, the connector tools that use it, its picture |
| [`data/builtin-data.json`](data/builtin-data.json) | The same, with the families, as Plotlay's own list (`src/core/datacatalogue.js`) exports it on 2 December 2026 |
| [`data/pictures.csv`](data/pictures.csv) | What each picture shows |
| [`visuals/sets/`](visuals/sets) | One picture per data set (1120 by 630): map pictures from Plotlay's Analysis, base maps, 3D views and screens from the app |
| [`visuals/`](visuals) | The mosaic and the app's Built-in data page on a computer and a phone |
| [`powerbi/`](powerbi) | The example (Greater Sydney's 373 SA2s) as Plotlay's Data layers export it for Power BI: TopoJSON for the Shape Map, a CSV with WKT for Azure Maps, and the joined population and income as a CSV, keyed by SA2 code |

In the app the same list is **Built-in data** (Data layers' start, or search for it). Through Plotlay's connector for AI agents it is the tool `list_builtin_data`.

## The list

### Base maps (19)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Paper](visuals/sets/basemap-light.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Quiet](visuals/sets/basemap-quiet.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Blueprint](visuals/sets/basemap-blueprint.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Ink](visuals/sets/basemap-ink.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Survey](visuals/sets/basemap-survey.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Dusk](visuals/sets/basemap-dusk.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Watercolour](visuals/sets/basemap-watercolour.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Ink poster](visuals/sets/basemap-ink-poster.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Ink streets](visuals/sets/basemap-ink-streets.jpg) | The whole world | OpenStreetMap contributors, Protomaps planet build, styled by Plotlay | ODbL 1.0 |
| [Satellite (Esri World Imagery)](visuals/sets/basemap-sat.jpg) | The whole world | Esri, Vantor, Earthstar Geographics and the GIS User Community | Esri terms (evaluation without a key) |
| [Street (OpenStreetMap)](visuals/sets/basemap-osm.jpg) | The whole world | OpenStreetMap Foundation tile server | ODbL 1.0 (data), tile usage policy |
| [Light Gray (Esri)](visuals/sets/basemap-light-esri.jpg) | The whole world | Esri, HERE, Garmin, OpenStreetMap contributors | Esri terms (evaluation without a key) |
| [Topo (OpenTopoMap)](visuals/sets/basemap-topo.jpg) | The whole world | OpenTopoMap, from OpenStreetMap and SRTM | CC BY-SA (tiles), ODbL (data) |
| [NSW aerial imagery](visuals/sets/basemap-nsw-imagery.jpg) | New South Wales | Spatial Services, NSW Department of Customer Service | CC BY 3.0 AU |
| [Geoscience Australia base map](visuals/sets/basemap-ga-basemap.jpg) | Australia | Geoscience Australia, National Base Map | CC BY 4.0 |
| [US aerial (USDA NAIP)](visuals/sets/basemap-us-naip.jpg) | The contiguous United States | USDA NAIP through USGS The National Map | Public domain |
| [US aerial (USGS National Map)](visuals/sets/basemap-usgs-imagery.jpg) | The United States and territories | USDA and USGS The National Map | Public domain |
| [US topo map (USGS National Map)](visuals/sets/basemap-usgs-topo.jpg) | The United States and territories | USGS The National Map, with Census TIGER/Line, NHD and GNIS | Public domain |
| [Washington DC aerial 2023 (8 cm)](visuals/sets/basemap-dc-ortho.jpg) | District of Columbia | District of Columbia, Open Data DC | CC BY 4.0 |

### Terrain and land cover (5)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Plotlay bare-earth terrain, Australia](visuals/sets/terrain-own.jpg) | Australia, where LiDAR has been flown (most towns and cities); 30 m elsewhere | Mapterhorn 0.0.13, from Geoscience Australia 5 m LiDAR DEM and The LIST 2 m DEM, hosted by Plotlay | CC BY 4.0 (GA), CC BY 3.0 AU (Tasmania) |
| [Mapterhorn bare-earth terrain, worldwide](visuals/sets/terrain-bare.jpg) | The whole world (LiDAR detail where published) | Mapterhorn, from national open terrain models | Open data; each source keeps its own licence |
| [AWS Terrain Tiles, worldwide](visuals/sets/terrain-surface.jpg) | The whole world | Mapzen Terrain Tiles on AWS Open Data | Public domain and CC BY 4.0 |
| [Ground height, 30 m (Geoscience Australia DEM-S)](visuals/sets/raster-ga-dem-s.jpg) | Australia | Geoscience Australia, 1 second SRTM DEM-S (on DEA) | CC BY 4.0 |
| [DEA Land Cover (Landsat)](visuals/sets/landcover-dea.jpg) | Australia | Geoscience Australia, Digital Earth Australia Land Cover Collection 3 | CC BY 4.0 |

### Official boundaries (12)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Suburbs and localities, Australia](visuals/sets/boundaries-au-sal.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Postcodes, Australia](visuals/sets/boundaries-au-poa.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Local government areas (councils), Australia](visuals/sets/boundaries-au-lga.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Statistical Areas Level 2 (SA2), Australia](visuals/sets/boundaries-au-sa2.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Statistical Areas Level 1 (SA1), Australia](visuals/sets/boundaries-au-sa1.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Statistical Areas Level 3 (SA3), Australia](visuals/sets/boundaries-au-sa3.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Statistical Areas Level 4 (SA4), Australia](visuals/sets/boundaries-au-sa4.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [Greater capital city areas, Australia](visuals/sets/boundaries-au-gccsa.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [States and territories, Australia](visuals/sets/boundaries-au-ste.jpg) | Australia | Australian Bureau of Statistics, ASGS Edition 3 (2021) | CC BY 4.0 |
| [States, United States](visuals/sets/boundaries-us-state.jpg) | The United States and territories | U.S. Census Bureau, 2025 Cartographic Boundary Files (1:500,000) | Public domain |
| [Counties, United States](visuals/sets/boundaries-us-county.jpg) | The United States and territories | U.S. Census Bureau, 2025 Cartographic Boundary Files (1:500,000) | Public domain |
| [Census tracts, United States](visuals/sets/boundaries-us-tract.jpg) | The United States and territories | U.S. Census Bureau, 2025 Cartographic Boundary Files (1:500,000) | Public domain |

### Public data (21)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Estimated resident population](visuals/sets/public-au-abs-erp.jpg) | Australia | ABS Regional population | CC BY 4.0 |
| [Population growth: births, deaths and migration](visuals/sets/public-au-abs-growth.jpg) | Australia | ABS Regional population, components | CC BY 4.0 |
| [Income and advantage (Data by Region)](visuals/sets/public-au-abs-income.jpg) | Australia | ABS Data by Region | CC BY 4.0 |
| [Businesses (Data by Region)](visuals/sets/public-au-abs-business.jpg) | Australia | ABS Data by Region | CC BY 4.0 |
| [Building approvals and house sales (Data by Region)](visuals/sets/public-au-abs-building.jpg) | Australia | ABS Data by Region | CC BY 4.0 |
| [Unemployment, modelled (Data by Region)](visuals/sets/public-au-abs-labour.jpg) | Australia | ABS Data by Region | CC BY 4.0 |
| [Housing: tenure and dwelling type (2021 Census)](visuals/sets/public-au-census2021-housing.jpg) | Australia | ABS 2021 Census | CC BY 4.0 |
| [Travel to work (2021 Census)](visuals/sets/public-au-census2021-travel.jpg) | Australia | ABS 2021 Census | CC BY 4.0 |
| [Education (2021 Census)](visuals/sets/public-au-census2021-education.jpg) | Australia | ABS 2021 Census | CC BY 4.0 |
| [Labour force (2021 Census)](visuals/sets/public-au-census2021-work.jpg) | Australia | ABS 2021 Census | CC BY 4.0 |
| [Disaster recovery funding activations (NEMA)](visuals/sets/public-au-nema-drfa.jpg) | Australia | National Emergency Management Agency | CC BY 2.5 AU |
| [Population estimates](visuals/sets/public-us-pep-population.jpg) | The United States | U.S. Census Bureau PEP V2025 | Public domain (U.S. Government work) |
| [GDP by county and industry](visuals/sets/public-us-bea-gdp.jpg) | The United States | U.S. Bureau of Economic Analysis CAGDP2 | Public domain (U.S. Government work) |
| [Jobs and wages (QCEW)](visuals/sets/public-us-bls-qcew.jpg) | The United States | U.S. Bureau of Labor Statistics QCEW | Public domain (U.S. Government work) |
| [Health measures (CDC PLACES)](visuals/sets/public-us-cdc-places.jpg) | The United States | CDC PLACES | Public domain (U.S. Government work) |
| [ACS profile: poverty, education, commute, rent, age](visuals/sets/public-us-acs-profile.jpg) | The United States | U.S. Census Bureau ACS 2020-2024 | Public domain (U.S. Government work) |
| [Metro and micro areas (CBSA)](visuals/sets/public-us-cbsa.jpg) | The United States | U.S. Census Bureau / OMB CBSA 2023 | Public domain (U.S. Government work) |
| [Disaster declarations (FEMA)](visuals/sets/public-us-fema-declarations.jpg) | The United States | FEMA OpenFEMA | OpenFEMA terms (cite FEMA, no endorsement) |
| [Billion-dollar disasters (NOAA)](visuals/sets/public-us-noaa-billions.jpg) | The United States | NOAA NCEI | Public domain (U.S. Government work) |
| [Airport passenger boardings (FAA)](visuals/sets/public-us-faa-boardings.jpg) | The United States | Federal Aviation Administration | Public domain (U.S. Government work) |
| [National park visits (NPS)](visuals/sets/public-us-nps-visits.jpg) | The United States | National Park Service Visitor Use Statistics | Public domain (U.S. Government work) |

### OpenStreetMap on request (7)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Building footprints](visuals/sets/osm-footprints.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |
| [Buildings and heights in 3D (city massing)](visuals/sets/osm-city3d.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |
| [Street and path network (walking)](visuals/sets/osm-walk.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |
| [Road network (driving)](visuals/sets/osm-drive.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |
| [Public transport routes (where no timetable is published)](visuals/sets/osm-transit.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |
| [Land cover shapes](visuals/sets/osm-landcover.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |
| [Play equipment, parks and pitches in 3D](visuals/sets/osm-playgrounds.jpg) | The whole world, as well as each place is mapped | OpenStreetMap contributors | ODbL 1.0 (share-alike) |

### Land parcels (5)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [NSW Cadastre lots](visuals/sets/lots-nsw.jpg) | New South Wales | NSW Spatial Services, NSW_Cadastre map service | CC BY 3.0 AU |
| [Vicmap Property](visuals/sets/lots-vic.jpg) | Victoria | Victorian Department of Energy, Environment and Climate Action, Vicmap Property | CC BY 4.0 |
| [SA parcel cadastre](visuals/sets/parcels-sa.jpg) | South Australia | Land Services SA, Location SA Viewer cadastre | CC BY 4.0 |
| [Queensland cadastre](visuals/sets/parcels-qld.jpg) | Queensland | Queensland Department of Resources, Land Parcel Property Framework | CC BY 4.0 |
| [Tasmanian cadastre (theLIST)](visuals/sets/parcels-tas.jpg) | Tasmania | Land Tasmania, theLIST Cadastral Parcels | CC BY 4.0 |

### Live feeds (9)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [DEA Hotspots](visuals/sets/feed-dea-hotspots.jpg) | Australia | Geoscience Australia, DEA Hotspots | CC BY 4.0 |
| [NASA FIRMS VIIRS NOAA-20](visuals/sets/feed-firms-viirs-noaa20.jpg) | Australia | NASA FIRMS | NASA open data |
| [NASA FIRMS VIIRS NOAA-21](visuals/sets/feed-firms-viirs-noaa21.jpg) | Australia | NASA FIRMS | NASA open data |
| [NASA FIRMS MODIS](visuals/sets/feed-firms-modis.jpg) | Australia | NASA FIRMS | NASA open data |
| [NSW RFS major incidents](visuals/sets/feed-nsw-rfs-incidents.jpg) | New South Wales | NSW Rural Fire Service | CC BY 4.0 |
| [Queensland current bushfires](visuals/sets/feed-qld-bushfires.jpg) | Queensland | Queensland Fire Department | CC BY 4.0 |
| [Queensland bushfire warnings (CAP-AU)](visuals/sets/feed-qld-bushfires-cap.jpg) | Queensland | Queensland Fire Department | CC BY 4.0 |
| [Emergency WA warnings](visuals/sets/feed-wa-warnings.jpg) | Western Australia | Department of Fire and Emergency Services (WA) | CC BY-ND 4.0 |
| [Emergency WA incidents](visuals/sets/feed-wa-incidents.jpg) | Western Australia | Department of Fire and Emergency Services (WA) | CC BY-ND 4.0 |

### Places (3)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Australian addresses (G-NAF)](visuals/sets/gnaf.jpg) | Australia | Geoscape Australia, Geocoded National Address File (open release) | Open G-NAF EULA (CC BY 4.0, not for mailing lists) |
| [The world’s airports (OurAirports)](visuals/sets/airports.jpg) | The whole world | OurAirports | Public domain |
| [Land of the world (Natural Earth)](visuals/sets/world-land.jpg) | The whole world | Natural Earth | Public domain |

### Design and building reference (9)

| Data set | Covers | Source | Licence |
|---|---|---|---|
| [Design code packs](visuals/sets/codepacks.jpg) | Australia, New Zealand, the UK, Ireland, the US, Canada, Singapore, France, Spain, Germany | Each jurisdiction’s published code (cited per rule) | Plotlay’s own summaries; the codes stay their publishers’ |
| [The Library](visuals/sets/library.jpg) | Everywhere (Australian sizes first) | Plotlay | Plotlay |
| [The plant list](visuals/sets/plants.jpg) | Australia first, then New Zealand, Britain, North America, the Mediterranean, southern Africa and the tropics | Plotlay, from published horticultural references | Plotlay |
| [Australian price book](visuals/sets/pricebook.jpg) | Australia (adjusted for other places) | Published trade rate and cost guides, and estimates where none could be read (each line says which) | Plotlay |
| [Cost levels and exchange rates](visuals/sets/costfactors.jpg) | 32 countries and regions | International construction cost comparisons; Frankfurter (ECB reference rates) | Plotlay (factors); ECB rates are free to use |
| [Sun position (NOAA)](visuals/sets/sun.jpg) | Everywhere | NOAA Global Monitoring Laboratory solar position equations | Public domain |
| [Road rules and rush hour slowdowns](visuals/sets/roadrules.jpg) | Australia and the United States | Australian Road Rules, US state statutes and city rules, TomTom Traffic Index 2025 (read 18 Nov 2026) | Cited figures |
| [Land cover and surface heat (CSIRO)](visuals/sets/heat.jpg) | Calibrated in Darwin; indicative elsewhere | Meyers, Langston, Devereux and Lin (2020), CSIRO, Table 4 | Cited |
| [Flood hazard curves (Australian Rainfall and Runoff)](visuals/sets/floodhazard.jpg) | Australia (any flood study you bring) | Australian Rainfall and Runoff 2019, Book 6 Chapter 7 (Smith, Davey and Cox 2014; AIDR Guideline 7-3) | Cited |

## How the pictures were made

- Data layers were built with Plotlay's own tools, signed out, nothing uploaded: `use_boundaries`, `add_public_data`, `style_data_layer`, `add_osm_footprints`, `walking_catchments`, `drive_times`, `transit_times`, `add_land_lots`, `add_live_feed`, `hex_land_cover`, `add_raster`, `heat_what_if`. Map pictures were exported from Analysis at 1920 by 1080.
- Base maps, 3D views and screens were captured from the app at app.plotlay.io. The live feeds are as read on 2 December 2026.
- The SA parcel cadastre is pictured by its card in the app: the SA Government's parcel service answered 503 all afternoon on 2 December 2026.
- The airports and world land pictures come from the [Flights from Australia](https://github.com/cjmuldoon/plotlay-flights-from-australia) showcase, and the sun picture from the Adelaide winter sun showcase.

## Read it carefully

- Not listed: files you bring yourself (timetables, flood studies, GeoTIFFs, tables, drawings) and base maps that need your own key (Mapbox, Google, Nearmap, MapTiler).
- Each set keeps its own licence (the `licence` and `credit` columns). OpenStreetMap data is ODbL: maps and files made from it must credit OpenStreetMap and stay under the ODbL.
- Accuracy depends on each source: boundaries are generalised for drawing, terrain is 5 to 30 m, OpenStreetMap is as complete as its mappers made it, live feeds are as current as their publisher.
- Census 2021 figures describe August 2021, when Sydney and Melbourne were in lockdown.
- Design codes are reference only, estimates are indicative, and the heat what-if is an indicative model.

## Licence

The list (`data/`) is CC BY 4.0; the Power BI files (`powerbi/`) are derived from ABS data under CC BY 4.0; the pictures (`visuals/`) are CC BY 4.0 with each picture's data credit, as set out in [NOTICE](NOTICE). This is independent work using open data, not endorsed by any of the publishers named.
