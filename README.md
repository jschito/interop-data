# interop-data — INTERLIS models and exercise data

INTERLIS models, transfer files and mapping rules for teaching the interoperability of
geodata: small models that can be read in one sitting, the models of two real federal
inventories, a file with deliberate errors, and executable transformations between pairs
of models.

They are the course files of the learning platform
[interop-platform](https://github.com/jschito/interop-platform), which includes this
repository as its folder `shared_data/`. They work just as well without it.

## Use it without the platform

```bash
git clone https://github.com/jschito/interop-data.git
cd interop-data
java -jar ilivalidator.jar --modeldir ".;http://models.interlis.ch/" exercise_data/Ilitown.xtf
java -jar ilivalidator.jar --modeldir ".;http://models.interlis.ch/" exercise_data/KGS_with_errors.xtf   # reports 6 errors, on purpose
```

| Folder | Content |
| --- | --- |
| `*.ili` | The models. They lie in the root, where the INTERLIS tools look for them |
| [`exercise_data/`](exercise_data/README.md) | Transfer files of the exercises |
| [`interlis_test_data/`](interlis_test_data/README.md) | Official test datasets for INTERLIS tools |
| [`umlt/`](umlt/README.md) | Semantic mappings between models, solutions included |
| [`mddtwr/`](mddtwr/README.md) | Complete transfer chains from one GIS format to another |

Where these notes say `shared_data/`, they mean this repository; paths beginning with
`backend/`, `docs/` or `scripts/` are in interop-platform.

## Coordinates: LV95, and LV03 on purpose

The Swiss data is in the current reference frame **LV95** (EPSG:2056), with these
exceptions. They are in the old frame **LV03** (EPSG:21781) **on purpose**; please do not
convert them:

| Files | Why LV03 |
| --- | --- |
| `Beispiel_GINA_Model.ili`, `exercise_data/zplA.xtf` | Source of Exercise F.3. The conversion to LV95 is part of the task |
| `Simplified_GINA_Model.ili`, `exercise_data/F4_Simplified_GINA_Model_input.xtf`, `mddtwr/zones_lv03.gpkg` | Source of Exercise F.4 and of its transfer chain. The solutions shift the coordinates by 2 000 000 / 1 000 000 m; data already in LV95 would be shifted twice |
| `exercise_data/ILIGML_example.gml` | Only labelled as LV03: small sample coordinates, as published with the specification |

## The two federal inventories

Some exercises work with the inventories of cultural property (KGS) and of heritage sites
(ISOS). **They are not in this repository**: they belong to two federal offices, are updated
regularly and can be downloaded from the federal geodata service without a login. The
platform does that for you (page *Federal data*). Without the platform:

| | Download | Unpack into | Rename to |
| --- | --- | --- | --- |
| KGS | [kulturgueter_2056.xtf.zip](https://data.geo.admin.ch/ch.babs.kulturgueter/kulturgueter/kulturgueter_2056.xtf.zip) | `KGS_2056/` | `KGS_PBC_V2_2.xtf`, `KGS_PBC_Catalogues_V2_2.xml` |
| ISOS | [bundesinventar-schuetzenswerte-ortsbilder_2056.xtf.zip](https://data.geo.admin.ch/ch.bak.bundesinventar-schuetzenswerte-ortsbilder/bundesinventar-schuetzenswerte-ortsbilder/bundesinventar-schuetzenswerte-ortsbilder_2056.xtf.zip) | `ISOS_2056/` | `ISOS_V2.xtf`, `ISOS_Catalogues_V2.xml` |

The names inside the ZIP files carry the date of the release; the example lists use the
fixed names above.

Whoever downloads the data is bound by the terms of the office it belongs to:

- **KGS** — © Federal Office for Civil Protection (BABS). The geodata service states no open
  licence, only the [general terms of the federal administration](https://www.admin.ch/gov/en/start/terms-and-conditions.html).
- **ISOS** — © Federal Office of Culture (BAK), Bern.
  [opendata.swiss, category "terms_by_ask"](https://opendata.swiss/en/terms-of-use/#terms_by_ask):
  name the source; **commercial use needs the permission of the Office**.

## Whose data it is

**There is no single licence.** Every model and dataset belongs to whoever made it and is
subject to their terms; the tables below say who that is, file by file. Only what was
[written for the platform](#written-for-this-platform) is under the
[MIT licence](LICENSES/MIT.txt). If you reuse a file, take its line with you.

### Official models and data

| Files | From | Terms |
| --- | --- | --- |
| `ISOS_V2.ili` | Federal Office of Culture (BAK) — model of the ISOS inventory, from `models.geo.admin.ch/BAK/` | © Federal Office of Culture, Bern; as published in the model repository of the Confederation |
| `KGS_PBC_V2_2.ili` | Federal Office for Civil Protection (BABS) — model of the KGS inventory, from `models.geo.admin.ch/BABS/` | © Federal Office for Civil Protection; as published in the model repository of the Confederation |
| `RoadsSimple.ili`, `interlis_test_data/*` | interlis.ch / KOGIS — official test datasets for INTERLIS tools | As published on interlis.ch; no licence is stated with the downloads |
| `mddtwr/farm_shops_zurich_shp.zip` | City of Zurich, open data (`stzh.poi_bauernhofladen_view`) | **CC0**; attribution recommended: "Quelle: Stadt Zürich" |

### Course material of third parties

| Files | From | Terms |
| --- | --- | --- |
| `Beispiel_GINA_Model.ili`, `Fallbeispiel.ili` | Claude Eisenhut, Eisenhut Informatik AG — INTERLIS course, module 1, task 8 | © Claude Eisenhut, Eisenhut Informatik AG — from the INTERLIS course, used with kind permission (given in December 2026 for publication with the platform), for teaching and learning. Not under the MIT licence; for any other use, ask the author |
| `ILIGML_example_INTERLIS_1.ili`, `ILIGML_example_INTERLIS_2.ili`, `exercise_data/ILIGML_example.gml` | Example of the specification "INTERLIS 2 – GML 3.2 Mapping" (C. Eisenhut, 2010, interlis.ch) | As published with the specification |

### Course material of "Interoperability of GIS" (ETH Zurich)

Models with `AT "http://www.gis.ethz.ch"` and their data are the exercise material of the
course at the Institute of Cartography and Geoinformation of ETH Zurich. The course has
used them ever since, and they were handed down from one lecturer to the next; who wrote
each of them could not be established. They are therefore published under the name of the
course they belong to:

> Source: ETH Zurich, Institute of Cartography and Geoinformation, course
> "Interoperability of GIS".

They are free to use for teaching and learning with that credit — but **not under the
MIT licence**, which covers only the material written for the platform.

**Did you write one of these models or datasets?** Please open an
[issue](https://github.com/jschito/interop-data/issues): you will be named here, or the file will be removed,
whichever you prefer.

| Files | What |
| --- | --- |
| `Ilitown.ili`, `exercise_data/Ilitown.xtf`, `Citymap.ili`, `CantonMap.ili` | Series C, Y and O |
| `basic_data_set.ili`, `basic_data_set_ili1.ili`, `exercise_data/basic_data_set.itf` | Series C |
| `Example_ILIGML.ili` | Series C — the specification's example model, reworked with English names |
| `Police_Buildings.ili`, `Police_Buildings_Target.ili`, `Zone_Plan.ili`, `exercise_data/Police_Buildings_Data.xml` | Series E and F — the English version of the GINA example above |
| `Simplified_GINA_Model.ili`, `Target_Model.ili`, `exercise_data/F4_Simplified_GINA_Model_input.xtf`, `mddtwr/zones_lv03.gpkg` | Series F — derived from the GINA example above |
| `exercise_data/zplA.xtf` | Series F — the zone-plan data to `Beispiel_GINA_Model.ili`. It reached the course together with the INTERLIS course material; who produced the data could not be established |

### Written for this platform

Free to reuse under the [MIT licence](LICENSES/MIT.txt), like the software.

| Files | What |
| --- | --- |
| `Camp_Register.ili`, `Tourism_Map.ili`, `exercise_data/Camp_Register.xtf`, `umlt/Camp_Register_to_Tourism_Map.ilit` | Demo of the semantic transformation. **Synthetic**: the campsites and operators are invented |
| `Cultural_Heritage_Points.ili` | Target model for the KGS and ISOS mappings |
| `Farm_Shops_ZH.ili`, `Farm_Shop_Guide.ili`, `mddtwr/Farm_Shops_ZH_to_Farm_Shop_Guide.ilit` | Models and mapping of the farm-shop example (the data is the City of Zurich's) |
| `exercise_data/KGS_with_errors.xtf` | Hand-written, deliberately faulty file for the validation exercise; invented objects in the structure of the official KGS model |
| `umlt/*.ilit`, `umlt/examples.json`, `mddtwr/examples.json` | Demo mapping rules and the example lists |
| `umlt/solutions/*.ilit` | **Exercise material: the solutions of the course exercises**, as UMLT mappings. Written with the help of generative AI and checked by executing them — see [`umlt/README.md`](umlt/README.md) |

## Your own models in the platform

The platform works without any of the third-party course material: fork this repository,
remove the files and their entries in `umlt/examples.json` and `mddtwr/examples.json`, add
your own models and data the way [`umlt/README.md`](umlt/README.md) describes, and point
the submodule `shared_data/` of the platform to your fork. The official models resolve from
`models.interlis.ch` and `models.geo.admin.ch` at run time.

Contributions are welcome if you may publish them: open a pull request that adds the file
and its line in the tables above, with the owner and the terms. No personal data.
