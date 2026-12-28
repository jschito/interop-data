# Interoperability-course exercise data

Input transfer files for the ETH "Interoperability of GIS" exercises, mounted read-only into
the worker as course material and offered as course datasets on the INTERLIS and validation
pages.

| File | Model | Used in |
| --- | --- | --- |
| `basic_data_set.itf` | `basic_data_set.ili` (in `shared_data/`) | Ex_C.3 — ITF interpretation |
| `ILIGML_example.gml` | `ILIGML_example_INTERLIS_2.ili` (in `shared_data/`) | Ex_C.5 — INTERLIS-GML import |
| `Ilitown.xtf` | `Ilitown.ili` (in `shared_data/`) | **Ex_Y.1–Y.3 — given input.** Also the reference solution of Ex_C.4 (see the note below) |
| `Police_Buildings_Data.xml` | `Police_Buildings.ili` (in `shared_data/`) | **Ex_F.3 — given input**, as shipped in `Ex_F\Exercise_F_Data\Exercise_F3_…_2008_Original` (an XTF despite the `.xml` suffix). Also the source data of **Ex_E.2** on the page *Semantic transformation* |
| `F4_Simplified_GINA_Model_input.xtf` | `Simplified_GINA_Model.ili` (in `shared_data/`) | **Ex_F.4 — given input** (`input.xtf` of `Exercise_F4_Simplified_Model`, renamed: the folder is flat). Target model `Target_Model.ili` |
| `zplA.xtf` | `Beispiel_GINA_Model.ili` (in `shared_data/`) | **INTERLIS course (C. Eisenhut), Module 1, task 8** — the German original of F.3; identical to the 2017 variant in Ex_F. Target model `Fallbeispiel.ili`. Source: ETH Zurich, course "Interoperability of GIS"; who produced the data could not be established |
| `Camp_Register.xtf` | `Camp_Register.ili` (in `shared_data/`) | Demo of the page *Semantic transformation*. **Synthetic** (see below) |
| `KGS_with_errors.xtf` | `KGS_PBC_V2_2.ili` (in `shared_data/`) | The validation exercise: a hand-written file with **deliberate errors** (see below) |

The matching INTERLIS models live at the root of `shared_data/` so `ili2pg` and
`ilivalidator` resolve them via `--modeldir` (course material first, then
`models.interlis.ch`). Custom teaching models — `Ilitown.ili`,
`Police_Buildings*.ili`, `Zone_Plan.ili`, `Citymap.ili`, `CantonMap.ili`,
`Simplified_GINA_Model.ili`, `Target_Model.ili`, `Beispiel_GINA_Model.ili`, `Fallbeispiel.ili`,
`basic_data_set*.ili`, `ILIGML_example_INTERLIS_*.ili`,
`Example_ILIGML.ili` — are not published on `models.interlis.ch`, so they must be
bundled here.

## Synthetic data

`Camp_Register.xtf` describes **nothing real**: the campsites and operators are invented, and
the coordinates merely lie inside the coordinate domain of the model. It exists so that the demo
mapping can be executed and not only drawn. It stores surfaces the INTERLIS 1 way — boundary
lines in one class, a label point in another — which is what the transformation has to undo.

It is generated, not typed: `python scripts/make_transform_example_data.py` writes it, with
shared borders written once and rings closed. Change the script, not the file, and validate
afterwards (`ilivalidator --modeldir shared_data <file>`). It validates with ilivalidator
1.14.9 and 1.15.0.

Until 2026-11-20 E.2 had its own synthetic `Police_Buildings.xtf` and a model of the same name
with snake_case classes. Both are gone: E.2 and F.3 now share the F.3 model and its real data.
The script still writes a small synthetic Police_Buildings file, but into
`backend/tests/fixtures/umlt/` — it is test data, not course material.

## The `Ilitown.xtf` double role

`Ilitown.xtf` is **the solution** of exercise C.4 ("write an INTERLIS 2 XTF file of Ilitown")
and **the given input** of exercise series Y ("Python goes INTERLIS"), which parses and
transforms it. Series Y hands it out in `Ex_Y\Exercise_Y_Data`, so it is public course
material by the time Y runs.

