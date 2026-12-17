# topojson

Boundary files for web mapping: the North West and South West regions of Cameroon at three admin levels, plus Africa and world layers.

Use them directly in D3, Leaflet or Mapshaper. TopoJSON files are smaller than GeoJSON because shared borders are stored only once.

## Cameroon – North West and South West

| File | Level | Format | Features | Key fields |
| --- | --- | --- | --- | --- |
| `nwsw_reg.json` | Region (ADM1) | TopoJSON, object `nwsw_reg` | 2 | `ADM1_EN`, `ADM1_FR` |
| `nwsw_dept2.json` | Department (ADM2) | TopoJSON, object `nwsw_dept` | 13 | `ADM2_EN`, `ADM2_FR` |
| `nwsw.json` | Subdivision / arrondissement (ADM3) | TopoJSON, object `nwsw` | 65 | `ADM3_EN`, `ADM3_FR` |
| `department.geojson` | Department (ADM2) | GeoJSON | 13 | `ADM2_EN`, `ADM2_FR`, `ADM2_PCODE` |
| `arrondissement.geojson` | Subdivision (ADM3) | GeoJSON | 65 | `ADM3_EN`, `ADM3_FR`, `ADM3_PCODE` |

## Africa and world

| File | Content | Format | Features |
| --- | --- | --- | --- |
| `africa.geojson` | African countries with WHO region | GeoJSON | 55 |
| `africa_loi.topojson` | African countries with WHO region | TopoJSON | 55 |
| `afrique.json` | African countries | TopoJSON, object `afrique` | 59 |
| `monde.json` | World countries | TopoJSON, object `monde` | 257 |
| `africa.json`, `africa_formated.json`, `AfricaLayer_Formated.json`, `AfricaLayer_ToJS.json` | African countries | Esri JSON (ArcGIS export) | – |

Country files carry `ADM0_NAME`, `WHO_REGION` and, in most cases, `ISO_2_CODE`.

## Quick start

**D3 (v7) with topojson-client**

```js
const topo = await d3.json("nwsw_dept2.json");
const depts = topojson.feature(topo, topo.objects.nwsw_dept);
```

**Leaflet**

```js
fetch("department.geojson")
  .then(r => r.json())
  .then(data => L.geoJSON(data).addTo(map));
```

**R (sf)**

```r
library(sf)
depts <- st_read("department.geojson")
```

To convert the Esri JSON files to GeoJSON, use `ogr2ogr -f GeoJSON out.geojson africa.json` (GDAL).
