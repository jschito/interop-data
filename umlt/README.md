# UMLT mappings for the page "Semantic transformation"

Transformation models in the textual notation of UMLT (`*.ilit`), plus the list that
offers them on the page.

| File | What it is | Who may load it |
| --- | --- | --- |
| `examples.json` | The entries of the "Start from an example" list: which two models, which source data, which mapping (if any) | — |
| `Camp_Register_to_Tourism_Map.ilit` | Demo mapping on invented data; every construct of UMLT once | everyone |
| `solutions/Police_Buildings_to_Target.ilit` | **Solution of Exercise E.2**, executable | everyone |
| `solutions/Police_Buildings_to_Zone_Plan.ilit` | **Solution of Exercise F.3**, executable; reproduces the object counts of the FME result | everyone |
| `solutions/Simplified_GINA_Model_to_Target_Model.ilit` | **Solution of Exercise F.4**; same 38 zones and types as the FME result, 5 areas differ by 1 m² (rounding) | everyone |
| `solutions/Ilitown_to_Citymap.ilit` | **Solution of Exercise Y.3** (the Python script's rules as UMLT) | everyone |
| `solutions/Ilitown_to_CantonMap.ilit` | **Solution of Exercise O.4**, the vocabulary alignment executed; target model `CantonMap.ili` written for it | everyone |
| `solutions/Beispiel_GINA_Model_to_Fallbeispiel.ilit` | **INTERLIS course (C. Eisenhut), task 8**, German original of F.3; 3928 → 488 objects, valid | everyone |

E.2 and F.3 share one source model, `Police_Buildings.ili` (version 2021-12-09, as shipped
with F.3), and one dataset, `exercise_data/Police_Buildings_Data.xml`. Until 2026-11-20
E.2 had its own model of the same name (snake_case classes) and synthetic data; the two
cannot coexist because ili2c finds a model by its name.

## Solutions

Everything below `solutions/` is the solution of an exercise. Such a file

- is listed in `examples.json` with `"solution": true`, which labels its button
  "Load the solution";
- ends in `.ilit`, which `/api/v1/materials` does not list and no job accepts as input.

**Since 2026-11-20 every example, solutions included, is open to every user.** To withdraw a solution again — say, until an exercise has been handed in — set
`"staff_only": true` on its entry: the route
`GET /api/v1/transform/examples/{key}/mapping` then answers participants exactly as it does
for a key that does not exist, and the list no longer shows it. No restart is needed.

Both are tested (`backend/tests/test_umlt_service.py`).

**The solutions are part of this repository on purpose, and public with it** (decided
2026-12-28). They are exercise material, not reference implementations: each one answers
one exercise of the course, says so in its first comment line, and is offered on the page
under the label "Load the solution". They were written for this platform with the help of
generative AI and checked by executing them — the object counts in the table above are
the result of those runs. Whoever teaches with the platform and wants to hand out an
exercise before its solution uses `"staff_only": true`, as described above, or removes
the file from their copy.

## Adding an example

1. Put the models into `shared_data/` and the source data into `shared_data/exercise_data/`
   — they are ordinary course files.
2. Write the mapping. The quickest way is the page itself: draw it, switch to the tab
   "UMLT text", copy. Save it here, or below `solutions/`.
3. Add an entry to `examples.json`. `"mapping": null` offers the models and the data
   without a mapping — the form an exercise takes.

No restart is needed: the list is read on every request, and `shared_data/` is mounted
into the containers.

## The dialect

The grammar is the published one (Staub 2009, ch. 5.3.3). What an action means, which
functions exist and what is not supported is described in `docs/ARCHITECTURE.md §5.4`
and shown on the page under "Functions".