Consequence for the schedule: it is a course dataset here, which means anyone with a platform
account can select it. **Series C runs in week 7, series Y in week 9** — so C.4 is due before
the file becomes reachable through Y. If that order ever changes, remove the file from this
folder until C.4 has been handed in.

Exercise solution files other than this one are deliberately left out.

## `KGS_with_errors.xtf` — the validation exercise

A **deliberately faulty** transfer file for the model `KGS_PBC_V2_2`. It is written by hand,
about 100 lines long and holds seven objects — small enough to be read completely in class,
large enough to show six different kinds of model violation. (Until 2026-11-21 it was
`shared_data/uebung/kgs_uebung_fehlerhaft.xtf`.)

Use: **Validation** → *Course dataset* → `exercise_data/KGS_with_errors.xtf` → *Validate*.

| TID | Built-in error | Model rule |
| --- | --- | --- |
| `KGS_NR90001` | none — the reference object | — |
| `KGS_NR90002` | `Beschreibung` is missing | `Beschreibung : MANDATORY TEXT*1000` |
| `KGS_NR90003` | `Beschreibung` is missing (**same kind of error as 90002**) | likewise |
| `KGS_NR90004` | `KGS_Kategorie` has the value `C` | `MANDATORY (A (A, verstaerkter_Schutz), B)` |
| `KGS_NR90005` | `Objekt_Nr` is `99999` | `Objekt_Nr : MANDATORY 1 .. 89999` |
| `KGS_NR90006` | `Punktkoordinate` is missing | `MANDATORY GeometryCHLV95_V1.Coord2` |
| `IMG90001` | neither `Fotograf` nor `Copyright` | `MANDATORY CONSTRAINT DEFINED (Fotograf) OR DEFINED (Copyright)` |

Expected: **6 errors** and nothing else. The attribute names are German because they are those
of the official model.

**Why 90002 and 90003 repeat each other.** Both objects have the same error, so the report
shows them as **one** kind of error with the count 2 — not as two problems. That is the
didactic point: the same error on 200 objects is *one* thing to fix, usually in the
transformation rules rather than in the single object. `Beschreibung` and `Punktkoordinate`
are both missing, but they are grouped **separately**: different attributes are different
corrections.

**A warning that came and went.** In August 2026 the report also showed `broken version chain`
for `Schutzbauten_V1_1`, a model of the public repository — not an error in this file. By
2026-11-21 the repository was fixed and the warning gone. Worth mentioning in class: the model
repository is versioned too, and an untidy version chain shows up at the receiver, not at the
sender.

**Points for discussion in class.**

1. None of these errors would have been noticed in a shapefile or GeoJSON. Why not? What
   does a conceptual model check that a file format cannot?
2. `Objekt_Nr 99999` is a perfectly plausible number. The rule `1 .. 89999` is in the model —
   who decides such a thing, and how does one recognise the intention behind it?
3. The `MANDATORY CONSTRAINT` on `KGS_Image` asks for a photographer **or** a copyright. This
   rule could also be checked in a processing script. What is gained by having it in the
   model instead?

**When changing the file.** It is a test fixture as well. The checked-in ilivalidator output is
`backend/tests/fixtures/ilivalidator_1_15_0_broken.log` (and `…_stdout.log`), and
`backend/tests/test_validation_parser.py` checks that exactly these six errors are found and
grouped correctly. Whoever changes the file regenerates the log:

```bash
docker run --rm -v "$PWD/shared_data:/material:ro" <worker-image> \
  java -jar /opt/ilivalidator/ilivalidator.jar \
  --modeldir "/material;http://models.interlis.ch/" \
  /material/exercise_data/KGS_with_errors.xtf
```

Careful when extending it: an exercise file that **also** fails for unintended reasons teaches
the wrong thing. The first version of this file had three unwanted errors (object numbers
outside the domain, a missing `Objektart`, a missing relationship on the image) — only the real
validation run made them visible.
