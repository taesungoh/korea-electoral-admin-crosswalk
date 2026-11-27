# 261126_claude_admin — 국회의원 선거구 × 행정동 (16th–21st congress)

Folder: `code/administrative_unit/261126_claude_admin/`. Technical details and every decision:
`geo/METHODS.md`. Last updated 2026-11-27.

---

## 1. Files to use for the analysis

All under `geo/output/`. Keys: `emdcd` (행안부 10-digit), `survey_code` (business-survey key:
emd7+"0" up to 2021, emd8 from 2022), `seat_id` (= `ID` of the district tables), `lineage_id`.

| Need | File | Unit / key columns |
|---|---|---|
| **Main panel**: which seat each 행정동 belongs to, every year, with redistricting flags | `redistricting/emd_legyear_redistricting.csv` | legislative year `ly` × 행정동 → `seat_id`, `congress`, `share`, `split`, `seats`, `seat_label`, `seat_redistricted`, `lineage_id`, `unit_status`, `survey_code`, lineage (`change_type`, `prev_units`) |
| Same panel without redistricting columns | `annual/emd_legyear_district.csv` | as above |
| Area-weighted allocation of 행정동 data to seats (for split 행정동) | `annual/emd_legyear_district_pieces.csv` | `ly` × 행정동 × seat piece, `share` |
| District polygons (maps, spatial joins) | `shapefiles/cd{16..21}_{table}_districts.shp`, all in `shapefiles/districts_all.gpkg` | one polygon per seat, EPSG:5179 |
| Seat-level redistricting per transition | `redistricting/redistricting_seats.csv` | new seat: `core_old`, overlap `j_n`/`j_area`, `label`, `redistricted`, `lineage_id` |
| Old seat → new seat crosswalk (shares) | `redistricting/redistricting_seat_pairs.csv` | old seat × new seat: shared 행정동 / area, shares of each |
| What happened to each old seat | `redistricting/redistricting_old_seats.csv` | `fate`: continued / continued_and_split / split_up / absorbed |
| 행정동 status at each transition | `redistricting/redistricting_units.csv` | old seat, new seat, `unit_status` |
| District identity across terms (fixed effects) | `redistricting/district_lineage.csv` | congress × seat → `lineage_id` |

Unit of time — **legislative year** `ly` = June 1 of Y to May 31 of Y+1. Terms start May 30, so
each ly lies in one congress: ly 2000–03 → 16th, 2004–07 → 17th, 2008–11 → 18th, 2012–15 → 19th,
2016–19 → 20th, 2020–23 → 21st. The April election falls in the last ly of each term
(`election_in_ly`, `ly_in_term` = 4); winners appear from the next ly. The 행정동 layer of ly Y is
that of Dec 31 of Y (business-survey date). Economic data used to explain the election in ly t
should end at or before Dec 31 of t.

Main column meanings (full list in the script headers):
- `seat_id`: seat holding the largest share of the 행정동's area; `split` = 2+ seats each ≥ 5 %;
  `seat_id = "__unresolved__"`: 2020 화성 봉담읍 (the law splits it by 리).
- `seat_label` (seat vs. previous term): `unchanged`, `renamed` (identical 행정동, new name) = not
  redistricted; `boundary_adjusted`, `split`, `merged`, `reorganised` = redistricted.
- `unit_status` (행정동 vs. previous term): `unchanged_district`, `district_redrawn` (its district
  continues but borders changed), `moved_district` (moved to another district), `unresolved`;
  empty for the 16th congress (no 15th map).
- `lineage_id`: same district across terms while composition overlap ≥ 0.80.

## 2. What was done (process summary)

1. **District tables** (this folder, `*-Congressional district.csv`): 국회의원지역선거구구역표 of
   2000, 2004, 2008, 2012, 2016, 2020 transcribed from the law appendices (source checks in
   `source_check_<year>.md`).
2. **District maps** (`geo/g0_district_shapefiles.py`): each law item matched to 행정동 of
   vuski/admdongkor (boundary version just before/after the election, the one with fewer unmatched
   items; 2012 pinned to 20121210 for 세종). Matching handles spacing, 제N동, middle dots, compound
   names, old spellings (정릉/정능), 읍↔면, split names (금호동 → 금호1·2동), 출장소, "(…제외)"
   exclusions; neighbour versions and area overlap place renamed or new 동. Manual decisions:
   `geo/manual_item_map.csv` (세종 2012, 파주 장단면). Result: every seat built
   (227/243/245/246/253/253); only 2020 화성 봉담읍 unresolved. 2020 check vs. OhmyNews map:
   245/253 seats IoU ≥ 0.99.
3. **Annual panel** (`geo/g0c_annual_emd_district.py`): each year's 행정동 layer overlaid on the
   map of the congress in office, so renamed / split / merged 행정동 inherit their seat through
   geography; lineage vs. previous year recorded.
