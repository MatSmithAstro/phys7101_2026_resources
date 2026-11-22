# USGS earthquake catalogue (Exercise 3, Project B)

From the U.S. Geological Survey's ComCat catalogue (https://earthquake.usgs.gov/earthquakes/search/), downloaded
November 2026. USGS data are in the public domain; please cite the U.S. Geological Survey Earthquake Hazards Program.

## `ridgecrest_2019.csv` (2921 earthquakes)

The 2019 Ridgecrest sequence: magnitude 2.5 and above, 4 July 2019 to 4 July 2020, latitude 35.2–36.3°N,
longitude 118.2–117.0°W. It includes the magnitude 6.4 foreshock (4 July) and the magnitude 7.1 main shock (6 July).

## `socal_2023.csv` (7973 events: 7414 earthquakes, 559 quarry blasts)

Southern California (32–37°N, 121–114°W) in 2023, magnitudes 1 to 3. `type` is the catalogue's label.

## Columns (both files)

| column | meaning |
| --- | --- |
| `time` | origin time, UTC (ISO 8601) |
| `latitude`, `longitude` | epicentre (degrees) |
| `depth` | depth (km; negative means above sea level) |
| `mag`, `magType` | magnitude and the type of magnitude |
| `nst` | number of stations used to locate the event |
| `gap` | largest azimuthal gap between stations (degrees) |
| `dmin` | distance to the nearest station (degrees) |
| `rms` | root-mean-square travel-time residual (s) |
| `horizontalError`, `depthError`, `magError` | uncertainties (km, km, magnitude units) |
| `net` | the network that contributed the event |
| `type` | `earthquake` or `quarry blast` |

Full definitions: https://earthquake.usgs.gov/data/comcat/data-eventterms.php
