# bg-ekatte-lib

Bulgaria's settlements with their EKATTE codes, ready to load as tables. EKATTE is the national classification of
settlements, kept by the National Statistical Institute (НСИ).

**На български:** Населените места в България с кодовете им по ЕКАТТЕ, готови за зареждане като таблици. ЕКАТТЕ е
националният класификатор на населените места, поддържан от НСИ.

## What is inside · Какво има вътре

Data from January 2023, in `data/processed/v20230131/` · Данни от януари 2023 г.

| File · Файл | Contents | Съдържание |
|---|---|---|
| `ekatte.pq` | 5,256 rows: code, name in Bulgarian and English, oblast, municipality, NUTS regions | 5256 реда: код, име на български и английски, област, община, райони по NUTS |
| `ekatte_geo.feather` | 5,302 rows: code and map extent (bounding box, WGS 84) | 5302 реда: код и обхват на картата (ограждащ правоъгълник, WGS 84) |

```python
import geopandas as gpd
import pandas as pd

settlements = pd.read_parquet("data/processed/v20230131/ekatte.pq")
extents = gpd.read_feather("data/processed/v20230131/ekatte_geo.feather")
```

The code is a number in the first file and five-digit text in the second. To join them ·
Кодът е число в първия файл и текст с пет цифри във втория. За да ги свържете:

```python
settlements["ekatte"] = settlements["ekatte"].astype(int).astype(str).str.zfill(5)
joined = extents.merge(settlements, on="ekatte")
```

## Data sources · Източници

- official ekatte source -> https://www.nsi.bg/nrnm/ekatte/index
- ekatte geospatial sources:
  - github repo -> https://github.com/justinelliotmeyers/BULGARIA_2018_EKATTE

- other sources:
  - parcels Bulgaria 2015 -> https://revolutionarygis.wordpress.com/2015/08/11/bulgaria-parcel-shapefile-data/

## Maps · Карти

Boundaries in the source coordinates · Граници в изходните координати

![Settlement boundaries](./data/processed/v20230131/srs_ekatte.png "BG Geo")



Boundaries in WGS 84 · Граници в WGS 84

![Settlement boundaries in WGS 84](./data/processed/v20230131/wgs84_ekatte.png "WGS84 BG Geo")



Map extents · Обхвати на картата

![Map extents](./data/processed/v20230131/wgs84_ekatte_ext.png "WGS84 BG Ext")


