# Met Office historic station data (Exercise 3, Project A)

Monthly data for 37 UK stations, from the Met Office's historic station data
(https://www.metoffice.gov.uk/research/climate/maps-and-data/historic-station-data), downloaded November 2026.
Contains public sector information licensed under the Open Government Licence v3.0.

## `met_office_monthly.csv` (39657 rows)

| column | meaning |
| --- | --- |
| `station` | station key (matches `stations.csv`) |
| `year`, `month` | calendar month |
| `tmax_C`, `tmin_C` | mean daily maximum and minimum temperature (°C) |
| `af_days` | days of air frost |
| `rain_mm` | total rainfall (mm) |
| `sun_hours` | total sunshine (hours) |
| `estimated` | True if the Met Office marks either temperature as estimated |
| `provisional` | True for the most recent, provisional months |

Missing values (more than 2 days missing in a month) are empty. Temperatures are monthly means of daily
values, so a month's mean temperature is usually taken as (`tmax_C` + `tmin_C`)/2.

## `stations.csv`

Station name, latitude and longitude (degrees), altitude (m above sea level), the first and last years with
temperatures, and `site_moved` (True if the Met Office notes a change of site). `coast_km` is the distance
from the station to the nearest sea or estuary water in a 1-km global land–sea mask (`global-land-mask`
package), rounded to 0.5 km: 0 means within about a kilometre. It does not distinguish open sea from a
sheltered estuary; finding a better measure is a possible extension.
