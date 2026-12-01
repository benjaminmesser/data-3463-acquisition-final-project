# Calgary historical orthophoto tiles

Aerial imagery of Calgary for five years — **1924–26, 1953, 1984, 2005, 2025** — downloaded from the
City of Calgary's public imagery tile services (the same services behind
[Calgary Imagery](https://maps.calgary.ca/calgaryimagery/)).

## Copyright and licence

**The imagery in this folder is not covered by this repository's Apache 2.0 licence.**

- Imagery © The City of Calgary.
- Some years are also credited to other organizations — in this folder, **1984 © Foto Flight Surveys**.
- Credits per year, as listed by each service:

  | Year | Credit |
  |---|---|
  | 1924–26 | The City of Calgary, Natural Resources Canada |
  | 1953 | The City of Calgary, The University of Calgary |
  | 1984 | Foto Flight Surveys, The City of Calgary |
  | 2005 | City of Calgary |
  | 2025 | City of Calgary |
- Included for **academic, non-commercial use** as part of a DATA 3463 course project.
- See the City of Calgary [terms of use](https://www.calgary.ca/general/terms-of-use.html). For any other use,
  contact the City's Geospatial Business Solutions team (GBS@Calgary.ca).

## Contents

```
calgary_satellite_image_data/
├── calgary_tiles.gpkg       all tiles from all years in one GeoPackage (SQLite) table
├── coverage_by_year.png     map of each year's coverage
└── <year>/                  1924_26, 1953, 1984, 2005, 2025
    ├── index.csv            one row per tile: file, z/x/y, bounds (EPSG:3857 and lon/lat)
    ├── missing.txt          tiles the server had no image for (2025 only)
    ├── z16_x<col>_y<row>.jpg  256x256 image tile
    ├── z16_x<col>_y<row>.jgw  world file (position, for GIS software)
    └── z16_x<col>_y<row>.prj  coordinate system (Web Mercator, EPSG:3857)
```

- Zoom level 16: each pixel ≈ 1.5 m and each tile ≈ 384 m × 384 m on the ground.
- Tile `x`/`y` numbers form one grid shared by every year, so the same filename in two
  year folders shows the same patch of ground.
- `blank` column in the GeoPackage: `1` for solid white/black filler tiles outside the photographed area.
- `path` column in the GeoPackage is relative to this folder (e.g. `1953/z16_x12001_y21925.jpg`).

## Quick start

```python
from pathlib import Path
import geopandas as gpd

folder = Path("calgary_satellite_image_data")
gdf = gpd.read_file(folder / "calgary_tiles.gpkg")
gdf = gdf[gdf.blank == 0]                       # drop filler tiles
gdf["full_path"] = [folder / p for p in gdf.path]
```