4. **Redistricting** (`geo/g0e_redistricting.py`): consecutive maps compared on the same 행정동
   layer (no digitising noise, names ignored). Seats redistricted: 16→17 79/243, 17→18 18/245,
   18→19 24/246, 19→20 102/253, 20→21 40/253 (big waves 2004 and 2016 = Constitutional Court
   population rulings).
5. **Figures**: `g0b_plot_districts.py` (`maps/`), `g0d_plot_legyear.py` (`annual/plots/`),
   `g0f_plot_redistricting.py` (`redistricting/plots/`).

Run order (from `code/`, environment `kgeo`: `conda activate kgeo`):
```
bash administrative_unit/261126_claude_admin/geo/run_all.sh
```
or one by one: `g0` → `g0b` → `g0c` → `g0d` → `g0e` → `g0f` (all in `geo/`). Overlays are
cached in `geo/cache/` and `geo/output/annual/cache/`.

## 3. Known limits

- 22nd congress (2024 law) not built → no ly 2024+.
- 2000 분당갑/을 least certain (law uses pre-1996 동 names; 불정동, 신기동 in no layer).
- 행정동 count is the population proxy in the redistricting overlap; population by 행정동 would be better.
- Split 행정동 (0–17 per year) are mostly 5–10 % slivers from digitising differences; real ones
  (e.g. 세종 반곡동 2022) are listed in `annual/plots/split_units.csv`.
- `geo/output/tables/cd17a_*` are leftovers of the dropped 2007 table; a full re-run of `g0`
  deletes them.

## 4. District tables (source data)

| Congress | File | Source | Seats |
|---|---|---|---|
| 16 | 2000_16-Congressional district.csv | data/04_congressional_district/01_changes/district-2000-2-16.pdf | 227 |
| 17 | 2004_17-Congressional district.csv | district-2004-3-12.pdf | 243 |
| 18 | 2008_18-Congressional district.csv | 공직선거법 일부개정법률안(위원회안) 의안번호 8269, 2008.2.22, 별표 1 (enacted as 법률 제8879호, 2008.2.29) — https://www.nara.go.kr/upload/namo/files/000027/178269.pdf | 245 |
| 19 | 2012_19-Congressional district.csv | district-2012-2-29.pdf | 246 |
| 20 | 2016_20-Congressional district.csv | district-2016-3-3.pdf | 253 |
| 21 | 2020_21-Congressional district.csv | district-2020-3-11.pdf | 253 |

Columns: `ID, Regions, sido, seat_name, law_date, ID_prev`
- `sido`, `seat_name`: as written in that law (Hangul), without "선거구". `ID` = sido_seat_name.
- `Regions`: the law's 선거구역 text, items separated by ", ", 시군구 prefixes, "일원", "제" and
  parentheses kept as in the law; middle dots written "·".
- `ID_prev`: ID of the same seat in data/04_congressional_district/01_changes/03_congress_district_files_claude.

`congress_district_changes.csv`: the tables stacked (`cd, version, law_date, sido, seat_name, ID,
ID_prev, Regions`). It still contains the 243 rows of `version = 2007_17amended`; the scripts select
tables by `version` and do not use them.

Not used — `2007_17amended-Congressional district.csv` (17th-term table as amended 2007.1.19) was
saved by mistake; its seats are identical to 2004_17 (see `source_check_2007.md`).

Deviations from the printed source (documented in the source_check files): 2000 misprints fixed
(안산시갑 사1동·사2동; 고양시일산구갑 장항1동·장항2동); 2000/2004 시도 written 제주도 as in the laws;
missing commas restored where items ran together in the PDF text layer.

## 5. Folder map

```
261126_claude_admin/
├── README.md                          this file
├── *-Congressional district.csv       district tables (source)
├── congress_district_changes.csv      all tables stacked
├── source_check_<year>.md             transcription checks
└── geo/
    ├── METHODS.md                     methods, decisions, results log
    ├── config.py textmatch.py assign.py geo_utils.py changes.py   shared modules
    ├── manual_item_map.csv            manual 행정동 → seat decisions
    ├── g0_district_shapefiles.py      district maps
    ├── g0b_plot_districts.py          maps of districts
    ├── g0c_annual_emd_district.py     legislative-year panel
    ├── g0d_plot_legyear.py            panel figures
    ├── g0e_redistricting.py           redistricting classification
    ├── g0f_plot_redistricting.py      redistricting figures
    ├── run_all.sh                     runs everything
    ├── g1_/g2_/g3_*.py                earlier pipeline (not used for the outputs above)
    └── output/  shapefiles/ maps/ tables/ annual/ redistricting/
```
