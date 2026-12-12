# My project brief

## The question
Which wards in the five LGAs of metropolitan Ibadan (Ibadan North, North East, North West, South East and South West) face the highest heat-health risk when dangerous heat is forecast, and who needs to act?

## Why it matters
Extreme heat is a health risk, especially for young children, older people and people without reliable power or cooling. A health officer or emergency agency could use a ward ranking to decide where to send warnings, water and outreach first. I also want to develop this towards PhD research on heat and health in Nigeria.

## The data I need
- Day and night surface temperature
- Ward and LGA boundaries
- Population by age and sex
- Health facilities
- Settlement extents
- Air temperature and humidity

## Where each dataset comes from
Listed in the order I will get it.

| Order | Data | Format | Source |
|---|---|---|---|
| 1 | Day and night surface temperature, VIIRS VNP21A2 v002 | GeoTIFF raster, 1 km, 8-day | https://appeears.earthdatacloud.nasa.gov |
| 2 | Ward boundaries, v4.0 | Polygons (GeoPackage) | https://data.grid3.org/datasets/GRID3::grid3-nga-operational-wards-v4-0/about |
| 3 | LGA boundaries | Polygons | https://data.grid3.org/datasets/GRID3::grid3-nga-operational-lga-boundaries/about |
| 4 | Population by age and sex, v3.0 | GeoTIFF raster, about 100 m | https://data.grid3.org/maps/6966d625aea0488496d01debd3bb80f9/about |
| 5 | Health facilities, v4.0 | Points | https://data.grid3.org/datasets/GRID3::grid3-nga-health-facilities-v4-0/about |
| 6 | Settlement extents, v4.1 | Polygons | https://data.grid3.org/datasets/GRID3::grid3-nga-settlement-extents-v4-1/about |
| 7 | Air temperature and humidity, past and forecast | Hourly time series (JSON or CSV) | https://open-meteo.com/en/docs |

## What I would build
A dashboard that fetches the weather forecast every day, combines it with surface temperature, population and access to care, and ranks wards by heat-health priority. It flags days when forecast heat passes a stated threshold and suggests who should act. I will build and test it in metropolitan Ibadan first, then extend it to Oyo State and later all of Nigeria.

## Limits
- This maps **risk**, not illness or deaths. I do not yet have health outcome data.
- Land surface temperature is not air temperature.
- Weather model cells are about 9 to 11 km wide, so differences between wards come mainly from satellite, population and access data.
- Cloud can leave gaps in satellite temperature, mostly in the rainy season.
- VIIRS pixels are about 1 km wide, too coarse for fine neighbourhood detail. Landsat can add detail.
