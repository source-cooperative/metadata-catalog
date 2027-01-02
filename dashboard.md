# Source Cooperative catalog — status

_Updated 2027-01-02 09:12 UTC by the nightly pipeline._

**571 datasets cataloged**  ·  **154 queued for next run**  ·  last run handled **10**

## Last run

<details><summary>✅ drafted — 10 datasets</summary>

| repo                                                                                                       |
| ---------------------------------------------------------------------------------------------------------- |
| [portolan-mirrors/eth-global-canopy-height](https://source.coop/portolan-mirrors/eth-global-canopy-height) |
| [portolan-mirrors/ghap-pm25](https://source.coop/portolan-mirrors/ghap-pm25)                               |
| [portolan-mirrors/global-streetscapes](https://source.coop/portolan-mirrors/global-streetscapes)           |
| [portolan-mirrors/globathy](https://source.coop/portolan-mirrors/globathy)                                 |
| [portolan-mirrors/iceye-open-data](https://source.coop/portolan-mirrors/iceye-open-data)                   |
| [portolan-mirrors/io-lulc-annual](https://source.coop/portolan-mirrors/io-lulc-annual)                     |
| [portolan-mirrors/noaa-digital-coast-lidar](https://source.coop/portolan-mirrors/noaa-digital-coast-lidar) |
| [portolan-mirrors/open-buildings-temporal](https://source.coop/portolan-mirrors/open-buildings-temporal)   |
| [portolan-mirrors/openlandmap-ecodatacube](https://source.coop/portolan-mirrors/openlandmap-ecodatacube)   |
| [portolan-mirrors/usgs-3dhp](https://source.coop/portolan-mirrors/usgs-3dhp)                               |

</details>


## Recent runs

| run                                                                                                    | outcome | drafted | redraft | resets | failed | queued | cataloged |
| ------------------------------------------------------------------------------------------------------ | ------- | ------: | ------: | -----: | -----: | -----: | --------: |
| [2027-01-02](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/53275357590) | ✅       |      10 |         |        |        |    144 |       571 |
| [2027-01-01](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/53117168822) | ✅       |      10 |         |        |        |    154 |       561 |
| [2026-12-31](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/52936599558) | ✅       |      10 |         |        |        |    164 |       551 |
| [2026-12-30](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/52718011264) | ✅       |      10 |         |        |        |    174 |       541 |
| [2026-12-29](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/52488850236) | ✅       |      10 |         |        |        |    184 |       531 |
| [2026-12-28](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/52265584650) | ✅       |      10 |         |        |        |    194 |       521 |
| [2026-12-27](https://github.com/source-cooperative/metadata-catalog-pipeline/actions/runs/52084846557) | ❌       |         |         |        |        |    146 |       511 |

## Persistent failures

**3 datasets failing**  ·  3 open issues  ·  oldest **101d**  ·  **3** ≥30d  ·  [all open issues](https://github.com/source-cooperative/metadata-catalog/issues?q=is%3Aissue+is%3Aopen+label%3Aprobe-failure)

<details><summary>the 3 open issues, oldest first</summary>

| repo                                                                         | age (d) |                                                                     issue |
| ---------------------------------------------------------------------------- | ------: | ------------------------------------------------------------------------: |
| [alukach/firesmoke](https://source.coop/alukach/firesmoke)                   |     101 | [#166](https://github.com/source-cooperative/metadata-catalog/issues/166) |
| [portolan/portolan-pipeline](https://source.coop/portolan/portolan-pipeline) |      57 | [#169](https://github.com/source-cooperative/metadata-catalog/issues/169) |
| [ftw/benchmark-data](https://source.coop/ftw/benchmark-data)                 |      42 | [#172](https://github.com/source-cooperative/metadata-catalog/issues/172) |

</details>

## Perpetual gaps

**1 dataset** re-queued every run without progress — each retry fetched the repo's keys and hit the same gap.

| repo                                                                         | gap                 | runs | since      | retries  |
| ---------------------------------------------------------------------------- | ------------------- | ---: | ---------- | -------- |
| [portolan/portolan-pipeline](https://source.coop/portolan/portolan-pipeline) | all_failed .parquet |    3 | 2026-10-22 | next run |

## 31 datasets need a prober

<details><summary>by format — ranked by bytes unlocked if built</summary>

<details><summary>.tar — 2 datasets · 29.5 TB</summary>

| repo                                                                                             |   bytes |
| ------------------------------------------------------------------------------------------------ | ------: |
| [mapterhorn/mapterhorn](https://source.coop/mapterhorn/mapterhorn)                               | 29.5 TB |
| [symbotic-computing-lab/core50-subset](https://source.coop/symbotic-computing-lab/core50-subset) | 40.3 MB |

</details>

<details><summary>.zip — 9 datasets · 23.7 TB</summary>

| repo                                                                                                                           |    bytes |
| ------------------------------------------------------------------------------------------------------------------------------ | -------: |
| [harvard-lil/gov-data](https://source.coop/harvard-lil/gov-data)                                                               |  23.6 TB |
| [major-tom/core-dem](https://source.coop/major-tom/core-dem)                                                                   |  23.9 GB |
| [taco/darktom](https://source.coop/taco/darktom)                                                                               |   3.0 GB |
| [symbotic-computing-lab/chesapeake-land-cover-subset](https://source.coop/symbotic-computing-lab/chesapeake-land-cover-subset) |   2.2 GB |
| [asterisk-labs/taco-api-fixtures](https://source.coop/asterisk-labs/taco-api-fixtures)                                         |   2.0 GB |
| [asterisk-labs/cng2026](https://source.coop/asterisk-labs/cng2026)                                                             |   1.1 GB |
| [earthgenome/storm-events-db](https://source.coop/earthgenome/storm-events-db)                                                 | 336.6 MB |
| [asterisk-labs/cozip-api-fixtures](https://source.coop/asterisk-labs/cozip-api-fixtures)                                       | 244.8 KB |
| [asterisk-labs/cozip](https://source.coop/asterisk-labs/cozip)                                                                 |  98.5 KB |

</details>

<details><summary>.laz — 1 dataset · 199.7 GB</summary>

| repo                                                                                 |    bytes |
| ------------------------------------------------------------------------------------ | -------: |
| [smartmaps/adopt-hokkaido-lidar](https://source.coop/smartmaps/adopt-hokkaido-lidar) | 199.7 GB |

</details>

<details><summary>.mkv — 1 dataset · 10.9 GB</summary>

| repo                                                                                                   |   bytes |
| ------------------------------------------------------------------------------------------------------ | ------: |
| [dataforcanada/d4c-datapkg-field-imagery](https://source.coop/dataforcanada/d4c-datapkg-field-imagery) | 10.9 GB |

</details>

<details><summary>.json — 13 datasets · 6.0 GB</summary>

| repo                                                                                                 |    bytes |
| ---------------------------------------------------------------------------------------------------- | -------: |
| [portolan-mirrors/alphaearth-embeddings](https://source.coop/portolan-mirrors/alphaearth-embeddings) |   3.1 GB |
| [portolan-mirrors/noaa-eri](https://source.coop/portolan-mirrors/noaa-eri)                           |   1.3 GB |
| [portolan-mirrors/vantor-open-data](https://source.coop/portolan-mirrors/vantor-open-data)           | 887.4 MB |
| [troyschmidt/hurrevac-storm-advisories](https://source.coop/troyschmidt/hurrevac-storm-advisories)   | 321.4 MB |
| [geospatialjeff/oam-portolan](https://source.coop/geospatialjeff/oam-portolan)                       | 176.9 MB |
| [portolan-mirrors/umbra-open-data](https://source.coop/portolan-mirrors/umbra-open-data)             | 121.5 MB |
| [portolan-mirrors/capella-open-data](https://source.coop/portolan-mirrors/capella-open-data)         |  93.7 MB |
| [portolan-mirrors/wyvern-open-data](https://source.coop/portolan-mirrors/wyvern-open-data)           |  12.3 MB |
| [fiboa/br-ba-lem](https://source.coop/fiboa/br-ba-lem)                                               |   7.3 MB |
| [tge-labs/314maps](https://source.coop/tge-labs/314maps)                                             |   3.2 MB |
| [youssef-harby/overture-maps-stac](https://source.coop/youssef-harby/overture-maps-stac)             | 718.0 KB |
| [fish-pace/chla-z](https://source.coop/fish-pace/chla-z)                                             |  12.0 KB |
| [cboettig/glen](https://source.coop/cboettig/glen)                                                   |  10.9 KB |

</details>

<details><summary>.gndc — 1 dataset · 720.9 MB</summary>

| repo                                                                     |    bytes |
| ------------------------------------------------------------------------ | -------: |
| [jianbo/gndc-higlass-ls20](https://source.coop/jianbo/gndc-higlass-ls20) | 720.9 MB |

</details>

<details><summary>.vtpk — 1 dataset · 74.5 MB</summary>

| repo                                           |   bytes |
| ---------------------------------------------- | ------: |
| [gishub/vtpk](https://source.coop/gishub/vtpk) | 74.5 MB |

</details>

<details><summary>.hdf — 1 dataset · 71.4 MB</summary>

| repo                                                           |   bytes |
| -------------------------------------------------------------- | ------: |
| [pangeo/example-hdf4](https://source.coop/pangeo/example-hdf4) | 71.4 MB |

</details>

<details><summary>.rumi — 1 dataset · 43.2 MB</summary>

| repo                                                                                   |   bytes |
| -------------------------------------------------------------------------------------- | ------: |
| [asterisk-labs/rumi-api-fixtures](https://source.coop/asterisk-labs/rumi-api-fixtures) | 43.2 MB |

</details>

<details><summary>(no format) — 1 dataset · 667.5 KB</summary>

| repo                                               |    bytes |
| -------------------------------------------------- | -------: |
| [ganzk/mod11a1](https://source.coop/ganzk/mod11a1) | 667.5 KB |

</details>

</details>

## Catalog funnel

_Each bucket links to its datasets under [Datasets per category](#datasets-per-category)._

| group                       | agg count | agg bytes | count |    bytes |
| --------------------------- | --------: | --------: | ----: | -------: |
| [CATALOGED](#cataloged)     |       517 |    6.5 PB |       |          |
|   drafted                   |           |           |   517 |   6.5 PB |
| [BACKLOG](#backlog)         |        19 |  379.9 TB |       |          |
|   in s3, not yet seeded     |           |           |     6 | 370.0 TB |
|   not-yet-cataloged         |           |           |    12 |   9.9 TB |
|   no_probe .hdf             |           |           |     1 |  71.4 MB |
| [SKIPPED](#skipped)         |       350 |    6.4 PB |       |          |
|   unlisted                  |           |           |   215 |   6.4 PB |
|   no_prober                 |           |           |    26 |  23.9 TB |
|   test_repo                 |           |           |     8 |   2.0 TB |
|   tiny                      |           |           |   101 |  51.8 KB |
| [UNREGISTERED](#mismatches) |        50 |  574.1 TB |       |          |
|   stowaways                 |           |           |    50 | 574.1 TB |
| S3 total                    |       936 |   13.4 PB |       |          |

## Datasets per category

_Each entry expands to the datasets counted in it (collapsed by default)._

### CATALOGED

<details><summary>drafted — 517 datasets (6.5 PB)</summary>

| repo                                                                                                                                                 |    bytes |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------: |
| [harvard-lil/smithsonian-open-access](https://source.coop/harvard-lil/smithsonian-open-access)                                                       | 852.2 TB |
| [bkr/icon](https://source.coop/bkr/icon)                                                                                                             | 743.4 TB |
| [tge-labs/aef](https://source.coop/tge-labs/aef)                                                                                                     | 576.6 TB |
| [bkr/geo](https://source.coop/bkr/geo)                                                                                                               | 571.9 TB |
| [tge-labs/aef-mosaic](https://source.coop/tge-labs/aef-mosaic)                                                                                       | 552.9 TB |
| [ftw/global-data](https://source.coop/ftw/global-data)                                                                                               | 369.0 TB |
| [dynamical/ecmwf-ifs-grib](https://source.coop/dynamical/ecmwf-ifs-grib)                                                                             | 354.5 TB |
| [geoai-ucph/gvsm](https://source.coop/geoai-ucph/gvsm)                                                                                               | 339.2 TB |
| [clay/lgnd-embeddings](https://source.coop/clay/lgnd-embeddings)                                                                                     | 223.7 TB |
| [dynamical/noaa-gefs-forecast-35-day](https://source.coop/dynamical/noaa-gefs-forecast-35-day)                                                       | 221.9 TB |
| [bkr/polar](https://source.coop/bkr/polar)                                                                                                           | 190.9 TB |
| [bkr/ifs](https://source.coop/bkr/ifs)                                                                                                               | 176.8 TB |
| [earthgenome/earthindeximagery](https://source.coop/earthgenome/earthindeximagery)                                                                   | 171.2 TB |
| [bkr/dmi](https://source.coop/bkr/dmi)                                                                                                               | 116.4 TB |
| [govscape/eota-pdf-archive](https://source.coop/govscape/eota-pdf-archive)                                                                           | 107.3 TB |
| [bkr/metoffice](https://source.coop/bkr/metoffice)                                                                                                   |  90.0 TB |
| [dynamical/dwd-icon-grib](https://source.coop/dynamical/dwd-icon-grib)                                                                               |  82.6 TB |
| [earthgenome/sentinel2-temporal-mosaics](https://source.coop/earthgenome/sentinel2-temporal-mosaics)                                                 |  76.3 TB |
| [cworthy/dor-efficiency-atlas](https://source.coop/cworthy/dor-efficiency-atlas)                                                                     |  74.1 TB |
| [cworthy/oae-efficiency-atlas](https://source.coop/cworthy/oae-efficiency-atlas)                                                                     |  56.6 TB |
| [dynamical/ecmwf-ifs-ens-forecast-15-day-0-25-degree](https://source.coop/dynamical/ecmwf-ifs-ens-forecast-15-day-0-25-degree)                       |  55.3 TB |
| [agentmorris/lila-wildlife](https://source.coop/agentmorris/lila-wildlife)                                                                           |  49.7 TB |
| [bkr/geos](https://source.coop/bkr/geos)                                                                                                             |  39.6 TB |
| [earthgenome/earthindeximagery-v7](https://source.coop/earthgenome/earthindeximagery-v7)                                                             |  32.8 TB |
| [dynamical/noaa-gfs-forecast](https://source.coop/dynamical/noaa-gfs-forecast)                                                                       |  30.6 TB |
| [bkr/silam-dust](https://source.coop/bkr/silam-dust)                                                                                                 |  30.3 TB |
| [mapterhorn/mapterhorn](https://source.coop/mapterhorn/mapterhorn)                                                                                   |  29.5 TB |
| [tge-labs/meta-chm-v2](https://source.coop/tge-labs/meta-chm-v2)                                                                                     |  23.8 TB |
| [carbonplan/carbonplan-ocr](https://source.coop/carbonplan/carbonplan-ocr)                                                                           |  18.7 TB |
| [fused/overture](https://source.coop/fused/overture)                                                                                                 |  18.0 TB |
| [dynamical/noaa-hrrr-forecast-48-hour](https://source.coop/dynamical/noaa-hrrr-forecast-48-hour)                                                     |  13.5 TB |
| [bkr/marine](https://source.coop/bkr/marine)                                                                                                         |  12.1 TB |
| [earthgenome/earthindex-embeddings-v7](https://source.coop/earthgenome/earthindex-embeddings-v7)                                                     |  12.0 TB |
| [earthgenome/earthindexembeddings](https://source.coop/earthgenome/earthindexembeddings)                                                             |   8.5 TB |
| [bkr/mrms](https://source.coop/bkr/mrms)                                                                                                             |   8.0 TB |
| [bkr/precipradar](https://source.coop/bkr/precipradar)                                                                                               |   7.7 TB |
| [clay/clay-v1-5-naip-2](https://source.coop/clay/clay-v1-5-naip-2)                                                                                   |   6.6 TB |
| [major-tom/elliot-pretrain](https://source.coop/major-tom/elliot-pretrain)                                                                           |   6.3 TB |
| [ftw/benchmark-data](https://source.coop/ftw/benchmark-data)                                                                                         |   5.6 TB |
| [wherobots/fields-of-the-world](https://source.coop/wherobots/fields-of-the-world)                                                                   |   5.4 TB |
| [malariaatlas/lst](https://source.coop/malariaatlas/lst)                                                                                             |   5.3 TB |
| [auspatious/geomad-sids](https://source.coop/auspatious/geomad-sids)                                                                                 |   4.5 TB |
| [ausantarctic/ghrsst-mur-v2](https://source.coop/ausantarctic/ghrsst-mur-v2)                                                                         |   4.4 TB |
| [bkr/gmgi](https://source.coop/bkr/gmgi)                                                                                                             |   4.1 TB |
| [bkr/imerg](https://source.coop/bkr/imerg)                                                                                                           |   4.0 TB |
| [bkr/gfs](https://source.coop/bkr/gfs)                                                                                                               |   3.8 TB |
| [vida/google-microsoft-open-buildings](https://source.coop/vida/google-microsoft-open-buildings)                                                     |   3.6 TB |
| [ocean-icechunks/pacioos](https://source.coop/ocean-icechunks/pacioos)                                                                               |   3.4 TB |
| [ismip/ismip7-ais-forcing](https://source.coop/ismip/ismip7-ais-forcing)                                                                             |   3.1 TB |
| [ismip/ismip7-gris-forcing](https://source.coop/ismip/ismip7-gris-forcing)                                                                           |   2.9 TB |
| [wildland-almanac/conus](https://source.coop/wildland-almanac/conus)                                                                                 |   2.8 TB |
| [vida/google-microsoft-osm-open-buildings](https://source.coop/vida/google-microsoft-osm-open-buildings)                                             |   2.8 TB |
| [malariaatlas/tcw](https://source.coop/malariaatlas/tcw)                                                                                             |   2.7 TB |
| [malariaatlas/tcb](https://source.coop/malariaatlas/tcb)                                                                                             |   2.7 TB |
| [malariaatlas/evi](https://source.coop/malariaatlas/evi)                                                                                             |   2.6 TB |
| [dynamical/ecmwf-aifs-single-forecast](https://source.coop/dynamical/ecmwf-aifs-single-forecast)                                                     |   2.3 TB |
| [tge-labs/ftw-olmoearth](https://source.coop/tge-labs/ftw-olmoearth)                                                                                 |   1.9 TB |
| [root-geospatial/flight-tracks](https://source.coop/root-geospatial/flight-tracks)                                                                   |   1.8 TB |
| [englacial/zagg](https://source.coop/englacial/zagg)                                                                                                 |   1.4 TB |
| [wildland-almanac/california](https://source.coop/wildland-almanac/california)                                                                       |   1.3 TB |
| [englacial/ismip6](https://source.coop/englacial/ismip6)                                                                                             |   1.3 TB |
| [smartmaps/japan-seamlessphoto](https://source.coop/smartmaps/japan-seamlessphoto)                                                                   |   1.2 TB |
| [portolan-mirrors/gem-15-catalog](https://source.coop/portolan-mirrors/gem-15-catalog)                                                               |   1.2 TB |
| [cholmes/google-open-buildings](https://source.coop/cholmes/google-open-buildings)                                                                   |   1.2 TB |
| [dynamical/noaa-gefs-analysis](https://source.coop/dynamical/noaa-gefs-analysis)                                                                     |   1.1 TB |
| [bkr/cams](https://source.coop/bkr/cams)                                                                                                             |   1.0 TB |
| [portolan-mirrors/forest-data-partnership-catalog](https://source.coop/portolan-mirrors/forest-data-partnership-catalog)                             | 961.1 GB |
| [cboettig/land-cover](https://source.coop/cboettig/land-cover)                                                                                       | 956.3 GB |
| [walkthru-earth/indices](https://source.coop/walkthru-earth/indices)                                                                                 | 949.6 GB |
| [wildland-almanac/treatment-scenarios](https://source.coop/wildland-almanac/treatment-scenarios)                                                     | 894.7 GB |
| [taco/3dclouds](https://source.coop/taco/3dclouds)                                                                                                   | 832.5 GB |
| [walkthru-earth/dem-terrain](https://source.coop/walkthru-earth/dem-terrain)                                                                         | 831.4 GB |
| [opengeohub/ogh-landster](https://source.coop/opengeohub/ogh-landster)                                                                               | 828.7 GB |
| [cholmes/overture](https://source.coop/cholmes/overture)                                                                                             | 779.1 GB |
| [portolan-mirrors/glc-fcs30d](https://source.coop/portolan-mirrors/glc-fcs30d)                                                                       | 754.4 GB |
| [smartmaps/xing](https://source.coop/smartmaps/xing)                                                                                                 | 748.1 GB |
| [dynamical/noaa-gfs-analysis](https://source.coop/dynamical/noaa-gfs-analysis)                                                                       | 700.7 GB |
| [bkr/nsrdb](https://source.coop/bkr/nsrdb)                                                                                                           | 641.0 GB |
| [rcr/usfs-tcc](https://source.coop/rcr/usfs-tcc)                                                                                                     | 628.9 GB |
| [geospatialml/terrabit](https://source.coop/geospatialml/terrabit)                                                                                   | 626.2 GB |
| [earthgenome/food-twin](https://source.coop/earthgenome/food-twin)                                                                                   | 544.1 GB |
| [fika/waternet](https://source.coop/fika/waternet)                                                                                                   | 527.0 GB |
| [kylebarron/usgs-landcover](https://source.coop/kylebarron/usgs-landcover)                                                                           | 506.5 GB |
| [clay/lgnd-clay-v1-5-sentinel-2-l2a](https://source.coop/clay/lgnd-clay-v1-5-sentinel-2-l2a)                                                         | 503.2 GB |
| [planet/disasterdata](https://source.coop/planet/disasterdata)                                                                                       | 494.1 GB |
| [protomaps/openstreetmap](https://source.coop/protomaps/openstreetmap)                                                                               | 488.7 GB |
| [reflective/geomipzarr](https://source.coop/reflective/geomipzarr)                                                                                   | 474.1 GB |
| [smartmaps/cogenerate](https://source.coop/smartmaps/cogenerate)                                                                                     | 427.7 GB |
| [giswqs/tn-imagery](https://source.coop/giswqs/tn-imagery)                                                                                           | 412.5 GB |
| [smartmaps/foil4gr1](https://source.coop/smartmaps/foil4gr1)                                                                                         | 399.3 GB |
| [bkr/weatherreal](https://source.coop/bkr/weatherreal)                                                                                               | 399.2 GB |
| [abry-tudelft/eubucco](https://source.coop/abry-tudelft/eubucco)                                                                                     | 395.2 GB |
| [rseg/sentinel1-lfmc](https://source.coop/rseg/sentinel1-lfmc)                                                                                       | 391.5 GB |
| [ftw/harmonized-field-data](https://source.coop/ftw/harmonized-field-data)                                                                           | 389.9 GB |
| [smartmaps/japan-geotiff-dem](https://source.coop/smartmaps/japan-geotiff-dem)                                                                       | 376.7 GB |
| [bkr/aoml](https://source.coop/bkr/aoml)                                                                                                             | 361.3 GB |
| [cboettig/gbif](https://source.coop/cboettig/gbif)                                                                                                   | 337.8 GB |
| [geovibes/search](https://source.coop/geovibes/search)                                                                                               | 330.6 GB |
| [eco4cast/neon4cast-forecasts](https://source.coop/eco4cast/neon4cast-forecasts)                                                                     | 330.1 GB |
| [taco/methaneset](https://source.coop/taco/methaneset)                                                                                               | 325.0 GB |
| [opsis-oxford/st-lucia-imagery-2022](https://source.coop/opsis-oxford/st-lucia-imagery-2022)                                                         | 304.3 GB |
| [bkr/err](https://source.coop/bkr/err)                                                                                                               | 288.6 GB |
| [cboettig/bioclimate](https://source.coop/cboettig/bioclimate)                                                                                       | 288.2 GB |
| [dynamical/noaa-mrms-conus-analysis-hourly](https://source.coop/dynamical/noaa-mrms-conus-analysis-hourly)                                           | 263.3 GB |
| [wildland-almanac/global](https://source.coop/wildland-almanac/global)                                                                               | 249.9 GB |
| [smartmaps/ngs](https://source.coop/smartmaps/ngs)                                                                                                   | 232.0 GB |
| [tge-labs/globalbuildingatlas-lod1](https://source.coop/tge-labs/globalbuildingatlas-lod1)                                                           | 224.7 GB |
| [tge-labs/openbuildingmap](https://source.coop/tge-labs/openbuildingmap)                                                                             | 208.3 GB |
| [henryspatialanalysis/openpois](https://source.coop/henryspatialanalysis/openpois)                                                                   | 203.3 GB |
| [smartmaps/gel](https://source.coop/smartmaps/gel)                                                                                                   | 196.0 GB |
| [cboettig/fire](https://source.coop/cboettig/fire)                                                                                                   | 180.9 GB |
| [cboettig/carbon](https://source.coop/cboettig/carbon)                                                                                               | 172.0 GB |
| [cboettig/invasives](https://source.coop/cboettig/invasives)                                                                                         | 170.5 GB |
| [pfrost/climacell-monthly](https://source.coop/pfrost/climacell-monthly)                                                                             | 162.4 GB |
| [giswqs/giw](https://source.coop/giswqs/giw)                                                                                                         | 146.6 GB |
| [cboettig/coral-reef-watch](https://source.coop/cboettig/coral-reef-watch)                                                                           | 144.4 GB |
| [cboettig/wetlands](https://source.coop/cboettig/wetlands)                                                                                           | 130.3 GB |
| [nlebovits/phl-aerial-imagery](https://source.coop/nlebovits/phl-aerial-imagery)                                                                     | 129.6 GB |
| [hdx/google-open-buildings](https://source.coop/hdx/google-open-buildings)                                                                           | 123.4 GB |
| [wherobots/usa-structures](https://source.coop/wherobots/usa-structures)                                                                             | 122.5 GB |
| [kerner-lab/fields-of-the-world](https://source.coop/kerner-lab/fields-of-the-world)                                                                 | 120.8 GB |
| [cboettig/commodities](https://source.coop/cboettig/commodities)                                                                                     | 111.3 GB |
| [tge-labs/worldtensor](https://source.coop/tge-labs/worldtensor)                                                                                     | 105.7 GB |
| [hdx/microsoft-open-buildings](https://source.coop/hdx/microsoft-open-buildings)                                                                     | 105.1 GB |
| [cboettig/landfire](https://source.coop/cboettig/landfire)                                                                                           | 103.3 GB |
| [alexgleith/tasmania-dem-2m](https://source.coop/alexgleith/tasmania-dem-2m)                                                                         |  95.2 GB |
| [pacificspatial/field-polygon-jp](https://source.coop/pacificspatial/field-polygon-jp)                                                               |  94.8 GB |
| [wadhwani-ai/wiai-pm-open-data](https://source.coop/wadhwani-ai/wiai-pm-open-data)                                                                   |  91.8 GB |
| [cboettig/coastal](https://source.coop/cboettig/coastal)                                                                                             |  88.7 GB |
| [cholmes/portolan-nl](https://source.coop/cholmes/portolan-nl)                                                                                       |  83.1 GB |
| [portolan-mirrors/gwl-fcs30d](https://source.coop/portolan-mirrors/gwl-fcs30d)                                                                       |  82.9 GB |
| [giswqs/nwi](https://source.coop/giswqs/nwi)                                                                                                         |  82.4 GB |
| [cboettig/usfs](https://source.coop/cboettig/usfs)                                                                                                   |  80.3 GB |
| [cboettig/rap](https://source.coop/cboettig/rap)                                                                                                     |  74.2 GB |
| [planet/venezuela-earthquake-2026-06-24](https://source.coop/planet/venezuela-earthquake-2026-06-24)                                                 |  74.0 GB |
| [redcastle-resources/treemap](https://source.coop/redcastle-resources/treemap)                                                                       |  73.0 GB |
| [youssef-harby/egms-copernicus](https://source.coop/youssef-harby/egms-copernicus)                                                                   |  73.0 GB |
| [nlebovits/jrc-glofas](https://source.coop/nlebovits/jrc-glofas)                                                                                     |  70.8 GB |
| [vizzuality/hfp-100](https://source.coop/vizzuality/hfp-100)                                                                                         |  70.4 GB |
| [protovoters/vf-country-us-state-tx-county-travis](https://source.coop/protovoters/vf-country-us-state-tx-county-travis)                             |  67.9 GB |
| [cboettig/high-seas](https://source.coop/cboettig/high-seas)                                                                                         |  66.4 GB |
| [cholmes/eurocrops](https://source.coop/cholmes/eurocrops)                                                                                           |  65.7 GB |
| [cboettig/overturemaps](https://source.coop/cboettig/overturemaps)                                                                                   |  64.7 GB |
| [tge-labs/s2-stac-geoparquet](https://source.coop/tge-labs/s2-stac-geoparquet)                                                                       |  63.9 GB |
| [pacificspatial/flateau](https://source.coop/pacificspatial/flateau)                                                                                 |  63.3 GB |
| [planet/rapidcrops](https://source.coop/planet/rapidcrops)                                                                                           |  62.6 GB |
| [csaybar/methaneset](https://source.coop/csaybar/methaneset)                                                                                         |  62.2 GB |
| [cboettig/obis](https://source.coop/cboettig/obis)                                                                                                   |  61.6 GB |
| [avikertesz/002](https://source.coop/avikertesz/002)                                                                                                 |  61.4 GB |
| [cboettig/census](https://source.coop/cboettig/census)                                                                                               |  61.3 GB |
| [planet/eu-field-boundaries](https://source.coop/planet/eu-field-boundaries)                                                                         |  61.3 GB |
| [fused/fsq-os-places](https://source.coop/fused/fsq-os-places)                                                                                       |  60.3 GB |
| [mghydro/delineator](https://source.coop/mghydro/delineator)                                                                                         |  57.7 GB |
| [cboettig/globio](https://source.coop/cboettig/globio)                                                                                               |  52.8 GB |
| [fiboa/data](https://source.coop/fiboa/data)                                                                                                         |  49.9 GB |
| [cboettig/usgs-nhd](https://source.coop/cboettig/usgs-nhd)                                                                                           |  48.8 GB |
| [tge-labs/mgrs](https://source.coop/tge-labs/mgrs)                                                                                                   |  45.6 GB |
| [cboettig/coastwatch](https://source.coop/cboettig/coastwatch)                                                                                       |  44.9 GB |
| [planet/skyscraper](https://source.coop/planet/skyscraper)                                                                                           |  44.6 GB |
| [portolan-mirrors/global-soil-salinity](https://source.coop/portolan-mirrors/global-soil-salinity)                                                   |  42.1 GB |
| [portolan-mirrors/ghap-pm25](https://source.coop/portolan-mirrors/ghap-pm25)                                                                         |  41.9 GB |
| [portolan-mirrors/firms-catalog](https://source.coop/portolan-mirrors/firms-catalog)                                                                 |  41.3 GB |
| [portolan-mirrors/global-surface-water](https://source.coop/portolan-mirrors/global-surface-water)                                                   |  41.1 GB |
| [portolan-mirrors/landfire](https://source.coop/portolan-mirrors/landfire)                                                                           |  39.9 GB |
| [tsnow03/antarctic-landsat8-sea-surface-temp](https://source.coop/tsnow03/antarctic-landsat8-sea-surface-temp)                                       |  39.9 GB |
| [portolan-mirrors/unosat](https://source.coop/portolan-mirrors/unosat)                                                                               |  36.5 GB |
| [ftw/ftw-grid](https://source.coop/ftw/ftw-grid)                                                                                                     |  33.0 GB |
| [cboettig/nci-frontiers](https://source.coop/cboettig/nci-frontiers)                                                                                 |  32.1 GB |
| [portolan-mirrors/usda-cdl](https://source.coop/portolan-mirrors/usda-cdl)                                                                           |  31.9 GB |
| [mdsumner/thelist-opendata](https://source.coop/mdsumner/thelist-opendata)                                                                           |  31.0 GB |
| [ganzk/lcms](https://source.coop/ganzk/lcms)                                                                                                         |  28.8 GB |
| [cboettig/blm](https://source.coop/cboettig/blm)                                                                                                     |  28.7 GB |
| [giswqs/depressions](https://source.coop/giswqs/depressions)                                                                                         |  27.6 GB |
| [hdx/cod-ab](https://source.coop/hdx/cod-ab)                                                                                                         |  27.6 GB |
| [ybyra-br/secondary-forest](https://source.coop/ybyra-br/secondary-forest)                                                                           |  26.6 GB |
| [portolan-mirrors/us-census-catalog](https://source.coop/portolan-mirrors/us-census-catalog)                                                         |  25.8 GB |
| [ismip/ismip7-ais-melt-calibration](https://source.coop/ismip/ismip7-ais-melt-calibration)                                                           |  25.2 GB |
| [giswqs/opengeos](https://source.coop/giswqs/opengeos)                                                                                               |  25.2 GB |
| [portolan-mirrors/openlandmap-ecodatacube](https://source.coop/portolan-mirrors/openlandmap-ecodatacube)                                             |  24.7 GB |
| [portolan-mirrors/usgs-3dhp](https://source.coop/portolan-mirrors/usgs-3dhp)                                                                         |  24.2 GB |
| [portolan-mirrors/local-climate-zones](https://source.coop/portolan-mirrors/local-climate-zones)                                                     |  24.0 GB |
| [cboettig/population](https://source.coop/cboettig/population)                                                                                       |  22.8 GB |
| [englacial/ismip7](https://source.coop/englacial/ismip7)                                                                                             |  22.5 GB |
| [cboettig/padus](https://source.coop/cboettig/padus)                                                                                                 |  22.3 GB |
| [cboettig/pad-us-3](https://source.coop/cboettig/pad-us-3)                                                                                           |  21.9 GB |
| [englacial/demogorgn](https://source.coop/englacial/demogorgn)                                                                                       |  21.8 GB |
| [seerai/hifld](https://source.coop/seerai/hifld)                                                                                                     |  21.6 GB |
| [dynamical/asos-parquet](https://source.coop/dynamical/asos-parquet)                                                                                 |  20.5 GB |
| [cboettig/indigenous](https://source.coop/cboettig/indigenous)                                                                                       |  20.4 GB |
| [opengeos/geoai](https://source.coop/opengeos/geoai)                                                                                                 |  19.4 GB |
| [nlebovits/ghsl](https://source.coop/nlebovits/ghsl)                                                                                                 |  19.0 GB |
| [clarkcga/hls-multi-temporal-cloud-gap-imputation](https://source.coop/clarkcga/hls-multi-temporal-cloud-gap-imputation)                             |  18.1 GB |
| [portolan-mirrors/cec-nalcms-land-cover](https://source.coop/portolan-mirrors/cec-nalcms-land-cover)                                                 |  18.0 GB |
| [giswqs/playa](https://source.coop/giswqs/playa)                                                                                                     |  17.8 GB |
| [geovibes/embeddings](https://source.coop/geovibes/embeddings)                                                                                       |  17.5 GB |
| [portolan-mirrors/globathy](https://source.coop/portolan-mirrors/globathy)                                                                           |  17.4 GB |
| [vizzuality/lg-land-carbon-data](https://source.coop/vizzuality/lg-land-carbon-data)                                                                 |  17.2 GB |
| [youssef-harby/exiobase-3](https://source.coop/youssef-harby/exiobase-3)                                                                             |  16.3 GB |
| [smartmaps/amx-2024-04](https://source.coop/smartmaps/amx-2024-04)                                                                                   |  16.2 GB |
| [cboettig/sahara-trees](https://source.coop/cboettig/sahara-trees)                                                                                   |  15.7 GB |
| [portolan-mirrors/global-mangrove-watch](https://source.coop/portolan-mirrors/global-mangrove-watch)                                                 |  15.3 GB |
| [cboettig/social-vulnerability](https://source.coop/cboettig/social-vulnerability)                                                                   |  15.2 GB |
| [cboettig/facts](https://source.coop/cboettig/facts)                                                                                                 |  15.1 GB |
| [nlebovits/microsoft-ml-road-detections](https://source.coop/nlebovits/microsoft-ml-road-detections)                                                 |  14.8 GB |
| [tristangruppwri/mapbiomas](https://source.coop/tristangruppwri/mapbiomas)                                                                           |  14.7 GB |
| [youssef-harby/geoparquet-overviews](https://source.coop/youssef-harby/geoparquet-overviews)                                                         |  14.7 GB |
| [portolan-mirrors/maritime-data-catalog](https://source.coop/portolan-mirrors/maritime-data-catalog)                                                 |  14.4 GB |
| [zluo43/citibike](https://source.coop/zluo43/citibike)                                                                                               |  14.1 GB |
| [ganzk/vodca](https://source.coop/ganzk/vodca)                                                                                                       |  13.4 GB |
| [cboettig/mesic](https://source.coop/cboettig/mesic)                                                                                                 |  12.9 GB |
| [portolan-mirrors/os-opendata](https://source.coop/portolan-mirrors/os-opendata)                                                                     |  12.6 GB |
| [portolan-mirrors/meta-data-for-good](https://source.coop/portolan-mirrors/meta-data-for-good)                                                       |  12.3 GB |
| [cboettig/usgs-wbd](https://source.coop/cboettig/usgs-wbd)                                                                                           |  12.1 GB |
| [opengeos/geolibre](https://source.coop/opengeos/geolibre)                                                                                           |  11.9 GB |
| [planet/agroforestry-individual-tree-detection-india](https://source.coop/planet/agroforestry-individual-tree-detection-india)                       |  11.3 GB |
| [ausantarctic/gebco](https://source.coop/ausantarctic/gebco)                                                                                         |  11.2 GB |
| [planet/philippines-earthquake-2026-06-08](https://source.coop/planet/philippines-earthquake-2026-06-08)                                             |  10.3 GB |
| [cboettig/hazard](https://source.coop/cboettig/hazard)                                                                                               |  10.2 GB |
| [opendataphilly/odp-portolan](https://source.coop/opendataphilly/odp-portolan)                                                                       |  10.1 GB |
| [cboettig/hawaii](https://source.coop/cboettig/hawaii)                                                                                               |  10.1 GB |
| [gishub/parquet](https://source.coop/gishub/parquet)                                                                                                 |   9.7 GB |
| [ismip/ismip7-ais-observations](https://source.coop/ismip/ismip7-ais-observations)                                                                   |   9.5 GB |
| [mdsumner/banksia](https://source.coop/mdsumner/banksia)                                                                                             |   9.5 GB |
| [nthh/grwl-raw](https://source.coop/nthh/grwl-raw)                                                                                                   |   8.7 GB |
| [terrafloww/aef-v1-annual-rasteret](https://source.coop/terrafloww/aef-v1-annual-rasteret)                                                           |   8.6 GB |
| [cboettig/connectivity](https://source.coop/cboettig/connectivity)                                                                                   |   8.5 GB |
| [eco4cast/neon4cast-scores](https://source.coop/eco4cast/neon4cast-scores)                                                                           |   7.7 GB |
| [nlebovits/moldova-geodata](https://source.coop/nlebovits/moldova-geodata)                                                                           |   7.3 GB |
| [clarkcga/multi-temporal-crop-classification](https://source.coop/clarkcga/multi-temporal-crop-classification)                                       |   7.2 GB |
| [portolan-mirrors/arcep-mon-reseau-mobile](https://source.coop/portolan-mirrors/arcep-mon-reseau-mobile)                                             |   6.8 GB |
| [fiboa/japan](https://source.coop/fiboa/japan)                                                                                                       |   6.7 GB |
| [portolan-mirrors/grip4](https://source.coop/portolan-mirrors/grip4)                                                                                 |   6.7 GB |
| [pacificspatial/vegetation-jp](https://source.coop/pacificspatial/vegetation-jp)                                                                     |   6.7 GB |
| [fiboa/france-ec](https://source.coop/fiboa/france-ec)                                                                                               |   6.5 GB |
| [portolan-mirrors/sword](https://source.coop/portolan-mirrors/sword)                                                                                 |   6.1 GB |
| [cboettig/inat](https://source.coop/cboettig/inat)                                                                                                   |   5.8 GB |
| [fish-pace/gobai-o2](https://source.coop/fish-pace/gobai-o2)                                                                                         |   5.6 GB |
| [portolan-mirrors/whosonfirst-catalog](https://source.coop/portolan-mirrors/whosonfirst-catalog)                                                     |   5.6 GB |
| [planet/agroforestry-tree-species-identification-india](https://source.coop/planet/agroforestry-tree-species-identification-india)                   |   5.5 GB |
| [fiboa/us-usda-cropland](https://source.coop/fiboa/us-usda-cropland)                                                                                 |   5.3 GB |
| [rsignell/ncei-estuarine-bathymetry](https://source.coop/rsignell/ncei-estuarine-bathymetry)                                                         |   5.3 GB |
| [fish-pace/globcolour](https://source.coop/fish-pace/globcolour)                                                                                     |   5.2 GB |
| [gishub/pmtiles](https://source.coop/gishub/pmtiles)                                                                                                 |   4.6 GB |
| [alexgleith/gebco-2024](https://source.coop/alexgleith/gebco-2024)                                                                                   |   4.6 GB |
| [portolan-mirrors/noaa-digital-coast-lidar](https://source.coop/portolan-mirrors/noaa-digital-coast-lidar)                                           |   4.6 GB |
| [fish-pace/pace-oci](https://source.coop/fish-pace/pace-oci)                                                                                         |   4.5 GB |
| [nthh/free-flowing-rivers](https://source.coop/nthh/free-flowing-rivers)                                                                             |   4.5 GB |
| [portolan-mirrors/global-streetscapes](https://source.coop/portolan-mirrors/global-streetscapes)                                                     |   4.4 GB |
| [gishub/cog](https://source.coop/gishub/cog)                                                                                                         |   4.3 GB |
| [cboettig/fishbase](https://source.coop/cboettig/fishbase)                                                                                           |   4.3 GB |
| [fiboa/es-cl](https://source.coop/fiboa/es-cl)                                                                                                       |   4.2 GB |
| [cboettig/usfws](https://source.coop/cboettig/usfws)                                                                                                 |   4.2 GB |
| [cboettig/ecoregion](https://source.coop/cboettig/ecoregion)                                                                                         |   4.2 GB |
| [portolan-mirrors/map-accessibility](https://source.coop/portolan-mirrors/map-accessibility)                                                         |   4.1 GB |
| [caires-tudelft/plateau-tokyo-fcb-2](https://source.coop/caires-tudelft/plateau-tokyo-fcb-2)                                                         |   4.1 GB |
| [portolan-mirrors/global-human-modification](https://source.coop/portolan-mirrors/global-human-modification)                                         |   3.9 GB |
| [ausantarctic/ibcso](https://source.coop/ausantarctic/ibcso)                                                                                         |   3.8 GB |
| [portolan-mirrors/global-drought-hazard](https://source.coop/portolan-mirrors/global-drought-hazard)                                                 |   3.6 GB |
| [fused/hex](https://source.coop/fused/hex)                                                                                                           |   3.6 GB |
| [tristangruppwri/cadastral](https://source.coop/tristangruppwri/cadastral)                                                                           |   3.6 GB |
| [clay/clay-model-v0-embeddings](https://source.coop/clay/clay-model-v0-embeddings)                                                                   |   3.6 GB |
| [portolan-mirrors/climate-trace](https://source.coop/portolan-mirrors/climate-trace)                                                                 |   3.6 GB |
| [nlebovits/tylertoo-brazil-demo](https://source.coop/nlebovits/tylertoo-brazil-demo)                                                                 |   3.6 GB |
| [fiboa/at-crop](https://source.coop/fiboa/at-crop)                                                                                                   |   3.4 GB |
| [fiboa/es-cm](https://source.coop/fiboa/es-cm)                                                                                                       |   3.4 GB |
| [dynamical/dwd-icon-eu-forecast-5-day](https://source.coop/dynamical/dwd-icon-eu-forecast-5-day)                                                     |   3.3 GB |
| [portolan-mirrors/iceye-open-data](https://source.coop/portolan-mirrors/iceye-open-data)                                                             |   3.3 GB |
| [jrc-lucas/jrc-lucas-ml](https://source.coop/jrc-lucas/jrc-lucas-ml)                                                                                 |   3.3 GB |
| [fiboa/es-vc](https://source.coop/fiboa/es-vc)                                                                                                       |   3.2 GB |
| [nlebovits/eurosat-ms](https://source.coop/nlebovits/eurosat-ms)                                                                                     |   3.2 GB |
| [englacial/bedmap](https://source.coop/englacial/bedmap)                                                                                             |   3.2 GB |
| [nthh/lakeatlas](https://source.coop/nthh/lakeatlas)                                                                                                 |   3.1 GB |
| [avikertesz/001](https://source.coop/avikertesz/001)                                                                                                 |   3.1 GB |
| [ksa/kenol-section](https://source.coop/ksa/kenol-section)                                                                                           |   3.0 GB |
| [cboettig/bio-oracle](https://source.coop/cboettig/bio-oracle)                                                                                       |   2.9 GB |
| [portolan-mirrors/all-the-places](https://source.coop/portolan-mirrors/all-the-places)                                                               |   2.8 GB |
| [geographyis/wb-gad](https://source.coop/geographyis/wb-gad)                                                                                         |   2.8 GB |
| [cboettig/usgs-sagebrush](https://source.coop/cboettig/usgs-sagebrush)                                                                               |   2.8 GB |
| [cboettig/rivers](https://source.coop/cboettig/rivers)                                                                                               |   2.7 GB |
| [portolan-mirrors/eth-global-canopy-height](https://source.coop/portolan-mirrors/eth-global-canopy-height)                                           |   2.7 GB |
| [portolan-mirrors/pgc-dems](https://source.coop/portolan-mirrors/pgc-dems)                                                                           |   2.7 GB |
| [smartmaps/dem1a](https://source.coop/smartmaps/dem1a)                                                                                               |   2.6 GB |
| [carbonplan/virtual-datasets](https://source.coop/carbonplan/virtual-datasets)                                                                       |   2.6 GB |
| [portolan-mirrors/ogim](https://source.coop/portolan-mirrors/ogim)                                                                                   |   2.6 GB |
| [cboettig/mobi](https://source.coop/cboettig/mobi)                                                                                                   |   2.6 GB |
| [ganzk/ads](https://source.coop/ganzk/ads)                                                                                                           |   2.5 GB |
| [nlebovits/pergamino-ide](https://source.coop/nlebovits/pergamino-ide)                                                                               |   2.4 GB |
| [fiboa/portugal](https://source.coop/fiboa/portugal)                                                                                                 |   2.4 GB |
| [portolan-mirrors/kummu-gdp-pc](https://source.coop/portolan-mirrors/kummu-gdp-pc)                                                                   |   2.4 GB |
| [cboettig/storms](https://source.coop/cboettig/storms)                                                                                               |   2.4 GB |
| [fiboa/es-ar](https://source.coop/fiboa/es-ar)                                                                                                       |   2.4 GB |
| [isaaccorley/210maps](https://source.coop/isaaccorley/210maps)                                                                                       |   2.3 GB |
| [fiboa/es-an](https://source.coop/fiboa/es-an)                                                                                                       |   2.3 GB |
| [ausantarctic/bedmachine](https://source.coop/ausantarctic/bedmachine)                                                                               |   2.3 GB |
| [fiboa/es-ex](https://source.coop/fiboa/es-ex)                                                                                                       |   2.3 GB |
| [portolan-mirrors/open-buildings-temporal](https://source.coop/portolan-mirrors/open-buildings-temporal)                                             |   2.3 GB |
| [scar/distant](https://source.coop/scar/distant)                                                                                                     |   2.2 GB |
| [portolan-mirrors/us-federal-data](https://source.coop/portolan-mirrors/us-federal-data)                                                             |   2.2 GB |
| [cboettig/taxadb](https://source.coop/cboettig/taxadb)                                                                                               |   2.2 GB |
| [fiboa/es-cat](https://source.coop/fiboa/es-cat)                                                                                                     |   2.2 GB |
| [nlebovits/phl-housing-demo](https://source.coop/nlebovits/phl-housing-demo)                                                                         |   2.1 GB |
| [nthh/hydrolakes](https://source.coop/nthh/hydrolakes)                                                                                               |   2.1 GB |
| [smartmaps/mapterhorn-japan-bridge](https://source.coop/smartmaps/mapterhorn-japan-bridge)                                                           |   2.0 GB |
| [portolan-mirrors/nbac-canada](https://source.coop/portolan-mirrors/nbac-canada)                                                                     |   2.0 GB |
| [fiboa/nl-crop](https://source.coop/fiboa/nl-crop)                                                                                                   |   2.0 GB |
| [earthgenome/amazon-mining-watch](https://source.coop/earthgenome/amazon-mining-watch)                                                               |   1.9 GB |
| [fiboa/es-ga](https://source.coop/fiboa/es-ga)                                                                                                       |   1.8 GB |
| [nlebovits/ign-argentina](https://source.coop/nlebovits/ign-argentina)                                                                               |   1.8 GB |
| [alukach/bc-open-data](https://source.coop/alukach/bc-open-data)                                                                                     |   1.8 GB |
| [walkthru-earth/opensensor-space](https://source.coop/walkthru-earth/opensensor-space)                                                               |   1.7 GB |
| [portolan-mirrors/fews-net-ipc](https://source.coop/portolan-mirrors/fews-net-ipc)                                                                   |   1.7 GB |
| [cboettig/gfw](https://source.coop/cboettig/gfw)                                                                                                     |   1.7 GB |
| [cboettig/cpad](https://source.coop/cboettig/cpad)                                                                                                   |   1.6 GB |
| [pangeo/example-tiff](https://source.coop/pangeo/example-tiff)                                                                                       |   1.6 GB |
| [cboettig/epa-water](https://source.coop/cboettig/epa-water)                                                                                         |   1.6 GB |
| [alukach/firesmoke](https://source.coop/alukach/firesmoke)                                                                                           |   1.6 GB |
| [portolan-mirrors/earth-index](https://source.coop/portolan-mirrors/earth-index)                                                                     |   1.5 GB |
| [fiboa/estonia-ec](https://source.coop/fiboa/estonia-ec)                                                                                             |   1.4 GB |
| [cboettig/ca-dac](https://source.coop/cboettig/ca-dac)                                                                                               |   1.4 GB |
| [rodreras/mec-colombia-100k-2024](https://source.coop/rodreras/mec-colombia-100k-2024)                                                               |   1.3 GB |
| [portolan-mirrors/light-every-night](https://source.coop/portolan-mirrors/light-every-night)                                                         |   1.3 GB |
| [cboettig/swap](https://source.coop/cboettig/swap)                                                                                                   |   1.3 GB |
| [nlebovits/tylertoo-benchmarks](https://source.coop/nlebovits/tylertoo-benchmarks)                                                                   |   1.3 GB |
| [boston-university/bu-glance](https://source.coop/boston-university/bu-glance)                                                                       |   1.2 GB |
| [woodwell-climate/rangelands-raster-1](https://source.coop/woodwell-climate/rangelands-raster-1)                                                     |   1.2 GB |
| [portolan-mirrors/gridfinder](https://source.coop/portolan-mirrors/gridfinder)                                                                       |   1.2 GB |
| [portolan-mirrors/gebco](https://source.coop/portolan-mirrors/gebco)                                                                                 |   1.1 GB |
| [earthblox/cciwr](https://source.coop/earthblox/cciwr)                                                                                               |   1.1 GB |
| [tabaqat/riyadh-satellite-pmtiles](https://source.coop/tabaqat/riyadh-satellite-pmtiles)                                                             |   1.1 GB |
| [ordnancesurvey/ngd-boundaries](https://source.coop/ordnancesurvey/ngd-boundaries)                                                                   |   1.0 GB |
| [portolan-mirrors/groundsource](https://source.coop/portolan-mirrors/groundsource)                                                                   | 983.1 MB |
| [tabaqat/riyadh-sentinel-rgb](https://source.coop/tabaqat/riyadh-sentinel-rgb)                                                                       | 964.8 MB |
| [smartmaps/next-ksj](https://source.coop/smartmaps/next-ksj)                                                                                         | 962.3 MB |
| [cboettig/ncp](https://source.coop/cboettig/ncp)                                                                                                     | 954.0 MB |
| [cboettig/justice40](https://source.coop/cboettig/justice40)                                                                                         | 937.8 MB |
| [youssef-harby/weather-station-realtime-parquet](https://source.coop/youssef-harby/weather-station-realtime-parquet)                                 | 925.8 MB |
| [fiboa/ec-lv](https://source.coop/fiboa/ec-lv)                                                                                                       | 864.9 MB |
| [portolan-mirrors/gm-seus-solar](https://source.coop/portolan-mirrors/gm-seus-solar)                                                                 | 840.4 MB |
| [fiboa/austria](https://source.coop/fiboa/austria)                                                                                                   | 831.3 MB |
| [tabaqat/geocoding-cng](https://source.coop/tabaqat/geocoding-cng)                                                                                   | 820.0 MB |
| [fiboa/ireland](https://source.coop/fiboa/ireland)                                                                                                   | 805.5 MB |
| [smartmaps/h3ys-worldpop](https://source.coop/smartmaps/h3ys-worldpop)                                                                               | 777.5 MB |
| [portolan-mirrors/global-airports-catalog](https://source.coop/portolan-mirrors/global-airports-catalog)                                             | 762.9 MB |
| [fiboa/be-vlg](https://source.coop/fiboa/be-vlg)                                                                                                     | 719.2 MB |
| [planet/esri-tutorial-data](https://source.coop/planet/esri-tutorial-data)                                                                           | 716.6 MB |
| [isaaccorley/956maps](https://source.coop/isaaccorley/956maps)                                                                                       | 714.2 MB |
| [portolan-mirrors/wri-aqueduct-4](https://source.coop/portolan-mirrors/wri-aqueduct-4)                                                               | 704.5 MB |
| [smartmaps/dem10a](https://source.coop/smartmaps/dem10a)                                                                                             | 698.5 MB |
| [gishub/mbtiles](https://source.coop/gishub/mbtiles)                                                                                                 | 694.6 MB |
| [smartmaps/mobility-gtfs-pmtiles](https://source.coop/smartmaps/mobility-gtfs-pmtiles)                                                               | 685.2 MB |
| [fiboa/latvia](https://source.coop/fiboa/latvia)                                                                                                     | 684.4 MB |
| [fiboa/nl-ref](https://source.coop/fiboa/nl-ref)                                                                                                     | 676.2 MB |
| [englacial/ice-sheet-temperature](https://source.coop/englacial/ice-sheet-temperature)                                                               | 676.1 MB |
| [portolan-mirrors/global-energy-monitor-catalog](https://source.coop/portolan-mirrors/global-energy-monitor-catalog)                                 | 667.8 MB |
| [nlebovits/censo-argentino](https://source.coop/nlebovits/censo-argentino)                                                                           | 649.4 MB |
| [cboettig/us-boundaries](https://source.coop/cboettig/us-boundaries)                                                                                 | 644.7 MB |
| [tge-labs/admin-boundaries](https://source.coop/tge-labs/admin-boundaries)                                                                           | 622.0 MB |
| [portolan-mirrors/us-ntad](https://source.coop/portolan-mirrors/us-ntad)                                                                             | 617.7 MB |
| [fiboa/es-pm](https://source.coop/fiboa/es-pm)                                                                                                       | 612.0 MB |
| [portolan-mirrors/satellogic-earthview](https://source.coop/portolan-mirrors/satellogic-earthview)                                                   | 594.8 MB |
| [fiboa/denmark](https://source.coop/fiboa/denmark)                                                                                                   | 570.1 MB |
| [smartmaps/opencellid](https://source.coop/smartmaps/opencellid)                                                                                     | 559.6 MB |
| [fiboa/finland](https://source.coop/fiboa/finland)                                                                                                   | 558.1 MB |
| [portolan-mirrors/osm-layercake](https://source.coop/portolan-mirrors/osm-layercake)                                                                 | 555.8 MB |
| [portolan-mirrors/us-drought-monitor](https://source.coop/portolan-mirrors/us-drought-monitor)                                                       | 551.8 MB |
| [fiboa/es-cb](https://source.coop/fiboa/es-cb)                                                                                                       | 551.1 MB |
| [major-tom/index](https://source.coop/major-tom/index)                                                                                               | 548.8 MB |
| [cboettig/trails](https://source.coop/cboettig/trails)                                                                                               | 541.5 MB |
| [portolan-mirrors/thuenen-theo](https://source.coop/portolan-mirrors/thuenen-theo)                                                                   | 517.7 MB |
| [nlebovits/gaul-l2-admin](https://source.coop/nlebovits/gaul-l2-admin)                                                                               | 509.1 MB |
| [cboettig/parks](https://source.coop/cboettig/parks)                                                                                                 | 504.4 MB |
| [portolan-mirrors/usgs-comcat](https://source.coop/portolan-mirrors/usgs-comcat)                                                                     | 503.8 MB |
| [fiboa/sweden](https://source.coop/fiboa/sweden)                                                                                                     | 502.7 MB |
| [portolan-mirrors/geoboundaries-catalog](https://source.coop/portolan-mirrors/geoboundaries-catalog)                                                 | 495.4 MB |
| [cboettig/wgfd](https://source.coop/cboettig/wgfd)                                                                                                   | 482.3 MB |
| [fiboa/croatia](https://source.coop/fiboa/croatia)                                                                                                   | 481.2 MB |
| [fiboa/slovakia](https://source.coop/fiboa/slovakia)                                                                                                 | 468.2 MB |
| [fiboa/czech](https://source.coop/fiboa/czech)                                                                                                       | 458.2 MB |
| [cecil/forest-carbon-boundaries](https://source.coop/cecil/forest-carbon-boundaries)                                                                 | 453.5 MB |
| [fiboa/switzerland](https://source.coop/fiboa/switzerland)                                                                                           | 445.3 MB |
| [portolan-mirrors/faa-nasr](https://source.coop/portolan-mirrors/faa-nasr)                                                                           | 442.9 MB |
| [cboettig/usgs-ungulate-migration](https://source.coop/cboettig/usgs-ungulate-migration)                                                             | 442.7 MB |
| [portolan-mirrors/mapterhorn](https://source.coop/portolan-mirrors/mapterhorn)                                                                       | 402.2 MB |
| [ausantarctic/bedmap](https://source.coop/ausantarctic/bedmap)                                                                                       | 400.0 MB |
| [fiboa/slovenia-ec](https://source.coop/fiboa/slovenia-ec)                                                                                           | 393.3 MB |
| [fiboa/es-md](https://source.coop/fiboa/es-md)                                                                                                       | 356.3 MB |
| [fiboa/slovenia](https://source.coop/fiboa/slovenia)                                                                                                 | 354.6 MB |
| [earthgenome/storm-events-db](https://source.coop/earthgenome/storm-events-db)                                                                       | 336.6 MB |
| [portolan-mirrors/io-lulc-annual](https://source.coop/portolan-mirrors/io-lulc-annual)                                                               | 335.5 MB |
| [portolan-mirrors/chelsa](https://source.coop/portolan-mirrors/chelsa)                                                                               | 325.4 MB |
| [addresscloud/epc](https://source.coop/addresscloud/epc)                                                                                             | 302.5 MB |
| [hackl/euroflood-index](https://source.coop/hackl/euroflood-index)                                                                                   | 300.6 MB |
| [cboettig/cdfw](https://source.coop/cboettig/cdfw)                                                                                                   | 295.2 MB |
| [fiboa/es-nc](https://source.coop/fiboa/es-nc)                                                                                                       | 293.8 MB |
| [fiboa/de-nrw](https://source.coop/fiboa/de-nrw)                                                                                                     | 273.9 MB |
| [opengeos/data](https://source.coop/opengeos/data)                                                                                                   | 268.8 MB |
| [tabaqat/roads-overture-pmtiles](https://source.coop/tabaqat/roads-overture-pmtiles)                                                                 | 268.6 MB |
| [portolan-mirrors/osint-catalog](https://source.coop/portolan-mirrors/osint-catalog)                                                                 | 266.2 MB |
| [fiboa/de-nds](https://source.coop/fiboa/de-nds)                                                                                                     | 252.2 MB |
| [portolan-mirrors/resolve-ecoregions-2017](https://source.coop/portolan-mirrors/resolve-ecoregions-2017)                                             | 241.1 MB |
| [smartmaps/nagasaki-mago](https://source.coop/smartmaps/nagasaki-mago)                                                                               | 220.7 MB |
| [fiboa/es-pv](https://source.coop/fiboa/es-pv)                                                                                                       | 203.7 MB |
| [portolan-mirrors/ibtracs](https://source.coop/portolan-mirrors/ibtracs)                                                                             | 203.6 MB |
| [mdsumner/tas-transport-web](https://source.coop/mdsumner/tas-transport-web)                                                                         | 203.5 MB |
| [fiboa/us-ca-scm](https://source.coop/fiboa/us-ca-scm)                                                                                               | 201.6 MB |
| [cboettig/calenviroscreen](https://source.coop/cboettig/calenviroscreen)                                                                             | 194.2 MB |
| [cboettig/usgs](https://source.coop/cboettig/usgs)                                                                                                   | 193.1 MB |
| [cboettig/caladapt](https://source.coop/cboettig/caladapt)                                                                                           | 193.0 MB |
| [portolan-mirrors/amsterdam-transit](https://source.coop/portolan-mirrors/amsterdam-transit)                                                         | 185.0 MB |
| [nthh/snotel](https://source.coop/nthh/snotel)                                                                                                       | 183.4 MB |
| [ocean-icechunks/hycom](https://source.coop/ocean-icechunks/hycom)                                                                                   | 180.1 MB |
| [fiboa/de-th](https://source.coop/fiboa/de-th)                                                                                                       | 179.7 MB |
| [fiboa/es-cn](https://source.coop/fiboa/es-cn)                                                                                                       | 179.6 MB |
| [portolan-mirrors/sandy-utah-catalog](https://source.coop/portolan-mirrors/sandy-utah-catalog)                                                       | 173.6 MB |
| [krishnaglodha/ksrsac-gis](https://source.coop/krishnaglodha/ksrsac-gis)                                                                             | 160.2 MB |
| [smartmaps/toshik](https://source.coop/smartmaps/toshik)                                                                                             | 159.9 MB |
| [earthgenome/open-ground](https://source.coop/earthgenome/open-ground)                                                                               | 154.9 MB |
| [fiboa/de-mv](https://source.coop/fiboa/de-mv)                                                                                                       | 150.8 MB |
| [cboettig/cgs](https://source.coop/cboettig/cgs)                                                                                                     | 137.0 MB |
| [smartmaps/uppsala-conflict](https://source.coop/smartmaps/uppsala-conflict)                                                                         | 136.2 MB |
| [fiboa/de-sax](https://source.coop/fiboa/de-sax)                                                                                                     | 127.2 MB |
| [fiboa/be-wa](https://source.coop/fiboa/be-wa)                                                                                                       | 126.2 MB |
| [portolan-mirrors/nex-gddp-cmip6](https://source.coop/portolan-mirrors/nex-gddp-cmip6)                                                               | 123.5 MB |
| [caires-tudelft/tokyo-13999-fcb](https://source.coop/caires-tudelft/tokyo-13999-fcb)                                                                 | 122.2 MB |
| [portolan-mirrors/noaa-ghcn-daily](https://source.coop/portolan-mirrors/noaa-ghcn-daily)                                                             | 109.8 MB |
| [fiboa/lacunalabels](https://source.coop/fiboa/lacunalabels)                                                                                         | 109.6 MB |
| [portolan-mirrors/global-mining-polygons](https://source.coop/portolan-mirrors/global-mining-polygons)                                               | 105.5 MB |
| [fiboa/de-bb](https://source.coop/fiboa/de-bb)                                                                                                       | 102.8 MB |
| [streambatch/worldcereal](https://source.coop/streambatch/worldcereal)                                                                               | 100.0 MB |
| [kerner-lab/fields-of-the-world-spain](https://source.coop/kerner-lab/fields-of-the-world-spain)                                                     |  93.1 MB |
| [joshmoore/idr-ome-ngff-samples](https://source.coop/joshmoore/idr-ome-ngff-samples)                                                                 |  92.3 MB |
| [fiboa/de-sh](https://source.coop/fiboa/de-sh)                                                                                                       |  87.6 MB |
| [cholmes/admin-boundaries](https://source.coop/cholmes/admin-boundaries)                                                                             |  77.2 MB |
| [portolan-mirrors/east-hampton-catalog](https://source.coop/portolan-mirrors/east-hampton-catalog)                                                   |  75.7 MB |
| [pangeo/geozarr-examples](https://source.coop/pangeo/geozarr-examples)                                                                               |  75.7 MB |
| [cboettig/habitat-corridors](https://source.coop/cboettig/habitat-corridors)                                                                         |  69.4 MB |
| [kerner-lab/fields-of-the-world-latvia](https://source.coop/kerner-lab/fields-of-the-world-latvia)                                                   |  57.6 MB |
| [rcejudo/000002](https://source.coop/rcejudo/000002)                                                                                                 |  54.3 MB |
| [fiboa/ai4sf](https://source.coop/fiboa/ai4sf)                                                                                                       |  53.3 MB |
| [portolan-mirrors/gem-active-faults](https://source.coop/portolan-mirrors/gem-active-faults)                                                         |  48.8 MB |
| [fiboa/de-sl](https://source.coop/fiboa/de-sl)                                                                                                       |  47.5 MB |
| [tabaqat/gdelt-sa](https://source.coop/tabaqat/gdelt-sa)                                                                                             |  47.0 MB |
| [kerner-lab/fields-of-the-world-estonia](https://source.coop/kerner-lab/fields-of-the-world-estonia)                                                 |  46.6 MB |
| [portolan-mirrors/portolan-spec-examples](https://source.coop/portolan-mirrors/portolan-spec-examples)                                               |  43.9 MB |
| [kerner-lab/fields-of-the-world-austria](https://source.coop/kerner-lab/fields-of-the-world-austria)                                                 |  43.9 MB |
| [catalystcoop/pudl](https://source.coop/catalystcoop/pudl)                                                                                           |  42.1 MB |
| [kerner-lab/fields-of-the-world-croatia](https://source.coop/kerner-lab/fields-of-the-world-croatia)                                                 |  41.7 MB |
| [alukach/el-nino-snowfall](https://source.coop/alukach/el-nino-snowfall)                                                                             |  41.0 MB |
| [portolan/portolan-pipeline](https://source.coop/portolan/portolan-pipeline)                                                                         |  39.5 MB |
| [fiboa/luxembourg](https://source.coop/fiboa/luxembourg)                                                                                             |  39.3 MB |
| [ftw/ai4sf-ml](https://source.coop/ftw/ai4sf-ml)                                                                                                     |  35.5 MB |
| [cboettig/pesticides](https://source.coop/cboettig/pesticides)                                                                                       |  34.4 MB |
| [portolan-mirrors/ssa-health-facilities](https://source.coop/portolan-mirrors/ssa-health-facilities)                                                 |  32.1 MB |
| [ocean-icechunks/noaa-ohc](https://source.coop/ocean-icechunks/noaa-ohc)                                                                             |  28.6 MB |
| [cboettig/mappinginequality](https://source.coop/cboettig/mappinginequality)                                                                         |  28.2 MB |
| [portolan-mirrors/wb-extreme-heat](https://source.coop/portolan-mirrors/wb-extreme-heat)                                                             |  26.9 MB |
| [kerner-lab/fields-of-the-world-slovakia](https://source.coop/kerner-lab/fields-of-the-world-slovakia)                                               |  26.4 MB |
| [cboettig/utah](https://source.coop/cboettig/utah)                                                                                                   |  26.4 MB |
| [kerner-lab/fields-of-the-world-lithuania](https://source.coop/kerner-lab/fields-of-the-world-lithuania)                                             |  26.2 MB |
| [alliance-bioversity-international-ciat/sample-earth-2026-co-gh](https://source.coop/alliance-bioversity-international-ciat/sample-earth-2026-co-gh) |  24.6 MB |
| [kerner-lab/fields-of-the-world-finland](https://source.coop/kerner-lab/fields-of-the-world-finland)                                                 |  24.5 MB |
| [kerner-lab/fields-of-the-world-sweden](https://source.coop/kerner-lab/fields-of-the-world-sweden)                                                   |  23.8 MB |
| [nlebovits/philly-zoning](https://source.coop/nlebovits/philly-zoning)                                                                               |  23.7 MB |
| [fiboa/newzealand](https://source.coop/fiboa/newzealand)                                                                                             |  23.4 MB |
| [geovibes/geometries](https://source.coop/geovibes/geometries)                                                                                       |  22.1 MB |
| [ftw/trazo-fiboa](https://source.coop/ftw/trazo-fiboa)                                                                                               |  22.1 MB |
| [portolan-mirrors/ncei-hazards](https://source.coop/portolan-mirrors/ncei-hazards)                                                                   |  22.1 MB |
| [kerner-lab/fields-of-the-world-netherlands](https://source.coop/kerner-lab/fields-of-the-world-netherlands)                                         |  21.7 MB |
| [mmidzik/goes-fdc](https://source.coop/mmidzik/goes-fdc)                                                                                             |  21.2 MB |
| [kerner-lab/fieldscapes-denmark](https://source.coop/kerner-lab/fieldscapes-denmark)                                                                 |  19.9 MB |
| [kerner-lab/fields-of-the-world-denmark](https://source.coop/kerner-lab/fields-of-the-world-denmark)                                                 |  19.9 MB |
| [kerner-lab/fields-of-the-world-cambodia](https://source.coop/kerner-lab/fields-of-the-world-cambodia)                                               |  19.3 MB |
| [kerner-lab/fields-of-the-world-france](https://source.coop/kerner-lab/fields-of-the-world-france)                                                   |  18.8 MB |
| [cboettig/conservation-policy](https://source.coop/cboettig/conservation-policy)                                                                     |  18.3 MB |
| [kerner-lab/fields-of-the-world-belgium](https://source.coop/kerner-lab/fields-of-the-world-belgium)                                                 |  17.7 MB |
| [ecovoice/canada-energy-supply-and-demand](https://source.coop/ecovoice/canada-energy-supply-and-demand)                                             |  17.1 MB |
| [kerner-lab/fields-of-the-world-luxembourg](https://source.coop/kerner-lab/fields-of-the-world-luxembourg)                                           |  16.2 MB |
| [kerner-lab/fields-of-the-world-slovenia](https://source.coop/kerner-lab/fields-of-the-world-slovenia)                                               |  15.1 MB |
| [cassiebuhler/30x30-state-policy](https://source.coop/cassiebuhler/30x30-state-policy)                                                               |  15.0 MB |
| [tristangruppwri/soft-commodity-infrastructure](https://source.coop/tristangruppwri/soft-commodity-infrastructure)                                   |  13.9 MB |
| [portolan-mirrors/worldriskindex](https://source.coop/portolan-mirrors/worldriskindex)                                                               |  11.5 MB |
| [portolan-mirrors/clay-embeddings](https://source.coop/portolan-mirrors/clay-embeddings)                                                             |  10.8 MB |
| [kerner-lab/fields-of-the-world-vietnam](https://source.coop/kerner-lab/fields-of-the-world-vietnam)                                                 |  10.5 MB |
| [nthh/river-plastic-inputs](https://source.coop/nthh/river-plastic-inputs)                                                                           |  10.3 MB |
| [cboettig/datacenters](https://source.coop/cboettig/datacenters)                                                                                     |  10.1 MB |
| [englacial/xopr](https://source.coop/englacial/xopr)                                                                                                 |   8.5 MB |
| [portolan-mirrors/era5](https://source.coop/portolan-mirrors/era5)                                                                                   |   8.4 MB |
| [portolan-mirrors/icmm-global-mining](https://source.coop/portolan-mirrors/icmm-global-mining)                                                       |   8.1 MB |
| [ftw/india-10k-ml](https://source.coop/ftw/india-10k-ml)                                                                                             |   8.0 MB |
| [kerner-lab/fields-of-the-world-india](https://source.coop/kerner-lab/fields-of-the-world-india)                                                     |   7.8 MB |
| [avikertesz/004](https://source.coop/avikertesz/004)                                                                                                 |   7.7 MB |
| [cholmes/trimet](https://source.coop/cholmes/trimet)                                                                                                 |   7.3 MB |
| [ftw/germany-fusion-ml](https://source.coop/ftw/germany-fusion-ml)                                                                                   |   6.5 MB |
| [ecovoice/canada-solar-maps](https://source.coop/ecovoice/canada-solar-maps)                                                                         |   6.2 MB |
| [portolan-mirrors/glw4](https://source.coop/portolan-mirrors/glw4)                                                                                   |   6.1 MB |
| [kerner-lab/fields-of-the-world-germany](https://source.coop/kerner-lab/fields-of-the-world-germany)                                                 |   6.0 MB |
| [avikertesz/003](https://source.coop/avikertesz/003)                                                                                                 |   5.6 MB |
| [maxar/maxar-opendata](https://source.coop/maxar/maxar-opendata)                                                                                     |   5.0 MB |
| [tabaqat/riyadh-places](https://source.coop/tabaqat/riyadh-places)                                                                                   |   4.7 MB |
| [cholmes/nyc-taxi-zones](https://source.coop/cholmes/nyc-taxi-zones)                                                                                 |   3.5 MB |
| [kerner-lab/fields-of-the-world-portugal](https://source.coop/kerner-lab/fields-of-the-world-portugal)                                               |   3.0 MB |
| [sarahgamal/overture-places-riyadh](https://source.coop/sarahgamal/overture-places-riyadh)                                                           |   2.8 MB |
| [ftw/south-africa-fusion-ml](https://source.coop/ftw/south-africa-fusion-ml)                                                                         |   2.2 MB |
| [kerner-lab/fields-of-the-world-southafrica](https://source.coop/kerner-lab/fields-of-the-world-southafrica)                                         |   2.0 MB |
| [kerner-lab/fields-of-the-world-corsica](https://source.coop/kerner-lab/fields-of-the-world-corsica)                                                 |   2.0 MB |
| [ecovoice/canada-natural-gas-imports-exports](https://source.coop/ecovoice/canada-natural-gas-imports-exports)                                       |   2.0 MB |
| [geovibes/geovibes-datasets](https://source.coop/geovibes/geovibes-datasets)                                                                         |   1.8 MB |
| [fish-pace/coastwatch](https://source.coop/fish-pace/coastwatch)                                                                                     |   1.6 MB |
| [kerner-lab/fields-of-the-world-brazil](https://source.coop/kerner-lab/fields-of-the-world-brazil)                                                   |   1.6 MB |
| [portolan-mirrors/wb-fwi](https://source.coop/portolan-mirrors/wb-fwi)                                                                               |   1.2 MB |
| [source/metadata-catalog](https://source.coop/source/metadata-catalog)                                                                               |   1.1 MB |
| [000123/000001](https://source.coop/000123/000001)                                                                                                   | 773.3 KB |
| [ftw/ftw-inference-input](https://source.coop/ftw/ftw-inference-input)                                                                               | 342.9 KB |
| [portolan-mirrors/agea-it-aerial-ortho](https://source.coop/portolan-mirrors/agea-it-aerial-ortho)                                                   | 243.3 KB |
| [ftw/rwanda-ml](https://source.coop/ftw/rwanda-ml)                                                                                                   | 158.0 KB |
| [kerner-lab/fields-of-the-world-rwanda](https://source.coop/kerner-lab/fields-of-the-world-rwanda)                                                   | 140.4 KB |
| [kerner-lab/fields-of-the-world-kenya](https://source.coop/kerner-lab/fields-of-the-world-kenya)                                                     |  92.5 KB |

</details>

### BACKLOG

<details><summary>in s3, not yet seeded — 6 datasets (370.0 TB)</summary>

| repo                                                                                                                                       |    bytes |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------: |
| [tge-labs/ftw-global-data](https://source.coop/tge-labs/ftw-global-data)                                                                   | 369.0 TB |
| [google-research-open-buildings/fgb-s2](https://source.coop/google-research-open-buildings/fgb-s2)                                         | 487.0 GB |
| [google-research-open-buildings/v2](https://source.coop/google-research-open-buildings/v2)                                                 | 240.6 GB |
| [google-research-open-buildings/geoparquet-by-country](https://source.coop/google-research-open-buildings/geoparquet-by-country)           | 161.1 GB |
| [google-research-open-buildings/geoparquet-s2-more-columns](https://source.coop/google-research-open-buildings/geoparquet-s2-more-columns) | 150.2 GB |
| [major-tom/Core-S2L1C](https://source.coop/major-tom/Core-S2L1C)                                                                           |    3.0 B |

</details>

<details><summary>not-yet-cataloged — 12 datasets (9.9 TB)</summary>

| repo                                                                                                               |    bytes |
| ------------------------------------------------------------------------------------------------------------------ | -------: |
| [opera-sep/opera-disp-s1-icechunk](https://source.coop/opera-sep/opera-disp-s1-icechunk)                           |   4.0 TB |
| [radiant-nau/afld](https://source.coop/radiant-nau/afld)                                                           |   3.3 TB |
| [portolan-mirrors/copernicus-dem](https://source.coop/portolan-mirrors/copernicus-dem)                             |   1.3 TB |
| [portolan-mirrors/planet-tanager-core-imagery](https://source.coop/portolan-mirrors/planet-tanager-core-imagery)   | 578.1 GB |
| [portolan-mirrors/esa-worldcover](https://source.coop/portolan-mirrors/esa-worldcover)                             | 247.9 GB |
| [epoch/hansen-global-forest-change](https://source.coop/epoch/hansen-global-forest-change)                         | 154.5 GB |
| [opengeos/wetland-atlas](https://source.coop/opengeos/wetland-atlas)                                               | 143.8 GB |
| [portolan-mirrors/dlr-wsf](https://source.coop/portolan-mirrors/dlr-wsf)                                           |  62.1 GB |
| [portolan-mirrors/copernicus-ems-rapid-mapping](https://source.coop/portolan-mirrors/copernicus-ems-rapid-mapping) |  15.9 GB |
| [portolan-mirrors/nsidc-sea-ice](https://source.coop/portolan-mirrors/nsidc-sea-ice)                               |  15.8 GB |
| [portolan-mirrors/planet-open-samples](https://source.coop/portolan-mirrors/planet-open-samples)                   |  12.8 GB |
| [portolan-mirrors/worldpop](https://source.coop/portolan-mirrors/worldpop)                                         |   5.9 GB |

</details>

<details><summary>no_probe .hdf — 1 dataset (71.4 MB)</summary>

| repo                                                           |   bytes |
| -------------------------------------------------------------- | ------: |
| [pangeo/example-hdf4](https://source.coop/pangeo/example-hdf4) | 71.4 MB |

</details>

### SKIPPED

<details><summary>unlisted — 215 datasets (6.4 PB)</summary>

| repo                                                                                                                                     |    bytes |
| ---------------------------------------------------------------------------------------------------------------------------------------- | -------: |
| [tessera/tessera](https://source.coop/tessera/tessera)                                                                                   |   3.1 PB |
| [olmoearth/olmoearth-v1-3-embeddings](https://source.coop/olmoearth/olmoearth-v1-3-embeddings)                                           |   1.5 PB |
| [tge-labs/sentinel-2-quarterly-cloudless-mosaics](https://source.coop/tge-labs/sentinel-2-quarterly-cloudless-mosaics)                   | 643.9 TB |
| [bkr/haziel](https://source.coop/bkr/haziel)                                                                                             | 180.6 TB |
| [e4drr-project/forecasts](https://source.coop/e4drr-project/forecasts)                                                                   | 159.4 TB |
| [dynamical/eccc-hrdps-grib](https://source.coop/dynamical/eccc-hrdps-grib)                                                               | 135.0 TB |
| [fused/era5-hex](https://source.coop/fused/era5-hex)                                                                                     | 128.4 TB |
| [govscape/eota-derivative-data](https://source.coop/govscape/eota-derivative-data)                                                       | 101.0 TB |
| [mvrl/amos-v1](https://source.coop/mvrl/amos-v1)                                                                                         |  69.6 TB |
| [firststreet/aef-zarr](https://source.coop/firststreet/aef-zarr)                                                                         |  54.7 TB |
| [mvrl/amos](https://source.coop/mvrl/amos)                                                                                               |  53.5 TB |
| [ftw/global-data-2e](https://source.coop/ftw/global-data-2e)                                                                             |  50.8 TB |
| [bkr/obs](https://source.coop/bkr/obs)                                                                                                   |  45.7 TB |
| [carbonplan/srm-downscaling](https://source.coop/carbonplan/srm-downscaling)                                                             |  15.5 TB |
| [epoch/echosat](https://source.coop/epoch/echosat)                                                                                       |  14.4 TB |
| [epoch/forest-typology-2020](https://source.coop/epoch/forest-typology-2020)                                                             |  13.1 TB |
| [govscape/eota-ocr](https://source.coop/govscape/eota-ocr)                                                                               |  12.8 TB |
| [nthh/naip](https://source.coop/nthh/naip)                                                                                               |  12.6 TB |
| [govscape/eota-tabular-archive](https://source.coop/govscape/eota-tabular-archive)                                                       |   8.5 TB |
| [clay/clay-v1-5-naip](https://source.coop/clay/clay-v1-5-naip)                                                                           |   6.8 TB |
| [quadrature-earth/western-us-mosaics](https://source.coop/quadrature-earth/western-us-mosaics)                                           |   5.6 TB |
| [clay/clay-v1-5-sentinel2](https://source.coop/clay/clay-v1-5-sentinel2)                                                                 |   3.2 TB |
| [zarr/landcovernet-zarr](https://source.coop/zarr/landcovernet-zarr)                                                                     |   2.1 TB |
| [harvard-lil/federal-github](https://source.coop/harvard-lil/federal-github)                                                             |   1.6 TB |
| [mvrl/ftw-inference-gfm](https://source.coop/mvrl/ftw-inference-gfm)                                                                     |   1.5 TB |
| [tge-labs/spheer-mosaic](https://source.coop/tge-labs/spheer-mosaic)                                                                     |   1.5 TB |
| [ftw/global-field-boundaries](https://source.coop/ftw/global-field-boundaries)                                                           |   1.1 TB |
| [earthgenome/s2-embeddings](https://source.coop/earthgenome/s2-embeddings)                                                               | 999.7 GB |
| [harvard-lil/smithsonian-transcription-center](https://source.coop/harvard-lil/smithsonian-transcription-center)                         | 853.9 GB |
| [vida/merged-google-microsoft-open-buildings](https://source.coop/vida/merged-google-microsoft-open-buildings)                           | 843.8 GB |
| [ismip/ismip7-uaf-pism](https://source.coop/ismip/ismip7-uaf-pism)                                                                       | 790.7 GB |
| [uos-shiver/antarctica](https://source.coop/uos-shiver/antarctica)                                                                       | 700.1 GB |
| [uos-shiver/greenland](https://source.coop/uos-shiver/greenland)                                                                         | 659.4 GB |
| [mvrl/lost](https://source.coop/mvrl/lost)                                                                                               | 638.8 GB |
| [pffs/checkpointsv1](https://source.coop/pffs/checkpointsv1)                                                                             | 510.1 GB |
| [geovibes/aeromancy](https://source.coop/geovibes/aeromancy)                                                                             | 505.5 GB |
| [opengeohub/ogh-ghlc10](https://source.coop/opengeohub/ogh-ghlc10)                                                                       | 425.9 GB |
| [diegovd/geo-data-test](https://source.coop/diegovd/geo-data-test)                                                                       | 385.5 GB |
| [e4drr-project/observations](https://source.coop/e4drr-project/observations)                                                             | 376.5 GB |
| [dynamical/noaa-gfs-analysis-hourly](https://source.coop/dynamical/noaa-gfs-analysis-hourly)                                             | 342.3 GB |
| [vizzuality/biodiversity-intactness-100m-v1-1](https://source.coop/vizzuality/biodiversity-intactness-100m-v1-1)                         | 316.4 GB |
| [mlcommons/unsupservised-peoples-speech](https://source.coop/mlcommons/unsupservised-peoples-speech)                                     | 258.3 GB |
| [auspatious/lulc-sids](https://source.coop/auspatious/lulc-sids)                                                                         | 230.2 GB |
| [harvard-lil/epa-archive](https://source.coop/harvard-lil/epa-archive)                                                                   | 228.1 GB |
| [harvard-lil/nih](https://source.coop/harvard-lil/nih)                                                                                   | 220.5 GB |
| [tge-labs/mind](https://source.coop/tge-labs/mind)                                                                                       | 161.9 GB |
| [jakenotjay/rsxccd-benchmark](https://source.coop/jakenotjay/rsxccd-benchmark)                                                           | 160.6 GB |
| [luddaludwig/boreal-fire-carbon](https://source.coop/luddaludwig/boreal-fire-carbon)                                                     | 153.7 GB |
| [isaaccorley/ftw-scratchpad](https://source.coop/isaaccorley/ftw-scratchpad)                                                             | 153.5 GB |
| [epoch/jrc-tmf](https://source.coop/epoch/jrc-tmf)                                                                                       | 126.0 GB |
| [giswqs/building-height](https://source.coop/giswqs/building-height)                                                                     | 115.8 GB |
| [fused/gridmet-hex](https://source.coop/fused/gridmet-hex)                                                                               | 114.3 GB |
| [portolan-mirrors/sentinel-2-catalog](https://source.coop/portolan-mirrors/sentinel-2-catalog)                                           | 106.3 GB |
| [cboettig/us-rivers](https://source.coop/cboettig/us-rivers)                                                                             |  99.3 GB |
| [opengeos/us-buildings](https://source.coop/opengeos/us-buildings)                                                                       |  87.8 GB |
| [wri-data-lab/trazofields](https://source.coop/wri-data-lab/trazofields)                                                                 |  59.1 GB |
| [kerner-lab/fields-of-the-world-archive](https://source.coop/kerner-lab/fields-of-the-world-archive)                                     |  56.8 GB |
| [giswqs/biomass](https://source.coop/giswqs/biomass)                                                                                     |  47.0 GB |
| [clay/california-naip-clay-v1](https://source.coop/clay/california-naip-clay-v1)                                                         |  46.8 GB |
| [developmentseed/stac-geoparquet](https://source.coop/developmentseed/stac-geoparquet)                                                   |  42.1 GB |
| [ftw/ftw-inference-output](https://source.coop/ftw/ftw-inference-output)                                                                 |  40.8 GB |
| [fused/gridmet-tiff](https://source.coop/fused/gridmet-tiff)                                                                             |  37.5 GB |
| [fused/usda-cdl](https://source.coop/fused/usda-cdl)                                                                                     |  34.6 GB |
| [ausantarctic/ausantarctic-scratch](https://source.coop/ausantarctic/ausantarctic-scratch)                                               |  32.7 GB |
| [geospatialml/fmow](https://source.coop/geospatialml/fmow)                                                                               |  30.1 GB |
| [tristangruppwri/trazofields](https://source.coop/tristangruppwri/trazofields)                                                           |  29.2 GB |
| [ondata/cadastral-italy-geospatial-data](https://source.coop/ondata/cadastral-italy-geospatial-data)                                     |  28.8 GB |
| [henryspatialanalysis/census-viewer](https://source.coop/henryspatialanalysis/census-viewer)                                             |  26.4 GB |
| [nthh/landsat-composites](https://source.coop/nthh/landsat-composites)                                                                   |  23.7 GB |
| [cholmes/fiboa-scratch](https://source.coop/cholmes/fiboa-scratch)                                                                       |  21.7 GB |
| [khvzix/delineate-anything-fields](https://source.coop/khvzix/delineate-anything-fields)                                                 |  21.7 GB |
| [fiboa/mgrs](https://source.coop/fiboa/mgrs)                                                                                             |  21.1 GB |
| [amitbajaj/testrepo401](https://source.coop/amitbajaj/testrepo401)                                                                       |  21.0 GB |
| [berkeley-dse/mrcl](https://source.coop/berkeley-dse/mrcl)                                                                               |  20.2 GB |
| [vida/dre-atlas](https://source.coop/vida/dre-atlas)                                                                                     |  19.5 GB |
| [epoch/global-natural-planted-forests](https://source.coop/epoch/global-natural-planted-forests)                                         |  18.3 GB |
| [the-nature-conservancy/kc-west-2021-lidar-test](https://source.coop/the-nature-conservancy/kc-west-2021-lidar-test)                     |  17.3 GB |
| [cholmes/nhd](https://source.coop/cholmes/nhd)                                                                                           |  17.0 GB |
| [tessera/life](https://source.coop/tessera/life)                                                                                         |  16.7 GB |
| [ftw/usda-csb](https://source.coop/ftw/usda-csb)                                                                                         |  14.9 GB |
| [calebrob6/geospatialml](https://source.coop/calebrob6/geospatialml)                                                                     |  14.2 GB |
| [humane-intelligence/bias-bounty-mapping-equity-challenge](https://source.coop/humane-intelligence/bias-bounty-mapping-equity-challenge) |  12.4 GB |
| [avineon-tensing/england-trees-outside-woodland-tow](https://source.coop/avineon-tensing/england-trees-outside-woodland-tow)             |  11.9 GB |
| [jwasserman/geoparquet-spatial-query-testing](https://source.coop/jwasserman/geoparquet-spatial-query-testing)                           |  11.5 GB |
| [calebrob6/venezuela-2026-earthquake-planet-aois](https://source.coop/calebrob6/venezuela-2026-earthquake-planet-aois)                   |  11.3 GB |
| [servir/hkh-rlcms](https://source.coop/servir/hkh-rlcms)                                                                                 |  11.0 GB |
| [cholmes/stac-geoparquet-public](https://source.coop/cholmes/stac-geoparquet-public)                                                     |  10.9 GB |
| [mindearth/wsf](https://source.coop/mindearth/wsf)                                                                                       |  10.3 GB |
| [source/manifests](https://source.coop/source/manifests)                                                                                 |   8.0 GB |
| [pangeo/tempo-virtual-icechunk](https://source.coop/pangeo/tempo-virtual-icechunk)                                                       |   7.5 GB |
| [ftw/ftw-south-america](https://source.coop/ftw/ftw-south-america)                                                                       |   7.0 GB |
| [cholmes/openet-demo](https://source.coop/cholmes/openet-demo)                                                                           |   6.8 GB |
| [hirooimaki/vegetation-jp](https://source.coop/hirooimaki/vegetation-jp)                                                                 |   6.7 GB |
| [amitbajaj/repotoday](https://source.coop/amitbajaj/repotoday)                                                                           |   6.2 GB |
| [quadrature-earth/inyo-county-test](https://source.coop/quadrature-earth/inyo-county-test)                                               |   5.9 GB |
| [planet/heritage-hackathon-2026](https://source.coop/planet/heritage-hackathon-2026)                                                     |   5.7 GB |
| [globalfiremapping/globalfirerisk](https://source.coop/globalfiremapping/globalfirerisk)                                                 |   5.3 GB |
| [root-geospatial/flight-counts](https://source.coop/root-geospatial/flight-counts)                                                       |   5.3 GB |
| [rsignell/esip2025](https://source.coop/rsignell/esip2025)                                                                               |   5.3 GB |
| [cholmes/aois](https://source.coop/cholmes/aois)                                                                                         |   5.1 GB |
| [portolan-mirrors/cn-gazetteer-overture](https://source.coop/portolan-mirrors/cn-gazetteer-overture)                                     |   5.0 GB |
| [cboettig/ca30x30](https://source.coop/cboettig/ca30x30)                                                                                 |   4.6 GB |
| [m-mohr/ftw-confidence-layers](https://source.coop/m-mohr/ftw-confidence-layers)                                                         |   4.5 GB |
| [ausantarctic/nisar-ice-approach](https://source.coop/ausantarctic/nisar-ice-approach)                                                   |   4.1 GB |
| [caires-tudelft/plateau-tokyo-fcb](https://source.coop/caires-tudelft/plateau-tokyo-fcb)                                                 |   3.9 GB |
| [cholmes/os-opendata-cng](https://source.coop/cholmes/os-opendata-cng)                                                                   |   3.9 GB |
| [ausantarctic/sentinel1-ice-approach](https://source.coop/ausantarctic/sentinel1-ice-approach)                                           |   3.9 GB |
| [brunosan/clay-model-v0-embeddings](https://source.coop/brunosan/clay-model-v0-embeddings)                                               |   3.6 GB |
| [nishadhka/aq-icechunk-store-ifs](https://source.coop/nishadhka/aq-icechunk-store-ifs)                                                   |   2.7 GB |
| [tyler/colombia-ecosystems-map](https://source.coop/tyler/colombia-ecosystems-map)                                                       |   2.5 GB |
| [nthh/weather-stations](https://source.coop/nthh/weather-stations)                                                                       |   2.5 GB |
| [espm-288/espm-288-testing](https://source.coop/espm-288/espm-288-testing)                                                               |   2.3 GB |
| [tyler/usda-nass-cdl](https://source.coop/tyler/usda-nass-cdl)                                                                           |   2.1 GB |
| [tyler/gadm](https://source.coop/tyler/gadm)                                                                                             |   2.0 GB |
| [tristangruppwri/trazotraining](https://source.coop/tristangruppwri/trazotraining)                                                       |   1.9 GB |
| [calebrob6/spokane-wildfires-august-2026](https://source.coop/calebrob6/spokane-wildfires-august-2026)                                   |   1.9 GB |
| [wri-data-lab/trazoannotations](https://source.coop/wri-data-lab/trazoannotations)                                                       |   1.9 GB |
| [vdavez/usaspending-data](https://source.coop/vdavez/usaspending-data)                                                                   |   1.9 GB |
| [lqgentner/rgi](https://source.coop/lqgentner/rgi)                                                                                       |   1.8 GB |
| [harvard-lil/data-gov-metadata](https://source.coop/harvard-lil/data-gov-metadata)                                                       |   1.3 GB |
| [alukach/pcds](https://source.coop/alukach/pcds)                                                                                         |   1.3 GB |
| [tge-labs/st-louis-open-data-mirror](https://source.coop/tge-labs/st-louis-open-data-mirror)                                             |   1.3 GB |
| [youssef-harby/cloud-native-geocoding](https://source.coop/youssef-harby/cloud-native-geocoding)                                         |   1.1 GB |
| [amitbajaj/testrepo12](https://source.coop/amitbajaj/testrepo12)                                                                         |   1.1 GB |
| [cartocenagro/cenagro-cartografia](https://source.coop/cartocenagro/cenagro-cartografia)                                                 | 858.7 MB |
| [idi/scout-test-repo](https://source.coop/idi/scout-test-repo)                                                                           | 806.8 MB |
| [alukach/test-product](https://source.coop/alukach/test-product)                                                                         | 756.1 MB |
| [ktyle/metar2024](https://source.coop/ktyle/metar2024)                                                                                   | 682.4 MB |
| [luddaludwig/denali-fire-risk](https://source.coop/luddaludwig/denali-fire-risk)                                                         | 613.5 MB |
| [ocean-icechunks/test-repo](https://source.coop/ocean-icechunks/test-repo)                                                               | 488.3 MB |
| [dynamical/obs](https://source.coop/dynamical/obs)                                                                                       | 445.1 MB |
| [smartmaps/sugi](https://source.coop/smartmaps/sugi)                                                                                     | 395.0 MB |
| [cr458/google](https://source.coop/cr458/google)                                                                                         | 392.7 MB |
| [ome/sample-images](https://source.coop/ome/sample-images)                                                                               | 340.6 MB |
| [earthgenome/sed-test](https://source.coop/earthgenome/sed-test)                                                                         | 337.3 MB |
| [smartmaps/rwanda10](https://source.coop/smartmaps/rwanda10)                                                                             | 337.0 MB |
| [englacial/ismip6-combined](https://source.coop/englacial/ismip6-combined)                                                               | 320.3 MB |
| [epoch/global-forest-loss-drivers](https://source.coop/epoch/global-forest-loss-drivers)                                                 | 302.1 MB |
| [kbgg/test](https://source.coop/kbgg/test)                                                                                               | 290.9 MB |
| [nthh/catalogs](https://source.coop/nthh/catalogs)                                                                                       | 275.2 MB |
| [cholmes/stac-geoparquet-s2l2a](https://source.coop/cholmes/stac-geoparquet-s2l2a)                                                       | 275.1 MB |
| [cboettig/288-demo](https://source.coop/cboettig/288-demo)                                                                               | 230.0 MB |
| [smartmaps/rw-wip-2024-05-31](https://source.coop/smartmaps/rw-wip-2024-05-31)                                                           | 226.5 MB |
| [roorda-tudelft/public-trees-in-nl](https://source.coop/roorda-tudelft/public-trees-in-nl)                                               | 220.9 MB |
| [developmentseed/california-dwr-aem-geozarr](https://source.coop/developmentseed/california-dwr-aem-geozarr)                             | 212.7 MB |
| [smartmaps/tmet](https://source.coop/smartmaps/tmet)                                                                                     | 193.1 MB |
| [mtravis/open-rivers](https://source.coop/mtravis/open-rivers)                                                                           | 163.4 MB |
| [zarr/geozarr-tests](https://source.coop/zarr/geozarr-tests)                                                                             | 156.6 MB |
| [nthh/us-census-places](https://source.coop/nthh/us-census-places)                                                                       | 139.7 MB |
| [auspatious/global-mangrove-watch](https://source.coop/auspatious/global-mangrove-watch)                                                 | 138.6 MB |
| [eeholmes/cefi](https://source.coop/eeholmes/cefi)                                                                                       | 138.5 MB |
| [tge-labs/st-louis-county-open-data-mirror](https://source.coop/tge-labs/st-louis-county-open-data-mirror)                               | 116.6 MB |
| [m-mohr/test](https://source.coop/m-mohr/test)                                                                                           | 115.3 MB |
| [michelle/test](https://source.coop/michelle/test)                                                                                       | 102.8 MB |
| [kerner-lab/fieldscapes-spain](https://source.coop/kerner-lab/fieldscapes-spain)                                                         |  93.1 MB |
| [cboettig/barred-owl](https://source.coop/cboettig/barred-owl)                                                                           |  72.4 MB |
| [atlasamazon/atlas-2025](https://source.coop/atlasamazon/atlas-2025)                                                                     |  58.1 MB |
| [kerner-lab/fieldscapes-latvia](https://source.coop/kerner-lab/fieldscapes-latvia)                                                       |  57.6 MB |
| [kerner-lab/fieldscapes-estonia](https://source.coop/kerner-lab/fieldscapes-estonia)                                                     |  46.6 MB |
| [kerner-lab/fieldscapes-austria](https://source.coop/kerner-lab/fieldscapes-austria)                                                     |  43.9 MB |
| [kerner-lab/fieldscapes-romania](https://source.coop/kerner-lab/fieldscapes-romania)                                                     |  43.4 MB |
| [kerner-lab/fieldscapes-croatia](https://source.coop/kerner-lab/fieldscapes-croatia)                                                     |  41.7 MB |
| [ftw/ftw-tests](https://source.coop/ftw/ftw-tests)                                                                                       |  38.4 MB |
| [kerner-lab/fieldscapes-slovakia](https://source.coop/kerner-lab/fieldscapes-slovakia)                                                   |  26.4 MB |
| [ocean-icechunks/oa-indicators](https://source.coop/ocean-icechunks/oa-indicators)                                                       |  26.3 MB |
| [kerner-lab/fieldscapes-lithuania](https://source.coop/kerner-lab/fieldscapes-lithuania)                                                 |  26.2 MB |
| [kerner-lab/fieldscapes-finland](https://source.coop/kerner-lab/fieldscapes-finland)                                                     |  24.5 MB |
| [kerner-lab/fieldscapes-sweden](https://source.coop/kerner-lab/fieldscapes-sweden)                                                       |  23.8 MB |
| [tyler/varve-data-mirror-test](https://source.coop/tyler/varve-data-mirror-test)                                                         |  23.4 MB |
| [cholmes/s2-grid](https://source.coop/cholmes/s2-grid)                                                                                   |  23.0 MB |
| [kerner-lab/fieldscapes-netherlands](https://source.coop/kerner-lab/fieldscapes-netherlands)                                             |  21.7 MB |
| [ondata/fototeca-aerea-piemonte](https://source.coop/ondata/fototeca-aerea-piemonte)                                                     |  21.4 MB |
| [kerner-lab/fieldscapes-cambodia](https://source.coop/kerner-lab/fieldscapes-cambodia)                                                   |  19.3 MB |
| [737847/grp-scratch](https://source.coop/737847/grp-scratch)                                                                             |  18.9 MB |
| [kerner-lab/fieldscapes-france](https://source.coop/kerner-lab/fieldscapes-france)                                                       |  18.8 MB |
| [kerner-lab/fieldscapes-belgium](https://source.coop/kerner-lab/fieldscapes-belgium)                                                     |  17.7 MB |
| [kerner-lab/fieldscapes-luxembourg](https://source.coop/kerner-lab/fieldscapes-luxembourg)                                               |  16.2 MB |
| [kerner-lab/fieldscapes-slovenia](https://source.coop/kerner-lab/fieldscapes-slovenia)                                                   |  15.1 MB |
| [kerner-lab/fieldscapes-vietnam](https://source.coop/kerner-lab/fieldscapes-vietnam)                                                     |  10.5 MB |
| [tomr/test-example](https://source.coop/tomr/test-example)                                                                               |   8.4 MB |
| [kerner-lab/fieldscapes-india](https://source.coop/kerner-lab/fieldscapes-india)                                                         |   7.8 MB |
| [kerner-lab/fieldscapes-germany](https://source.coop/kerner-lab/fieldscapes-germany)                                                     |   6.0 MB |
| [dnwaeze/kenol-section](https://source.coop/dnwaeze/kenol-section)                                                                       |   5.8 MB |
| [tyler/iucn-get-vocabularies](https://source.coop/tyler/iucn-get-vocabularies)                                                           |   5.4 MB |
| [cholmes/gur-shadow-fleet](https://source.coop/cholmes/gur-shadow-fleet)                                                                 |   3.7 MB |
| [tyler/maxar-opendata-v1-1](https://source.coop/tyler/maxar-opendata-v1-1)                                                               |   3.6 MB |
| [source/source-stats](https://source.coop/source/source-stats)                                                                           |   3.5 MB |
| [servir/southeast-asia-pm25-forecast](https://source.coop/servir/southeast-asia-pm25-forecast)                                           |   3.2 MB |
| [mcgeo/testing-diligence](https://source.coop/mcgeo/testing-diligence)                                                                   |   3.2 MB |
| [kerner-lab/fieldscapes-portugal](https://source.coop/kerner-lab/fieldscapes-portugal)                                                   |   3.0 MB |
| [kerner-lab/fieldscapes](https://source.coop/kerner-lab/fieldscapes)                                                                     |   2.9 MB |
| [csaybar/3dclouds](https://source.coop/csaybar/3dclouds)                                                                                 |   2.8 MB |
| [val/test-prod-vp](https://source.coop/val/test-prod-vp)                                                                                 |   2.6 MB |
| [tyler/test-tiff-not-cloud-optimized](https://source.coop/tyler/test-tiff-not-cloud-optimized)                                           |   2.2 MB |
| [kerner-lab/fieldscapes-southafrica](https://source.coop/kerner-lab/fieldscapes-southafrica)                                             |   2.0 MB |
| [kerner-lab/fieldscapes-corsica](https://source.coop/kerner-lab/fieldscapes-corsica)                                                     |   2.0 MB |
| [amitbajaj/canada-natural-gas-imports-exports](https://source.coop/amitbajaj/canada-natural-gas-imports-exports)                         |   2.0 MB |
| [kerner-lab/fieldscapes-brazil](https://source.coop/kerner-lab/fieldscapes-brazil)                                                       |   1.4 MB |
| [michelle/test-v3](https://source.coop/michelle/test-v3)                                                                                 |   1.4 MB |
| [eeholmes/chlaz](https://source.coop/eeholmes/chlaz)                                                                                     |   1.2 MB |
| [pangeo/earth-data-examples](https://source.coop/pangeo/earth-data-examples)                                                             |   1.1 MB |
| [streambatch/usda-county-boundaries-2017](https://source.coop/streambatch/usda-county-boundaries-2017)                                   | 931.4 KB |
| [rti/rwanda-crop-landcover-labels](https://source.coop/rti/rwanda-crop-landcover-labels)                                                 | 475.7 KB |
| [rsignell/liveocean](https://source.coop/rsignell/liveocean)                                                                             | 470.8 KB |
| [source/cmr-metadata](https://source.coop/source/cmr-metadata)                                                                           | 354.3 KB |
| [idi/idi-source-coop-test01](https://source.coop/idi/idi-source-coop-test01)                                                             | 348.0 KB |
| [rti-international/2023-002](https://source.coop/rti-international/2023-002)                                                             | 218.2 KB |
| [rti-international/2023-001](https://source.coop/rti-international/2023-001)                                                             | 163.1 KB |
| [alukach/nelson-bc](https://source.coop/alukach/nelson-bc)                                                                               | 143.1 KB |
| [kerner-lab/fieldscapes-rwanda](https://source.coop/kerner-lab/fieldscapes-rwanda)                                                       | 140.4 KB |
| [kerner-lab/fieldscapes-kenya](https://source.coop/kerner-lab/fieldscapes-kenya)                                                         |  92.5 KB |
| [notoncebut2x/youthmappers](https://source.coop/notoncebut2x/youthmappers)                                                               |  71.8 KB |
| [youthmappers/ym-tz-crop-survey-2023](https://source.coop/youthmappers/ym-tz-crop-survey-2023)                                           |  71.8 KB |
| [terrafloww/sample-tests](https://source.coop/terrafloww/sample-tests)                                                                   |  21.6 KB |
| [source/sites.source.coop](https://source.coop/source/sites.source.coop)                                                                 |  21.5 KB |

</details>

<details><summary>no_prober — 26 datasets (23.9 TB)</summary>

| repo                                                                                                                           |    bytes |
| ------------------------------------------------------------------------------------------------------------------------------ | -------: |
| [harvard-lil/gov-data](https://source.coop/harvard-lil/gov-data)                                                               |  23.6 TB |
| [smartmaps/adopt-hokkaido-lidar](https://source.coop/smartmaps/adopt-hokkaido-lidar)                                           | 199.7 GB |
| [major-tom/core-dem](https://source.coop/major-tom/core-dem)                                                                   |  23.9 GB |
| [portolan-mirrors/alphaearth-embeddings](https://source.coop/portolan-mirrors/alphaearth-embeddings)                           |   3.1 GB |
| [taco/darktom](https://source.coop/taco/darktom)                                                                               |   3.0 GB |
| [symbotic-computing-lab/chesapeake-land-cover-subset](https://source.coop/symbotic-computing-lab/chesapeake-land-cover-subset) |   2.2 GB |
| [asterisk-labs/taco-api-fixtures](https://source.coop/asterisk-labs/taco-api-fixtures)                                         |   2.0 GB |
| [portolan-mirrors/noaa-eri](https://source.coop/portolan-mirrors/noaa-eri)                                                     |   1.3 GB |
| [asterisk-labs/cng2026](https://source.coop/asterisk-labs/cng2026)                                                             |   1.1 GB |
| [portolan-mirrors/vantor-open-data](https://source.coop/portolan-mirrors/vantor-open-data)                                     | 887.4 MB |
| [jianbo/gndc-higlass-ls20](https://source.coop/jianbo/gndc-higlass-ls20)                                                       | 720.9 MB |
| [troyschmidt/hurrevac-storm-advisories](https://source.coop/troyschmidt/hurrevac-storm-advisories)                             | 321.4 MB |
| [geospatialjeff/oam-portolan](https://source.coop/geospatialjeff/oam-portolan)                                                 | 176.9 MB |
| [portolan-mirrors/umbra-open-data](https://source.coop/portolan-mirrors/umbra-open-data)                                       | 121.5 MB |
| [portolan-mirrors/capella-open-data](https://source.coop/portolan-mirrors/capella-open-data)                                   |  93.7 MB |
| [gishub/vtpk](https://source.coop/gishub/vtpk)                                                                                 |  74.5 MB |
| [asterisk-labs/rumi-api-fixtures](https://source.coop/asterisk-labs/rumi-api-fixtures)                                         |  43.2 MB |
| [symbotic-computing-lab/core50-subset](https://source.coop/symbotic-computing-lab/core50-subset)                               |  40.3 MB |
| [portolan-mirrors/wyvern-open-data](https://source.coop/portolan-mirrors/wyvern-open-data)                                     |  12.3 MB |
| [fiboa/br-ba-lem](https://source.coop/fiboa/br-ba-lem)                                                                         |   7.3 MB |
| [tge-labs/314maps](https://source.coop/tge-labs/314maps)                                                                       |   3.2 MB |
| [youssef-harby/overture-maps-stac](https://source.coop/youssef-harby/overture-maps-stac)                                       | 718.0 KB |
| [ganzk/mod11a1](https://source.coop/ganzk/mod11a1)                                                                             | 667.5 KB |
| [asterisk-labs/cozip-api-fixtures](https://source.coop/asterisk-labs/cozip-api-fixtures)                                       | 244.8 KB |
| [fish-pace/chla-z](https://source.coop/fish-pace/chla-z)                                                                       |  12.0 KB |
| [cboettig/glen](https://source.coop/cboettig/glen)                                                                             |  10.9 KB |

</details>

<details><summary>test_repo — 8 datasets (2.0 TB)</summary>

| repo                                                                                     |    bytes |
| ---------------------------------------------------------------------------------------- | -------: |
| [rseg/long-lfmc-test](https://source.coop/rseg/long-lfmc-test)                           |   2.0 TB |
| [portolan-mirrors/iceberg-testbed](https://source.coop/portolan-mirrors/iceberg-testbed) |   7.1 GB |
| [mcox/testkrillswarm](https://source.coop/mcox/testkrillswarm)                           | 983.6 MB |
| [tyler/test-files](https://source.coop/tyler/test-files)                                 | 467.6 MB |
| [cholmes/gpio-test](https://source.coop/cholmes/gpio-test)                               | 239.2 MB |
| [nlebovits/moldova-test-data](https://source.coop/nlebovits/moldova-test-data)           | 215.6 MB |
| [severo/apache-parquet-testing](https://source.coop/severo/apache-parquet-testing)       |   4.1 MB |
| [severo/csv-papaparse-test-files](https://source.coop/severo/csv-papaparse-test-files)   |  72.4 KB |

</details>

<details><summary>tiny — 101 datasets (51.8 KB)</summary>

| repo                                                                                                                         |   bytes |
| ---------------------------------------------------------------------------------------------------------------------------- | ------: |
| [ausantarctic/ausancarctic-scratch01](https://source.coop/ausantarctic/ausancarctic-scratch01)                               |  6.9 KB |
| [tabaqat/riyadh-places-geoparquet](https://source.coop/tabaqat/riyadh-places-geoparquet)                                     |  5.8 KB |
| [tomr/gri-datapkg](https://source.coop/tomr/gri-datapkg)                                                                     |  5.6 KB |
| [carbonplan/ccarbonplan-ocr](https://source.coop/carbonplan/ccarbonplan-ocr)                                                 |  5.4 KB |
| [alukach/alukach-experimentation](https://source.coop/alukach/alukach-experimentation)                                       |  4.6 KB |
| [opsis-oxford/global-econ-data](https://source.coop/opsis-oxford/global-econ-data)                                           |  3.1 KB |
| [bkr/nwp](https://source.coop/bkr/nwp)                                                                                       |  2.9 KB |
| [wherobots/human-modification](https://source.coop/wherobots/human-modification)                                             |  2.6 KB |
| [iceberg/s3_access_logs](https://source.coop/iceberg/s3_access_logs)                                                         |  2.6 KB |
| [3500/3500](https://source.coop/3500/3500)                                                                                   |  2.6 KB |
| [iceberg/s3_logs_hourly_stats](https://source.coop/iceberg/s3_logs_hourly_stats)                                             |  1.7 KB |
| [govscape/newspaper-navigator](https://source.coop/govscape/newspaper-navigator)                                             |  1.6 KB |
| [fiboa/spain](https://source.coop/fiboa/spain)                                                                               |  1.5 KB |
| [nlebovits/philadelphia-aerial-imagery](https://source.coop/nlebovits/philadelphia-aerial-imagery)                           |  1.2 KB |
| [forestsignal/forestsignal-ca](https://source.coop/forestsignal/forestsignal-ca)                                             | 598.0 B |
| [bkr/destine](https://source.coop/bkr/destine)                                                                               | 582.0 B |
| [bkr/eeps](https://source.coop/bkr/eeps)                                                                                     | 582.0 B |
| [bkr/cmems](https://source.coop/bkr/cmems)                                                                                   | 581.0 B |
| [tyler/tylers-test-product-id](https://source.coop/tyler/tylers-test-product-id)                                             | 548.0 B |
| [saraka/test-1](https://source.coop/saraka/test-1)                                                                           | 343.0 B |
| [bkr/gmgsi](https://source.coop/bkr/gmgsi)                                                                                   | 209.0 B |
| [kbgg/auth-test](https://source.coop/kbgg/auth-test)                                                                         | 122.0 B |
| [opsis-oxford/test](https://source.coop/opsis-oxford/test)                                                                   |  35.0 B |
| [berkeley-dse/california-ace](https://source.coop/berkeley-dse/california-ace)                                               |  18.0 B |
| [major-tom/core-s2l1c](https://source.coop/major-tom/core-s2l1c)                                                             |   3.0 B |
| [ausantarctic/oceancolour-l3bin](https://source.coop/ausantarctic/oceancolour-l3bin)                                         |   0.0 B |
| [avineon-tensing/uprn-resolver](https://source.coop/avineon-tensing/uprn-resolver)                                           |   0.0 B |
| [dataforcanada/d4c-financials](https://source.coop/dataforcanada/d4c-financials)                                             |   0.0 B |
| [dynamical/dwd-icon-eu-forecast-5-day-icosahedral](https://source.coop/dynamical/dwd-icon-eu-forecast-5-day-icosahedral)     |   0.0 B |
| [dynamical/eccc-hrdps-forecast](https://source.coop/dynamical/eccc-hrdps-forecast)                                           |   0.0 B |
| [dynamical/ecmwf-aifs-ens-forecast-virtual](https://source.coop/dynamical/ecmwf-aifs-ens-forecast-virtual)                   |   0.0 B |
| [dynamical/ecmwf-aifs-ens-forecast](https://source.coop/dynamical/ecmwf-aifs-ens-forecast)                                   |   0.0 B |
| [dynamical/ecmwf-aifs-single-forecast-virtual](https://source.coop/dynamical/ecmwf-aifs-single-forecast-virtual)             |   0.0 B |
| [dynamical/ecmwf-ifs-ens-15-day-0-1-degree-virtual](https://source.coop/dynamical/ecmwf-ifs-ens-15-day-0-1-degree-virtual)   |   0.0 B |
| [dynamical/ecmwf-ifs-ens-15-day-0-25-degree-virtual](https://source.coop/dynamical/ecmwf-ifs-ens-15-day-0-25-degree-virtual) |   0.0 B |
| [dynamical/ecmwf-ifs-ens-46-day-6-hourly-1-5-degree](https://source.coop/dynamical/ecmwf-ifs-ens-46-day-6-hourly-1-5-degree) |   0.0 B |
| [dynamical/ecmwf-ifs-ens-46-day-daily-1-5-degree](https://source.coop/dynamical/ecmwf-ifs-ens-46-day-daily-1-5-degree)       |   0.0 B |
| [dynamical/ecmwf-ifs-ens-6-day-0-1-degree-virtual](https://source.coop/dynamical/ecmwf-ifs-ens-6-day-0-1-degree-virtual)     |   0.0 B |
| [dynamical/ecmwf-ifs-ens-6-day-0-25-degree-virtual](https://source.coop/dynamical/ecmwf-ifs-ens-6-day-0-25-degree-virtual)   |   0.0 B |
| [dynamical/ecmwf-ifs-subs-46-day-6h-1-5-degree](https://source.coop/dynamical/ecmwf-ifs-subs-46-day-6h-1-5-degree)           |   0.0 B |
| [dynamical/ecmwf-ifs-subs-46-day-daily-1-5-degree](https://source.coop/dynamical/ecmwf-ifs-subs-46-day-daily-1-5-degree)     |   0.0 B |
| [dynamical/nasa-imerg-analysis-early](https://source.coop/dynamical/nasa-imerg-analysis-early)                               |   0.0 B |
| [dynamical/nasa-imerg-analysis-late](https://source.coop/dynamical/nasa-imerg-analysis-late)                                 |   0.0 B |
| [dynamical/noaa-gefs-10-day-0-25-degree-virtual](https://source.coop/dynamical/noaa-gefs-10-day-0-25-degree-virtual)         |   0.0 B |
| [dynamical/noaa-gefs-16-day-0-5-degree-virtual](https://source.coop/dynamical/noaa-gefs-16-day-0-5-degree-virtual)           |   0.0 B |
| [dynamical/noaa-gefs-35-day-0-5-degree-virtual](https://source.coop/dynamical/noaa-gefs-35-day-0-5-degree-virtual)           |   0.0 B |
| [dynamical/noaa-gefs-analysis-0-25-degree-virtual](https://source.coop/dynamical/noaa-gefs-analysis-0-25-degree-virtual)     |   0.0 B |
| [dynamical/noaa-gfs-analysis-virtual](https://source.coop/dynamical/noaa-gfs-analysis-virtual)                               |   0.0 B |
| [dynamical/noaa-gfs-forecast-virtual](https://source.coop/dynamical/noaa-gfs-forecast-virtual)                               |   0.0 B |
| [dynamical/noaa-hrrr-analysis-virtual](https://source.coop/dynamical/noaa-hrrr-analysis-virtual)                             |   0.0 B |
| [dynamical/noaa-hrrr-forecast-18-hour-virtual](https://source.coop/dynamical/noaa-hrrr-forecast-18-hour-virtual)             |   0.0 B |
| [dynamical/noaa-hrrr-forecast-48-hour-virtual](https://source.coop/dynamical/noaa-hrrr-forecast-48-hour-virtual)             |   0.0 B |
| [dynamical/noaa-refs-forecast-3-hourly-virtual](https://source.coop/dynamical/noaa-refs-forecast-3-hourly-virtual)           |   0.0 B |
| [dynamical/noaa-refs-forecast-hourly-virtual](https://source.coop/dynamical/noaa-refs-forecast-hourly-virtual)               |   0.0 B |
| [dynamical/noaa-rrfs-ens-forecast-virtual](https://source.coop/dynamical/noaa-rrfs-ens-forecast-virtual)                     |   0.0 B |
| [dynamical/noaa-rrfs-forecast-18-hour-virtual](https://source.coop/dynamical/noaa-rrfs-forecast-18-hour-virtual)             |   0.0 B |
| [dynamical/noaa-rrfs-forecast-84-hour-virtual](https://source.coop/dynamical/noaa-rrfs-forecast-84-hour-virtual)             |   0.0 B |
| [dynamical/noaa-rrfs-forecast-sub-hourly-virtual](https://source.coop/dynamical/noaa-rrfs-forecast-sub-hourly-virtual)       |   0.0 B |
| [dynamical/noaa-rtma-analysis-virtual](https://source.coop/dynamical/noaa-rtma-analysis-virtual)                             |   0.0 B |
| [dynamical/noaa-rtma-ru-analysis-virtual](https://source.coop/dynamical/noaa-rtma-ru-analysis-virtual)                       |   0.0 B |
| [dynamical/noaa-urma-analysis-virtual](https://source.coop/dynamical/noaa-urma-analysis-virtual)                             |   0.0 B |
| [dynamical/ucsb-chc-chirps-analysis-final](https://source.coop/dynamical/ucsb-chc-chirps-analysis-final)                     |   0.0 B |
| [dynamical/ucsb-chc-chirps-analysis-preliminary](https://source.coop/dynamical/ucsb-chc-chirps-analysis-preliminary)         |   0.0 B |
| [epoch/jrc-global-forest-cover-2020](https://source.coop/epoch/jrc-global-forest-cover-2020)                                 |   0.0 B |
| [epoch/jrc-global-forest-types-2020](https://source.coop/epoch/jrc-global-forest-types-2020)                                 |   0.0 B |
| [epoch/jrc-global-surface-water-monthly](https://source.coop/epoch/jrc-global-surface-water-monthly)                         |   0.0 B |
| [geovibes/embedding-ftw](https://source.coop/geovibes/embedding-ftw)                                                         |   0.0 B |
| [giswqs/gebco-bathymetry](https://source.coop/giswqs/gebco-bathymetry)                                                       |   0.0 B |
| [harvard-lil/staging-gov-data](https://source.coop/harvard-lil/staging-gov-data)                                             |   0.0 B |
| [jacobsn/amos-v1](https://source.coop/jacobsn/amos-v1)                                                                       |   0.0 B |
| [jcushman/test](https://source.coop/jcushman/test)                                                                           |   0.0 B |
| [kbgg/foobar](https://source.coop/kbgg/foobar)                                                                               |   0.0 B |
| [major-tom/climate](https://source.coop/major-tom/climate)                                                                   |   0.0 B |
| [major-tom/core-weather](https://source.coop/major-tom/core-weather)                                                         |   0.0 B |
| [malariaatlas/africa-irs-coverage](https://source.coop/malariaatlas/africa-irs-coverage)                                     |   0.0 B |
| [malariaatlas/africa-itn-access](https://source.coop/malariaatlas/africa-itn-access)                                         |   0.0 B |
| [malariaatlas/africa-itn-use-rate](https://source.coop/malariaatlas/africa-itn-use-rate)                                     |   0.0 B |
| [malariaatlas/africa-itn-use](https://source.coop/malariaatlas/africa-itn-use)                                               |   0.0 B |
| [malariaatlas/antimalarial-effective-treatment](https://source.coop/malariaatlas/antimalarial-effective-treatment)           |   0.0 B |
| [malariaatlas/pf-incidence-count](https://source.coop/malariaatlas/pf-incidence-count)                                       |   0.0 B |
| [malariaatlas/pf-incidence-rate](https://source.coop/malariaatlas/pf-incidence-rate)                                         |   0.0 B |
| [malariaatlas/pf-mortality-count](https://source.coop/malariaatlas/pf-mortality-count)                                       |   0.0 B |
| [malariaatlas/pf-mortality-rate](https://source.coop/malariaatlas/pf-mortality-rate)                                         |   0.0 B |
| [malariaatlas/pf-reproductive-number](https://source.coop/malariaatlas/pf-reproductive-number)                               |   0.0 B |
| [mindearth/italy-aerial](https://source.coop/mindearth/italy-aerial)                                                         |   0.0 B |
| [mindearth/supr-ntl](https://source.coop/mindearth/supr-ntl)                                                                 |   0.0 B |
| [ncar/eol](https://source.coop/ncar/eol)                                                                                     |   0.0 B |
| [ocean-icechunks/necofs-waves](https://source.coop/ocean-icechunks/necofs-waves)                                             |   0.0 B |
| [ocean-icechunks/neracoos-necofs-casco](https://source.coop/ocean-icechunks/neracoos-necofs-casco)                           |   0.0 B |
| [ocean-icechunks/neracoos-necofs-gom7](https://source.coop/ocean-icechunks/neracoos-necofs-gom7)                             |   0.0 B |
| [ocean-icechunks/noaa-eccofs](https://source.coop/ocean-icechunks/noaa-eccofs)                                               |   0.0 B |
| [ocean-icechunks/noaa-gomofs](https://source.coop/ocean-icechunks/noaa-gomofs)                                               |   0.0 B |
| [ocean-icechunks/noaa-oisst](https://source.coop/ocean-icechunks/noaa-oisst)                                                 |   0.0 B |
| [ocean-icechunks/txla-roms](https://source.coop/ocean-icechunks/txla-roms)                                                   |   0.0 B |
| [ondata/opencup](https://source.coop/ondata/opencup)                                                                         |   0.0 B |
| [opengeos/natural-earth](https://source.coop/opengeos/natural-earth)                                                         |   0.0 B |
| [opengeos/protomaps](https://source.coop/opengeos/protomaps)                                                                 |   0.0 B |
| [pacificspatial/flateau-2-0](https://source.coop/pacificspatial/flateau-2-0)                                                 |   0.0 B |
| [planet/rapidai4eo](https://source.coop/planet/rapidai4eo)                                                                   |   0.0 B |
| [rti/rwanda-crop-type](https://source.coop/rti/rwanda-crop-type)                                                             |   0.0 B |
| [tyler/rle-files](https://source.coop/tyler/rle-files)                                                                       |   0.0 B |

</details>

### MISMATCHES

<details><summary>stowaways (S3 data, no source.coop product) — 50 datasets (574.1 TB)</summary>

| repo                                   |    bytes |
| -------------------------------------- | -------: |
| ncar/corona                            | 259.5 TB |
| tge-labs/aef-mosaic-backfill           | 122.6 TB |
| ncar/mlso                              |  65.0 TB |
| ncar/gdex                              |  62.6 TB |
| mlcommons/unsupervised-peoples-speech  |  47.6 TB |
| tge-labs/ftw-aef-mosaic                |  12.1 TB |
| dynamical/noaa-hrrr-analysis           |   2.9 TB |
| nlebovits/landsat-lst-test             | 580.7 GB |
| nlebovits/landsat-lst                  | 496.1 GB |
| bkr/gpm                                | 384.4 GB |
| geovibes/experiments                   | 163.8 GB |
| bkr/silam-aerosol                      |  75.6 GB |
| harvard-lil/batch-operations           |  66.2 GB |
| harvard-lil/inventories                |  37.1 GB |
| nlebovits/gpq-tiles-demo               |  31.4 GB |
| vnp46a1_thermal_anomaly/classification |  23.9 GB |
| bkr/landcover                          |  20.3 GB |
| bkr/grid                               |  15.9 GB |
| bkr/glofas                             |  15.9 GB |
| bkr/era5_land                          |  13.8 GB |
| bkr/energy                             |  11.5 GB |
| vnp46a1_thermal_anomaly/anomaly_det    |   6.6 GB |
| bkr/urban                              |   6.3 GB |
| pangeo/esip2025                        |   5.3 GB |
| source/inventory                       |   3.0 GB |
| carbonplan/carbonplan-srm              |   2.3 GB |
| tabaqat/riyadh-sentinel-pmtiles        |   1.1 GB |
| sarahgamal/riyadh-satellite-cog        | 964.8 MB |
| nlebovits/clone-test-147               | 416.1 MB |
| nlebovits/nlebovits                    | 416.1 MB |
| tabaqat/riyadh-roads-pmtiles           | 268.6 MB |
| bkr/terrain                            | 224.6 MB |
| nlebovits/usgs-naip-philly-test        | 185.2 MB |
| krishnaglodha/krsac                    | 160.2 MB |
| krishnaglodha/ksrcas-gis               | 160.2 MB |
| fiboa/repo                             | 153.8 MB |
| bkr/radiation                          | 121.7 MB |
| bkr/emissions                          |  72.5 MB |
| bkr/noaa                               |  65.1 MB |
| nlebovits/arg-censo                    |  42.0 MB |
| krishnaglodha/karnataka                |  41.1 MB |
| nlebovits/den-haag-roundtrip           |  38.9 MB |
| ausantarctic/mdstest                   |  13.0 MB |
| nlebovits/pasda-flat                   |   8.0 MB |
| mdsumner/mdstest                       |   2.8 MB |
| sarahgamal/riyadh-places               | 455.4 KB |
| benchmark/tasks                        | 430.9 KB |
| benchmark/uploads                      | 210.0 KB |
| bkr/observation                        |  60.9 KB |
| ecovoice/test-repo                     |  21.9 KB |

</details>

<details><summary>ghosts (catalog entry, no S3 data) — 73 datasets (54.4 TB)</summary>

| repo                                                                                                                                                   | state        | catalog claims |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------ | -------------: |
| [dataforcanada/d4c-datapkg-orthoimagery](https://source.coop/dataforcanada/d4c-datapkg-orthoimagery)                                                   | drafted      |        10.7 TB |
| bkr/icon-global-raw                                                                                                                                    | unregistered |         6.6 TB |
| [agentmorris/lila-wildlife-snapshotserengeti-unzipped](https://source.coop/agentmorris/lila-wildlife-snapshotserengeti-unzipped)                       | drafted      |         6.1 TB |
| [agentmorris/lila-wildlife-snapshot-safari-2024-expansion](https://source.coop/agentmorris/lila-wildlife-snapshot-safari-2024-expansion)               | drafted      |         5.0 TB |
| [dataforcanada/d4c-datapkg-web-corpus](https://source.coop/dataforcanada/d4c-datapkg-web-corpus)                                                       | drafted      |         4.0 TB |
| [agentmorris/lila-wildlife-idaho-camera-traps](https://source.coop/agentmorris/lila-wildlife-idaho-camera-traps)                                       | drafted      |         3.1 TB |
| [agentmorris/lila-wildlife-swg-camera-traps](https://source.coop/agentmorris/lila-wildlife-swg-camera-traps)                                           | drafted      |         2.8 TB |
| [agentmorris/lila-wildlife-nz-trailcams](https://source.coop/agentmorris/lila-wildlife-nz-trailcams)                                                   | drafted      |         2.1 TB |
| [major-tom/core](https://source.coop/major-tom/core)                                                                                                   | seed         |         1.9 TB |
| [agentmorris/lila-wildlife-noaa-kotz](https://source.coop/agentmorris/lila-wildlife-noaa-kotz)                                                         | drafted      |         1.7 TB |
| [agentmorris/lila-wildlife-nacti-unzipped](https://source.coop/agentmorris/lila-wildlife-nacti-unzipped)                                               | drafted      |         1.5 TB |
| [agentmorris/lila-wildlife-lcmcvpr2019](https://source.coop/agentmorris/lila-wildlife-lcmcvpr2019)                                                     | drafted      |       886.7 GB |
| [agentmorris/lila-wildlife-california-small-animals](https://source.coop/agentmorris/lila-wildlife-california-small-animals)                           | drafted      |       790.5 GB |
| [agentmorris/lila-wildlife-geolifeclef-2020](https://source.coop/agentmorris/lila-wildlife-geolifeclef-2020)                                           | drafted      |       780.3 GB |
| [agentmorris/lila-wildlife-nz-thermal](https://source.coop/agentmorris/lila-wildlife-nz-thermal)                                                       | drafted      |       677.4 GB |
| [agentmorris/lila-wildlife-wcs-unzipped](https://source.coop/agentmorris/lila-wildlife-wcs-unzipped)                                                   | drafted      |       594.6 GB |
| [agentmorris/lila-wildlife-snapshot-safari](https://source.coop/agentmorris/lila-wildlife-snapshot-safari)                                             | drafted      |       542.3 GB |
| [dataforcanada/d4c-datapkg-elevation](https://source.coop/dataforcanada/d4c-datapkg-elevation)                                                         | drafted      |       526.0 GB |
| [agentmorris/lila-wildlife-nkhotakota-camera-traps](https://source.coop/agentmorris/lila-wildlife-nkhotakota-camera-traps)                             | drafted      |       337.5 GB |
| [major-tom/landsatl8toa](https://source.coop/major-tom/landsatl8toa)                                                                                   | seed         |       337.1 GB |
| [agentmorris/lila-wildlife-seattleish-camera-traps](https://source.coop/agentmorris/lila-wildlife-seattleish-camera-traps)                             | drafted      |       321.2 GB |
| [agentmorris/lila-wildlife-izembek-lagoon-birds](https://source.coop/agentmorris/lila-wildlife-izembek-lagoon-birds)                                   | drafted      |       265.4 GB |
| [agentmorris/lila-wildlife-community-fish-detection-dataset](https://source.coop/agentmorris/lila-wildlife-community-fish-detection-dataset)           | drafted      |       261.1 GB |
| [agentmorris/lila-wildlife-lindenthal-camera-traps](https://source.coop/agentmorris/lila-wildlife-lindenthal-camera-traps)                             | drafted      |       213.1 GB |
| [agentmorris/lila-wildlife-wni-giraffes](https://source.coop/agentmorris/lila-wildlife-wni-giraffes)                                                   | drafted      |       200.7 GB |
| [agentmorris/lila-wildlife-wellington-unzipped](https://source.coop/agentmorris/lila-wildlife-wellington-unzipped)                                     | drafted      |       198.4 GB |
| [agentmorris/lila-wildlife-channel-islands-camera-traps](https://source.coop/agentmorris/lila-wildlife-channel-islands-camera-traps)                   | drafted      |       186.4 GB |
| [agentmorris/lila-wildlife-islandconservationcameratraps](https://source.coop/agentmorris/lila-wildlife-islandconservationcameratraps)                 | drafted      |       164.0 GB |
| [agentmorris/lila-wildlife-desert-lion-camera-traps](https://source.coop/agentmorris/lila-wildlife-desert-lion-camera-traps)                           | drafted      |       154.7 GB |
| [agentmorris/lila-wildlife-orinoquia-camera-traps](https://source.coop/agentmorris/lila-wildlife-orinoquia-camera-traps)                               | drafted      |       154.5 GB |
| [ftw/global-data-change](https://source.coop/ftw/global-data-change)                                                                                   | seed         |       144.0 GB |
| [dataforcanada/d4c-datapkg-statistical](https://source.coop/dataforcanada/d4c-datapkg-statistical)                                                     | drafted      |       134.1 GB |
| [agentmorris/lila-wildlife-unsw-predators](https://source.coop/agentmorris/lila-wildlife-unsw-predators)                                               | drafted      |       130.4 GB |
| [agentmorris/lila-wildlife-caltech-unzipped](https://source.coop/agentmorris/lila-wildlife-caltech-unzipped)                                           | drafted      |       112.4 GB |
| [ftw/ftw-planet](https://source.coop/ftw/ftw-planet)                                                                                                   | seed         |       102.3 GB |
| [agentmorris/lila-wildlife-conservationdrones](https://source.coop/agentmorris/lila-wildlife-conservationdrones)                                       | drafted      |        98.3 GB |
| [agentmorris/lila-wildlife-icimod-glacier-mapping](https://source.coop/agentmorris/lila-wildlife-icimod-glacier-mapping)                               | drafted      |        73.9 GB |
| [agentmorris/lila-wildlife-biome-health-project-maasai-mara-2018](https://source.coop/agentmorris/lila-wildlife-biome-health-project-maasai-mara-2018) | drafted      |        64.0 GB |
| [agentmorris/lila-wildlife-boise-state-vegetation](https://source.coop/agentmorris/lila-wildlife-boise-state-vegetation)                               | drafted      |        62.9 GB |
| [agentmorris/lila-wildlife-osu-small-animals](https://source.coop/agentmorris/lila-wildlife-osu-small-animals)                                         | drafted      |        60.8 GB |
| [dataforcanada/d4c-datapkg-foundation](https://source.coop/dataforcanada/d4c-datapkg-foundation)                                                       | drafted      |        52.8 GB |
| [cboettig/nc-frontiers](https://source.coop/cboettig/nc-frontiers)                                                                                     | drafted      |        52.0 GB |
| [agentmorris/lila-wildlife-wild-me](https://source.coop/agentmorris/lila-wildlife-wild-me)                                                             | drafted      |        29.6 GB |
| [ftw/financial-times](https://source.coop/ftw/financial-times)                                                                                         | seed         |        22.8 GB |
| [luddaludwig/potential-agc-combustion-ssp585-v0](https://source.coop/luddaludwig/potential-agc-combustion-ssp585-v0)                                   | seed         |        21.4 GB |
| [agentmorris/lila-wildlife-missouricameratraps](https://source.coop/agentmorris/lila-wildlife-missouricameratraps)                                     | drafted      |        20.5 GB |
| [ftw/aef-field-boundaries](https://source.coop/ftw/aef-field-boundaries)                                                                               | seed         |        12.4 GB |
| [dataforcanada/d4c-datapkg-field-imagery](https://source.coop/dataforcanada/d4c-datapkg-field-imagery)                                                 | seed         |        10.9 GB |
| [major-tom/esaworldcover](https://source.coop/major-tom/esaworldcover)                                                                                 | seed         |        10.9 GB |
| [agentmorris/lila-wildlife-ena24](https://source.coop/agentmorris/lila-wildlife-ena24)                                                                 | drafted      |         7.8 GB |
| [agentmorris/lila-wildlife-noaa-psnf](https://source.coop/agentmorris/lila-wildlife-noaa-psnf)                                                         | drafted      |         7.7 GB |
| [harvard-lil/duckdb-test](https://source.coop/harvard-lil/duckdb-test)                                                                                 | seed         |         5.3 GB |
| [agentmorris/lila-wildlife-cvwc2019](https://source.coop/agentmorris/lila-wildlife-cvwc2019)                                                           | drafted      |         4.4 GB |
| [dataforcanada/ca-orthoimagery-labs](https://source.coop/dataforcanada/ca-orthoimagery-labs)                                                           | seed         |         4.3 GB |
| [agentmorris/lila-wildlife-larch-casebearer](https://source.coop/agentmorris/lila-wildlife-larch-casebearer)                                           | drafted      |         3.5 GB |
| [agentmorris/lila-wildlife-aerial-birds-west-africa](https://source.coop/agentmorris/lila-wildlife-aerial-birds-west-africa)                           | drafted      |         2.4 GB |
| [agentmorris/lila-wildlife-boxes-on-bees](https://source.coop/agentmorris/lila-wildlife-boxes-on-bees)                                                 | drafted      |         2.1 GB |
| [agentmorris/lila-wildlife-sea-star-re-id](https://source.coop/agentmorris/lila-wildlife-sea-star-re-id)                                               | drafted      |         1.9 GB |
| [tge-labs/tessera](https://source.coop/tge-labs/tessera)                                                                                               | seed         |         1.1 GB |
| cboettig/tpl-cities                                                                                                                                    | unregistered |       690.6 MB |
| [agentmorris/lila-wildlife-uas-imagery-of-migratory-waterfowl](https://source.coop/agentmorris/lila-wildlife-uas-imagery-of-migratory-waterfowl)       | drafted      |       337.8 MB |
| [dataforcanada/test](https://source.coop/dataforcanada/test)                                                                                           | seed         |       300.0 MB |
| [dataforcanada/d4c-datapkg-environment-climate-health](https://source.coop/dataforcanada/d4c-datapkg-environment-climate-health)                       | drafted      |       226.9 MB |
| [agentmorris/lila-wildlife-adkres-invasive](https://source.coop/agentmorris/lila-wildlife-adkres-invasive)                                             | drafted      |       158.7 MB |
| [hdx/hapi](https://source.coop/hdx/hapi)                                                                                                               | drafted      |        66.3 MB |
| [esbach/lu-ecuador-2024](https://source.coop/esbach/lu-ecuador-2024)                                                                                   | drafted      |        35.2 MB |
| [tge-labs/trazo-fiboa](https://source.coop/tge-labs/trazo-fiboa)                                                                                       | drafted      |        22.1 MB |
| [major-tom/copernicusdem](https://source.coop/major-tom/copernicusdem)                                                                                 | seed         |        13.1 MB |
| [tge-labs/terrabit](https://source.coop/tge-labs/terrabit)                                                                                             | seed         |         6.6 MB |
| [mdsumner/mdstest2](https://source.coop/mdsumner/mdstest2)                                                                                             | drafted      |         3.2 MB |
| [mdsumner/product](https://source.coop/mdsumner/product)                                                                                               | drafted      |         1.2 MB |
| [asterisk-labs/cozip](https://source.coop/asterisk-labs/cozip)                                                                                         | seed         |        98.5 KB |
| [dataforcanada/ca-foundation-labs](https://source.coop/dataforcanada/ca-foundation-labs)                                                               | seed         |        86.9 KB |

</details>

<details><summary>stale (catalog bytes ≠ S3; fixed by <code>make process-all</code>) — 146 datasets (4.0 PB)</summary>

| repo                                                                                                                               | updated    |        catalog → S3 |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------: |
| [clay/lgnd-embeddings](https://source.coop/clay/lgnd-embeddings)                                                                   | 2026-12-27 |  22.0 TB → 223.7 TB |
| [cboettig/carbon](https://source.coop/cboettig/carbon)                                                                             | 2026-12-27 | 170.8 GB → 172.0 GB |
| [cboettig/calenviroscreen](https://source.coop/cboettig/calenviroscreen)                                                           | 2026-12-27 | 475.9 MB → 194.2 MB |
| [cboettig/caladapt](https://source.coop/cboettig/caladapt)                                                                         | 2026-12-27 | 192.9 MB → 193.0 MB |
| [cboettig/ca-dac](https://source.coop/cboettig/ca-dac)                                                                             | 2026-12-27 |     1.4 GB → 1.4 GB |
| [cboettig/blm](https://source.coop/cboettig/blm)                                                                                   | 2026-12-27 |   28.7 GB → 28.7 GB |
| [cboettig/bioclimate](https://source.coop/cboettig/bioclimate)                                                                     | 2026-12-27 | 288.2 GB → 288.2 GB |
| [cboettig/bio-oracle](https://source.coop/cboettig/bio-oracle)                                                                     | 2026-12-27 |     2.7 GB → 2.9 GB |
| [bkr/geo](https://source.coop/bkr/geo)                                                                                             | 2026-12-27 | 536.7 TB → 571.9 TB |
| [bkr/polar](https://source.coop/bkr/polar)                                                                                         | 2026-12-27 | 149.8 TB → 190.9 TB |
| [bkr/ifs](https://source.coop/bkr/ifs)                                                                                             | 2026-12-27 | 142.2 TB → 176.8 TB |
| [walkthru-earth/opensensor-space](https://source.coop/walkthru-earth/opensensor-space)                                             | 2026-12-27 |     1.7 GB → 1.7 GB |
| [bkr/icon](https://source.coop/bkr/icon)                                                                                           | 2026-12-27 | 620.0 TB → 743.4 TB |
| [bkr/dmi](https://source.coop/bkr/dmi)                                                                                             | 2026-12-27 |  96.9 TB → 116.4 TB |
| [bkr/geos](https://source.coop/bkr/geos)                                                                                           | 2026-12-27 |   39.4 TB → 39.6 TB |
| [bkr/precipradar](https://source.coop/bkr/precipradar)                                                                             | 2026-12-27 |     7.7 TB → 7.7 TB |
| [bkr/mrms](https://source.coop/bkr/mrms)                                                                                           | 2026-12-27 |     7.7 TB → 8.0 TB |
| [dynamical/ecmwf-ifs-grib](https://source.coop/dynamical/ecmwf-ifs-grib)                                                           | 2026-12-27 | 319.8 TB → 354.5 TB |
| [dynamical/noaa-mrms-conus-analysis-hourly](https://source.coop/dynamical/noaa-mrms-conus-analysis-hourly)                         | 2026-12-27 | 260.2 GB → 263.3 GB |
| [bkr/gmgi](https://source.coop/bkr/gmgi)                                                                                           | 2026-12-27 |     4.1 TB → 4.1 TB |
| [dynamical/noaa-hrrr-forecast-48-hour](https://source.coop/dynamical/noaa-hrrr-forecast-48-hour)                                   | 2026-12-27 |   13.4 TB → 13.5 TB |
| [bkr/metoffice](https://source.coop/bkr/metoffice)                                                                                 | 2026-12-27 |   85.2 TB → 90.0 TB |
| [ausantarctic/ghrsst-mur-v2](https://source.coop/ausantarctic/ghrsst-mur-v2)                                                       | 2026-12-27 |     4.3 TB → 4.4 TB |
| [dynamical/asos-parquet](https://source.coop/dynamical/asos-parquet)                                                               | 2026-12-27 |   20.4 GB → 20.5 GB |
| [portolan-mirrors/firms-catalog](https://source.coop/portolan-mirrors/firms-catalog)                                               | 2026-12-26 |   27.2 GB → 41.3 GB |
| [dynamical/ecmwf-aifs-single-forecast](https://source.coop/dynamical/ecmwf-aifs-single-forecast)                                   | 2026-12-26 |     2.2 TB → 2.3 TB |
| [dynamical/noaa-gfs-forecast](https://source.coop/dynamical/noaa-gfs-forecast)                                                     | 2026-12-26 |   30.2 TB → 30.6 TB |
| [dynamical/dwd-icon-grib](https://source.coop/dynamical/dwd-icon-grib)                                                             | 2026-12-26 |   76.2 TB → 82.6 TB |
| [smartmaps/foil4gr1](https://source.coop/smartmaps/foil4gr1)                                                                       | 2026-12-26 |  27.0 GB → 399.3 GB |
| [dynamical/noaa-gefs-analysis](https://source.coop/dynamical/noaa-gefs-analysis)                                                   | 2026-12-26 |     1.1 TB → 1.1 TB |
| [dynamical/noaa-gfs-analysis](https://source.coop/dynamical/noaa-gfs-analysis)                                                     | 2026-12-26 | 688.9 GB → 700.7 GB |
| [nthh/snotel](https://source.coop/nthh/snotel)                                                                                     | 2026-12-26 | 183.1 MB → 183.4 MB |
| [root-geospatial/flight-tracks](https://source.coop/root-geospatial/flight-tracks)                                                 | 2026-12-26 |     1.7 TB → 1.8 TB |
| [walkthru-earth/indices](https://source.coop/walkthru-earth/indices)                                                               | 2026-12-26 | 858.1 GB → 949.6 GB |
| [opendataphilly/odp-portolan](https://source.coop/opendataphilly/odp-portolan)                                                     | 2026-12-26 |  913.2 MB → 10.1 GB |
| [bkr/silam-dust](https://source.coop/bkr/silam-dust)                                                                               | 2026-12-26 |   28.9 TB → 30.3 TB |
| [planet/disasterdata](https://source.coop/planet/disasterdata)                                                                     | 2026-12-26 | 341.5 GB → 494.1 GB |
| [bkr/aoml](https://source.coop/bkr/aoml)                                                                                           | 2026-12-26 | 359.5 GB → 361.3 GB |
| [dynamical/ecmwf-ifs-ens-forecast-15-day-0-25-degree](https://source.coop/dynamical/ecmwf-ifs-ens-forecast-15-day-0-25-degree)     | 2026-12-26 |   53.6 TB → 55.3 TB |
| [wildland-almanac/conus](https://source.coop/wildland-almanac/conus)                                                               | 2026-12-26 |     1.0 TB → 2.8 TB |
| [dynamical/noaa-gefs-forecast-35-day](https://source.coop/dynamical/noaa-gefs-forecast-35-day)                                     | 2026-12-26 | 219.0 TB → 221.9 TB |
| [tge-labs/s2-stac-geoparquet](https://source.coop/tge-labs/s2-stac-geoparquet)                                                     | 2026-12-26 |   63.1 GB → 63.9 GB |
| [carbonplan/virtual-datasets](https://source.coop/carbonplan/virtual-datasets)                                                     | 2026-12-26 |   783.7 MB → 2.6 GB |
| [ocean-icechunks/pacioos](https://source.coop/ocean-icechunks/pacioos)                                                             | 2026-12-26 |     3.4 TB → 3.4 TB |
| [rseg/sentinel1-lfmc](https://source.coop/rseg/sentinel1-lfmc)                                                                     | 2026-12-25 | 171.4 GB → 391.5 GB |
| [bkr/marine](https://source.coop/bkr/marine)                                                                                       | 2026-12-25 |   12.1 TB → 12.1 TB |
| [harvard-lil/smithsonian-open-access](https://source.coop/harvard-lil/smithsonian-open-access)                                     | 2026-12-25 | 851.4 TB → 852.2 TB |
| [agentmorris/lila-wildlife](https://source.coop/agentmorris/lila-wildlife)                                                         | 2026-12-25 |   49.7 TB → 49.7 TB |
| [ausantarctic/ibcso](https://source.coop/ausantarctic/ibcso)                                                                       | 2026-12-25 |     3.0 GB → 3.8 GB |
| [nlebovits/tylertoo-brazil-demo](https://source.coop/nlebovits/tylertoo-brazil-demo)                                               | 2026-12-24 |     3.3 GB → 3.6 GB |
| [ftw/harmonized-field-data](https://source.coop/ftw/harmonized-field-data)                                                         | 2026-12-23 | 368.8 GB → 389.9 GB |
| [mghydro/delineator](https://source.coop/mghydro/delineator)                                                                       | 2026-12-23 |   57.6 GB → 57.7 GB |
| [portolan-mirrors/portolan-spec-examples](https://source.coop/portolan-mirrors/portolan-spec-examples)                             | 2026-12-22 |   22.0 MB → 43.9 MB |
| [earthblox/cciwr](https://source.coop/earthblox/cciwr)                                                                             | 2026-12-22 |     1.3 GB → 1.1 GB |
| [wildland-almanac/california](https://source.coop/wildland-almanac/california)                                                     | 2026-12-21 |   550.6 GB → 1.3 TB |
| [protovoters/vf-country-us-state-tx-county-travis](https://source.coop/protovoters/vf-country-us-state-tx-county-travis)           | 2026-12-21 |   24.8 GB → 67.9 GB |
| [cboettig/wgfd](https://source.coop/cboettig/wgfd)                                                                                 | 2026-12-20 | 482.2 MB → 482.3 MB |
| [cboettig/wetlands](https://source.coop/cboettig/wetlands)                                                                         | 2026-12-20 | 132.5 GB → 130.3 GB |
| [cboettig/utah](https://source.coop/cboettig/utah)                                                                                 | 2026-12-20 |   26.1 MB → 26.4 MB |
| [cboettig/usgs-wbd](https://source.coop/cboettig/usgs-wbd)                                                                         | 2026-12-20 |   12.1 GB → 12.1 GB |
| [cboettig/usgs-ungulate-migration](https://source.coop/cboettig/usgs-ungulate-migration)                                           | 2026-12-20 | 458.7 MB → 442.7 MB |
| [cboettig/usgs-sagebrush](https://source.coop/cboettig/usgs-sagebrush)                                                             | 2026-12-20 |     2.8 GB → 2.8 GB |
| [cboettig/usgs-nhd](https://source.coop/cboettig/usgs-nhd)                                                                         | 2026-12-20 |   53.3 GB → 48.8 GB |
| [cboettig/usgs](https://source.coop/cboettig/usgs)                                                                                 | 2026-12-20 | 192.7 MB → 193.1 MB |
| [cboettig/usfws](https://source.coop/cboettig/usfws)                                                                               | 2026-12-20 |   330.2 MB → 4.2 GB |
| [cboettig/usfs](https://source.coop/cboettig/usfs)                                                                                 | 2026-12-20 |   80.3 GB → 80.3 GB |
| [cboettig/trails](https://source.coop/cboettig/trails)                                                                             | 2026-12-20 | 542.2 MB → 541.5 MB |
| [cboettig/swap](https://source.coop/cboettig/swap)                                                                                 | 2026-12-20 |     1.2 GB → 1.3 GB |
| [cboettig/storms](https://source.coop/cboettig/storms)                                                                             | 2026-12-20 |     4.4 GB → 2.4 GB |
| [cboettig/social-vulnerability](https://source.coop/cboettig/social-vulnerability)                                                 | 2026-12-20 |   19.0 GB → 15.2 GB |
| [cboettig/rivers](https://source.coop/cboettig/rivers)                                                                             | 2026-12-20 |     2.7 GB → 2.7 GB |
| [cboettig/rap](https://source.coop/cboettig/rap)                                                                                   | 2026-12-20 |   74.2 GB → 74.2 GB |
| [cboettig/population](https://source.coop/cboettig/population)                                                                     | 2026-12-20 |   21.9 GB → 22.8 GB |
| [cboettig/pesticides](https://source.coop/cboettig/pesticides)                                                                     | 2026-12-20 |   34.3 MB → 34.4 MB |
| [cboettig/parks](https://source.coop/cboettig/parks)                                                                               | 2026-12-20 | 504.3 MB → 504.4 MB |
| [cboettig/padus](https://source.coop/cboettig/padus)                                                                               | 2026-12-20 |   19.1 GB → 22.3 GB |
| [cboettig/overturemaps](https://source.coop/cboettig/overturemaps)                                                                 | 2026-12-20 |  118.2 GB → 64.7 GB |
| [cboettig/ncp](https://source.coop/cboettig/ncp)                                                                                   | 2026-12-20 | 954.0 MB → 954.0 MB |
| [cboettig/nci-frontiers](https://source.coop/cboettig/nci-frontiers)                                                               | 2026-12-20 |   32.1 GB → 32.1 GB |
| [cboettig/mobi](https://source.coop/cboettig/mobi)                                                                                 | 2026-12-20 |   283.4 MB → 2.6 GB |
| [cboettig/mesic](https://source.coop/cboettig/mesic)                                                                               | 2026-12-20 |   19.0 GB → 12.9 GB |
| [cboettig/mappinginequality](https://source.coop/cboettig/mappinginequality)                                                       | 2026-12-20 |   28.2 MB → 28.2 MB |
| [cboettig/landfire](https://source.coop/cboettig/landfire)                                                                         | 2026-12-20 | 117.0 GB → 103.3 GB |
| [cboettig/land-cover](https://source.coop/cboettig/land-cover)                                                                     | 2026-12-20 | 938.9 GB → 956.3 GB |
| [cboettig/invasives](https://source.coop/cboettig/invasives)                                                                       | 2026-12-20 | 170.5 GB → 170.5 GB |
| [cboettig/indigenous](https://source.coop/cboettig/indigenous)                                                                     | 2026-12-20 |   20.2 GB → 20.4 GB |
| [cboettig/inat](https://source.coop/cboettig/inat)                                                                                 | 2026-12-20 |     5.8 GB → 5.8 GB |
| [cboettig/high-seas](https://source.coop/cboettig/high-seas)                                                                       | 2026-12-20 |   66.5 GB → 66.4 GB |
| [cboettig/hazard](https://source.coop/cboettig/hazard)                                                                             | 2026-12-20 |    9.9 GB → 10.2 GB |
| [cboettig/hawaii](https://source.coop/cboettig/hawaii)                                                                             | 2026-12-20 |   10.1 GB → 10.1 GB |
| [cboettig/globio](https://source.coop/cboettig/globio)                                                                             | 2026-12-20 |   52.8 GB → 52.8 GB |
| [cboettig/gfw](https://source.coop/cboettig/gfw)                                                                                   | 2026-12-20 |     1.7 GB → 1.7 GB |
| [cboettig/gbif](https://source.coop/cboettig/gbif)                                                                                 | 2026-12-20 | 339.2 GB → 337.8 GB |
| [cboettig/fire](https://source.coop/cboettig/fire)                                                                                 | 2026-12-20 | 175.5 GB → 180.9 GB |
| [cboettig/facts](https://source.coop/cboettig/facts)                                                                               | 2026-12-20 |   15.1 GB → 15.1 GB |
| [cboettig/epa-water](https://source.coop/cboettig/epa-water)                                                                       | 2026-12-20 |     1.6 GB → 1.6 GB |
| [cboettig/ecoregion](https://source.coop/cboettig/ecoregion)                                                                       | 2026-12-20 |     9.1 GB → 4.2 GB |
| [cboettig/datacenters](https://source.coop/cboettig/datacenters)                                                                   | 2026-12-20 |   10.1 MB → 10.1 MB |
| [cboettig/cpad](https://source.coop/cboettig/cpad)                                                                                 | 2026-12-20 |     1.6 GB → 1.6 GB |
| [cboettig/coral-reef-watch](https://source.coop/cboettig/coral-reef-watch)                                                         | 2026-12-20 | 238.9 GB → 144.4 GB |
| [cboettig/connectivity](https://source.coop/cboettig/connectivity)                                                                 | 2026-12-20 |     8.5 GB → 8.5 GB |
| [cboettig/commodities](https://source.coop/cboettig/commodities)                                                                   | 2026-12-20 |  64.8 GB → 111.3 GB |
| [cboettig/coastwatch](https://source.coop/cboettig/coastwatch)                                                                     | 2026-12-20 |   44.9 GB → 44.9 GB |
| [cboettig/coastal](https://source.coop/cboettig/coastal)                                                                           | 2026-12-20 |   74.1 GB → 88.7 GB |
| [cboettig/cgs](https://source.coop/cboettig/cgs)                                                                                   | 2026-12-20 | 307.6 MB → 137.0 MB |
| [cboettig/census](https://source.coop/cboettig/census)                                                                             | 2026-12-20 |   52.3 GB → 61.3 GB |
| [cboettig/cdfw](https://source.coop/cboettig/cdfw)                                                                                 | 2026-12-20 | 295.1 MB → 295.2 MB |
| [wildland-almanac/treatment-scenarios](https://source.coop/wildland-almanac/treatment-scenarios)                                   | 2026-12-19 | 894.7 GB → 894.7 GB |
| [wildland-almanac/global](https://source.coop/wildland-almanac/global)                                                             | 2026-12-18 | 249.9 GB → 249.9 GB |
| [rcr/usfs-tcc](https://source.coop/rcr/usfs-tcc)                                                                                   | 2026-12-18 | 628.5 GB → 628.9 GB |
| [portolan-mirrors/maritime-data-catalog](https://source.coop/portolan-mirrors/maritime-data-catalog)                               | 2026-12-18 |   12.7 GB → 14.4 GB |
| [henryspatialanalysis/openpois](https://source.coop/henryspatialanalysis/openpois)                                                 | 2026-12-18 | 161.4 GB → 203.3 GB |
| [planet/agroforestry-tree-species-identification-india](https://source.coop/planet/agroforestry-tree-species-identification-india) | 2026-12-18 |     5.5 GB → 5.5 GB |
| [planet/agroforestry-individual-tree-detection-india](https://source.coop/planet/agroforestry-individual-tree-detection-india)     | 2026-12-18 |   11.3 GB → 11.3 GB |
| [ftw/benchmark-data](https://source.coop/ftw/benchmark-data)                                                                       | 2026-12-16 |     4.0 TB → 5.6 TB |
| [tge-labs/ftw-olmoearth](https://source.coop/tge-labs/ftw-olmoearth)                                                               | 2026-12-15 |   274.8 GB → 1.9 TB |
| [opengeohub/ogh-landster](https://source.coop/opengeohub/ogh-landster)                                                             | 2026-12-15 | 595.4 GB → 828.7 GB |
| [portolan-mirrors/kummu-gdp-pc](https://source.coop/portolan-mirrors/kummu-gdp-pc)                                                 | 2026-12-15 |     2.5 GB → 2.4 GB |
| [nlebovits/phl-housing-demo](https://source.coop/nlebovits/phl-housing-demo)                                                       | 2026-12-15 |     1.6 GB → 2.1 GB |
| [nlebovits/moldova-geodata](https://source.coop/nlebovits/moldova-geodata)                                                         | 2026-12-15 |     7.0 GB → 7.3 GB |
| [portolan-mirrors/east-hampton-catalog](https://source.coop/portolan-mirrors/east-hampton-catalog)                                 | 2026-12-15 |   78.1 MB → 75.7 MB |
| [source/metadata-catalog](https://source.coop/source/metadata-catalog)                                                             | 2026-12-14 |   825.3 KB → 1.1 MB |
| [portolan-mirrors/us-federal-data](https://source.coop/portolan-mirrors/us-federal-data)                                           | 2026-12-13 |     2.0 GB → 2.2 GB |
| [portolan-mirrors/gem-15-catalog](https://source.coop/portolan-mirrors/gem-15-catalog)                                             | 2026-12-12 |   762.1 MB → 1.2 TB |
| [giswqs/opengeos](https://source.coop/giswqs/opengeos)                                                                             | 2026-12-11 |   25.0 GB → 25.2 GB |
| [fused/overture](https://source.coop/fused/overture)                                                                               | 2026-12-10 |   13.8 TB → 18.0 TB |
| [reflective/geomipzarr](https://source.coop/reflective/geomipzarr)                                                                 | 2026-12-08 |  47.3 GB → 474.1 GB |
| [hdx/cod-ab](https://source.coop/hdx/cod-ab)                                                                                       | 2026-12-07 |   26.2 GB → 27.6 GB |
| [alukach/firesmoke](https://source.coop/alukach/firesmoke)                                                                         | 2026-12-05 |     1.2 GB → 1.6 GB |
| [englacial/ismip6](https://source.coop/englacial/ismip6)                                                                           | 2026-12-04 |     1.3 TB → 1.3 TB |
| [portolan-mirrors/us-census-catalog](https://source.coop/portolan-mirrors/us-census-catalog)                                       | 2026-12-02 |   25.8 GB → 25.8 GB |
| [nlebovits/pergamino-ide](https://source.coop/nlebovits/pergamino-ide)                                                             | 2026-11-30 |     2.4 GB → 2.4 GB |
| [ausantarctic/gebco](https://source.coop/ausantarctic/gebco)                                                                       | 2026-11-29 |   11.2 GB → 11.2 GB |
| [ausantarctic/bedmap](https://source.coop/ausantarctic/bedmap)                                                                     | 2026-11-28 | 399.9 MB → 400.0 MB |
| [portolan-mirrors/whosonfirst-catalog](https://source.coop/portolan-mirrors/whosonfirst-catalog)                                   | 2026-11-25 |     5.6 GB → 5.6 GB |
| [portolan-mirrors/geoboundaries-catalog](https://source.coop/portolan-mirrors/geoboundaries-catalog)                               | 2026-11-23 | 495.4 MB → 495.4 MB |
| [mdsumner/thelist-opendata](https://source.coop/mdsumner/thelist-opendata)                                                         | 2026-11-22 |   30.6 GB → 31.0 GB |
| [cholmes/portolan-nl](https://source.coop/cholmes/portolan-nl)                                                                     | 2026-11-21 |   83.1 GB → 83.1 GB |
| [ocean-icechunks/hycom](https://source.coop/ocean-icechunks/hycom)                                                                 | 2026-11-21 | 180.1 MB → 180.1 MB |
| [cholmes/trimet](https://source.coop/cholmes/trimet)                                                                               | 2026-11-20 |     7.6 MB → 7.3 MB |
| [nthh/river-plastic-inputs](https://source.coop/nthh/river-plastic-inputs)                                                         | 2026-11-12 |   10.3 MB → 10.3 MB |
| [nthh/hydrolakes](https://source.coop/nthh/hydrolakes)                                                                             | 2026-11-12 |     2.1 GB → 2.1 GB |
| [nthh/free-flowing-rivers](https://source.coop/nthh/free-flowing-rivers)                                                           | 2026-11-12 |     4.5 GB → 4.5 GB |
| [portolan/portolan-pipeline](https://source.coop/portolan/portolan-pipeline)                                                       | 2026-11-12 |   19.8 MB → 39.5 MB |
| [tge-labs/worldtensor](https://source.coop/tge-labs/worldtensor)                                                                   | 2026-11-08 | 105.7 GB → 105.7 GB |
| [mapterhorn/mapterhorn](https://source.coop/mapterhorn/mapterhorn)                                                                 | 2026-10-28 |   30.4 TB → 29.5 TB |

</details>

## Upload activity

_Live objects by upload date, from the 2026-12-27 inventory snapshot (`make activity` refreshes)._

### Top uploaders (30 days, 2026-11-28 to 2026-12-27)
| account                                    | uploaded |       files | repos | % of bytes |
| ------------------------------------------ | -------: | ----------: | ----: | ---------: |
| [bkr](https://source.coop/bkr)             | 282.7 TB | 198,439,558 |    27 |      32.2% |
| [clay](https://source.coop/clay)           | 171.2 TB |   9,342,325 |     1 |      19.5% |
| [olmoearth](https://source.coop/olmoearth) | 124.5 TB |     881,488 |     1 |      14.2% |
| [govscape](https://source.coop/govscape)   | 109.5 TB |  11,874,266 |     3 |      12.5% |
| [tessera](https://source.coop/tessera)     | 104.8 TB |  12,065,612 |     1 |      11.9% |
| [dynamical](https://source.coop/dynamical) |  38.8 TB |   8,074,958 |    14 |       4.4% |
| [epoch](https://source.coop/epoch)         |  14.6 TB |   1,793,897 |     5 |       1.7% |
| [ftw](https://source.coop/ftw)             |   8.1 TB |  32,476,886 |     5 |       0.9% |
| [fused](https://source.coop/fused)         |   4.3 TB |       8,118 |     3 |       0.5% |
| [opera-sep](https://source.coop/opera-sep) |   4.0 TB |   1,383,654 |     1 |       0.5% |
| **top 10 total**                           | 862.3 TB | 276,340,762 |    61 |      98.1% |
| **other 45 accounts**                      |  16.8 TB |   3,990,123 |   220 |       1.9% |
| **all 55 accounts**                        | 879.1 TB | 280,330,885 |   281 |     100.0% |

_281 repos — 122 new (36.9 TB), 159 updated (842.2 TB)_

### By month (last 12)
| month   | accounts | repos | new repos | uploaded | into new repos |
| ------- | -------: | ----: | --------: | -------: | -------------: |
| 2026-12 |       55 |   276 |       119 | 809.6 TB |        36.9 TB |
| 2026-11 |       54 |   196 |        76 |   1.4 PB |        24.0 TB |
| 2026-10 |       56 |   189 |        48 |   2.8 PB |         1.3 PB |
| 2026-09 |       42 |    94 |        34 |   2.2 PB |       719.3 TB |
| 2026-08 |       40 |   106 |        30 | 658.1 TB |        85.5 TB |
| 2026-07 |       39 |   102 |        36 | 761.2 TB |        27.0 TB |
| 2026-06 |       44 |   103 |        56 | 460.2 TB |       305.6 TB |
| 2026-05 |       41 |    71 |        22 | 249.0 TB |        57.6 TB |
| 2026-04 |       34 |    67 |        23 | 252.3 TB |       204.1 TB |
| 2026-03 |       20 |    57 |        22 | 893.6 TB |       678.6 TB |
| 2026-02 |       26 |    51 |        19 | 580.2 TB |       435.9 TB |
| 2026-01 |       23 |    47 |        16 | 136.0 TB |        16.4 TB |

