# Official INTERLIS test datasets

Published by interlis.ch / KOGIS for testing INTERLIS tools, offered here as course datasets
on the **Validation** page (added 2026-11-21). File names are as published;
the folder names are ours.

| Folder | Published as | Files | Model(s) |
| --- | --- | --- | --- |
| `base_models_2012/` | Testdatensatz_Basismodelle_20120126 | `AdministrativeUnits_V1.xtf`, `AdministrativeUnitsCH_V1.xtf`, `CHBaseEx_LakeNames_V1.xtf`, `CHBaseEx_MapCatalogue_V1.xtf` | CHBase, from models.geo.admin.ch |
| `roads_simple_2016/` | Testbeispiel_20160812 | `RoadsSimple.xml` | `RoadsSimple.ili` — in the root of `shared_data/`, where the validator looks for models |
| `symbology_2015/` | test23_20150413 | `StandardSymbology.xml` | `StandardSymbology`, from models.interlis.ch |

All six validate with ilivalidator 1.15.0 (the platform's) as they are.

**Left out, because they do not validate as published** (checked 2026-11-21) — an error the
students did not make would teach the wrong thing:

- `Test23*.xml` (test23_20150413): `Test23_erweitert.ili` no longer compiles with ili2c 5.6
  (an extended attribute weakens a cardinality), the French variants need models that are not
  published, and `Test23_gr.xml` violates its own `TextPos` constraints.
- `CHBaseEx_Sewage_V1.xtf`, `CHBaseEx_WaterNet_V1.xtf`: 3D coordinates where the published
  model now has 2D ("Wrong COORD structure, C3 not expected").
- `CHBaseEx_SewageCatalogue_V1.xtf`: its model is not published.

