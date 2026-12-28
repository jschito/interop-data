# Examples for the page "Full MDDTWR"

The whole chain of the model-driven data transfer with restructuring, from a GIS format to
a GIS format: original dataset --D--> XTF --check--> UMLT (E) --> XTF --check--> --D--> format.
Each entry of `examples.json` names all four things a user has to provide — the original
dataset, the source model, the target model, the mapping rules — plus the import rules
(layer -> class, field -> attribute) where the names differ, and an output format.

| File | What it is |
| --- | --- |
| `farm_shops_zurich_shp.zip` | `stzh.poi_bauernhofladen_view` as a zipped shapefile — the data of Exercise F.2. **Stadt Zürich, CC0** (metadata: "Quelle: Stadt Zürich" recommended) |
| `Farm_Shops_ZH_to_Farm_Shop_Guide.ilit` | Mapping rules of the farm-shop example; models `../Farm_Shops_ZH.ili`, `../Farm_Shop_Guide.ili` (written for this example, compiled with ili2c 5.6.6) |
| `zones_lv03.gpkg` | The data of Exercise F.4 (`input.xtf`) as a GeoPackage with the layers `construction_zone` and `construction_zone_geom`, LV03 — derived with the platform's own export, so layer and field names equal the model's |

Both examples were run end to end with `scripts/run_mddtwr_local.py` and validate at both checks.
