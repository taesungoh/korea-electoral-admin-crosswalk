# Historical congressional districts × 행정동: methods and data notes

Folder: `administrative_unit/261126_claude_admin/geo/`
Status: code written and unit-tested on synthetic data (text parsing, unit assignment, change
classification). The geometry steps have **not yet been run** — they need internet access
(admdongkor downloads) and geopandas, which were not available in the session that wrote them.
Run `bash administrative_unit/261126_claude_admin/geo/run_all.sh` from `code/`.

---

## 1. Data sources

| Source | Used for | Notes |
|---|---|---|
| 공직선거법 [별표 1] 국회의원지역선거구구역표, 2000.2.16 / 2004.3.12 / 2008.2.29 / 2012.2.29 / 2016.3.3 / 2020.3.11 (one table per congress 16–21) | which 행정동 form each seat | Transcribed in `../congress_district_changes.csv` (see `../README.md`, `../source_check_*.md`). 2008 table from the bill text 의안번호 8269 (나라기록원), because `district-2008-2-29.pdf` is the 2007-amended 17th-term table. That 2007 transcription (`2007_17amended`) was saved by mistake and is not used; its seats are identical to 2004_17. |
| vuski/admdongkor (https://github.com/vuski/admdongkor), Python package `admdongkor` | 행정동 polygons for every version 1975–2026; 행안부 10-digit code (`emdcd`), 통계청 7/8-digit codes (`emd7`, `emd8`) | Built from 통계청 SGIS boundaries (1975–2015 shapefiles; 2012+ 행안부/통계청 GeoJSON), corrected and extended by the author. MIT licence. Annual versions (YYYY1231) up to 2015, several per year from 2012. EPSG:5179. The repo notes some units do not follow the true 행정동 boundary exactly. |
| OhmyNews 2020 21대 총선 선거구 지도 (`data/04_congressional_district/02_21th_congress_map/2020_21_elec_253.json`) | validation of the 21st reconstruction; official 21st layer in crosswalks (`USE_OHMY_FOR_21`) | Dissolved from admdongkor ver2020 행정동 into the 253 seats; 화성 봉담읍 split by 리 and 용인 동백동 split handled by the authors. |

Not used (and why): NEC 선거통계시스템 "선거구 및 읍면동 현황" — authoritative for election-day
composition but only browsable interactively; POPONG/southkorea-maps 19th–20th district
TopoJSON — usable as an extra validation layer for 2012/2016 if added later.

## 1a. District shapefiles, congress 16–21 (`g0_district_shapefiles.py`, 2026-11-25)

Standalone: `python administrative_unit/261126_claude_admin/geo/g0_district_shapefiles.py`.
Same matching/assignment as step 1, but (i) one table per congress (16–21; the 17th uses
`2004_17`, the mistakenly saved `2007_17amended` was dropped on 2026-11-25 and a full run removes
its old outputs), (ii) picks the boundary version by trying the admdongkor
versions just before and just after the election and keeping the one with
fewer unmatched items — needed because admdongkor has no version between 19951231 and
20001231, so "last version before 2000-04-13" would be the 1995 layer, (iii) writes
`output/shapefiles/cd{key}_{table}_districts.shp` (+ `_unresolved.shp`, `districts_all.gpkg`).
Matching rules added after the first full run (2026-11-25):
* names: `,` and `_` read as the middle dot (두류1,2동, 노원1_2동); synonym 여의동 = 여의도동;
  last-resort "loose" match (두음 variants 정릉/정능, 팔룡/팔용; 읍↔면) and "split_name"
  (law 금호동 = later 금호1동 + 금호2동), both only inside the item's 시군구; split_name runs
  only after the neighbour-version steps, because a law using an older naming scheme
  (2000 분당 수내동/정자동) is not the union of the later numbered 동;
* 출장소 shown as their own 시군구 in 2000 (증평 → 괴산군, 계룡 → 논산시);
* "X 일원(… 제외)" is an exclusion, not a split: units claimed only by that seat are assigned
  (2012 청원군, 공주시);
* 2012 is pinned to version 20121210 (first with 세종시); 세종 seat and 파주 장단면 (2012–2020)
  in `manual_item_map.csv`;
* neighbour versions now y-1, y-2, y-3 (Dec) and y (Dec), y+1 (Jun); after assignment, units still
  unassigned (new 동 not in the law, merged/renamed 동) get the seat holding ≥ 50 % of their area
  when the same law is applied to a neighbour version (status `assigned_neighbor`, method
  `neighbor_area:<version>:<share>`).
* 2020 check against OhmyNews (first full run): 245/253 seats IoU ≥ 0.99; low: 화성병 0.62 /
  화성갑 0.96 (봉담읍 split by 리, expected), 파주을 0.91 (장단면, now fixed), 달서병 0.89
  (두류1,2동, now fixed), 포항남구울릉군 0.97 (not investigated).

Final run (2026-11-25): all tables complete (16–21: 227/243/245/246/253/253 seats); the only
행정동 not in a seat is 2020 화성 봉담읍 (split by 리). Least certain: 2000 분당갑/을 (law uses
pre-1996 동 names; placed via the 1995 layer; 불정동, 신기동 found in no layer).

Note: `geo_utils.version_at` is still "last on/before", so g2/g3 map survey year 1999 to the 1995
layer — worth revisiting there.

## 1b. Legislative-year 행정동 × district panel (`g0c_annual_emd_district.py`)

Unit: legislative year × 행정동, legislative year Y = June 1 Y – May 31 Y+1. Terms start May 30 of
the election year, so each legislative year lies inside one congress (ly 2000–03 → 16th, 2004–07 →
17th, 2008–11 → 18th, 2012–15 → 19th, 2016–19 → 20th, 2020–23 → 21st) and election years are
not double counted; the April election of Y+1 falls in the term's last ly (`election_in_ly`,
`ly_in_term` = 4). The admdongkor version on/before Dec 31 of Y (inside the ly, and the
business-survey reference date) is overlaid on that congress's map. ly 2024+ (22nd congress) is not
covered because its table is not built. Each 행정동 gets the seat holding the largest share of its area;
`split=True` when 2+ seats each hold ≥ 5 %. Renamed / split / merged 행정동 therefore inherit
their seat through geography, not codes. Lineage vs. the previous year (`changes.classify`) is
kept in `change_type`, `prev_units`; `prev_seat` / `seat_changed` compare with the previous
legislative year of the same congress (empty in a term's first ly, so redistricting is not counted). Units with no overlap (islands
or coastline digitised differently) get the nearest seat (`method=nearest`). Outputs in
`output/annual/`; overlays cached in `output/annual/cache/`.

## 1c. Redistricting (`g0e_redistricting.py`, figures `g0f_plot_redistricting.py`)

Per transition (16→17 … 20→21) the 행정동 layer of the new term's first legislative year is assigned
to the old and the new map (largest area share), so both maps are compared on identical units.
Each new seat is compared with its core old seat (most shared 행정동): overlap J = min(Jaccard by
행정동 count, Jaccard by area). Labels: unchanged / renamed (identical composition, J ≥ 0.999,
not redistricted), boundary_adjusted (0.80 ≤ J < 0.999), split (≥ 90 % inside one old seat that was divided), merged
(2+ old seats almost whole), reorganised (rest). 행정동 status: unchanged_district,
district_redrawn (its district continues but borders changed), moved_district (its new seat's core
is another old seat), unresolved. Lineage IDs continue while J ≥ 0.80. 행정동 count is used as a
rough population proxy; with population by 행정동, a population Jaccard could replace it.
First run (2026-11-25): overlap is bimodal (J = 1 or < 0.9); the only seat between 0.95 and 1 was
2020 순천시광양시곡성군구례군을 (순천 해룡면 added, J = 0.966), a real change, so the "same" threshold
was set to 0.999. Seats redistricted: 16→17 79/243, 17→18 18/245, 18→19 24/246, 19→20 102/253,
20→21 39/253 (40 after the threshold change).
Outputs in `output/redistricting/` (seats, old-seat fates, seat-pair crosswalk, units, lineage,
and the legislative-year panel with seat_label, seat_redistricted, lineage_id, unit_status).

## 2. Step 1 — district polygons per cycle (`g1_build_district_shapes.py`)

1. **Boundary version**: the last admdongkor version on or before election day
   (2000-04-13 → 19991231, 2004-04-15 → 20031231, 2008-04-09 → 20071231, 2012-04-11, 2016-04-13,
   2020-04-15 → the corresponding 2012+ versions). The laws were passed 1–2 months before the
   election, so these versions are the closest available to the names the laws use.
2. **Text matching** (`textmatch.py`), same rules as `01_admin_cd_match.R`:
   province by code; 시군구 tokenised from the seat name and from item prefixes, carried forward
   to following items; "OO 일원" = whole 시군구; 일반구 written with or without the city;
   normalised names (spaces, middle dots, "제" before digits); compound names (중계2·3동 ↔ 중계2동
   + 중계3동); dotless equality (산미분장동 = 산·미·분·장동).
3. **Neighbour-version fallback**: an item not found in the election-date version is looked up in
   the Dec version of the year before and of the election year; the unit found there is mapped
   back onto election-date units whose area lies ≥ 50 % inside it (`neighbor_version:<v>`).
4. **Assignment without forcing** (`assign.py`): every 행정동 of the version gets one status —
   `assigned` (one seat), `assigned_sgg_unique` (unnamed, but the law gives its whole 시군구 to
   one seat and no unmatched item of another seat points there), `assigned_manual`
   (`manual_item_map.csv`), `split_unit` (law splits it below 읍면동, e.g. 봉담읍(…리)),
   `conflict` (two seats name it), `unassigned`.
5. **Polygons**: seats = dissolve of `assigned*` units. `split_unit` / `conflict` / `unassigned`
   units are written to `cd{N}_unresolved.gpkg` and never given to a seat.
6. **Validation (21st)**: IoU of each reconstructed seat against the OhmyNews polygon
   (`cd21_validation_ohmynews.csv`). Expect IoU ≈ 1 except 화성갑/병 (봉담읍) and 용인을/정 (동백).

## 3. Step 2 — 행정동 change log (`g2_admin_change_log.py`, `changes.py`)

Consecutive versions (Dec of each survey year 1999–2023, the six election-date versions, the
latest version) are intersected; each unit pair is classified from areas, not names:
`unchanged`, `renamed`, `recoded`, `renamed_recoded` (1-to-1, IoU ≥ 0.95), `boundary_change`
(1-to-1 with IoU < 0.95, or a unit keeping ≥ 95 % of itself in one partner), `split`, `merge`,
`reorganised` (many-to-many), `abolished`, `new`. Flags: `mois_code_changed`, `name_changed`,
`kostat7_changed`.

## 4. Step 3 — crosswalks (`g3_crosswalks.py`)

| File | Rows | Use |
|---|---|---|
| `xw_emd_year_district.csv` | year × that year's 행정동 × seat of the cycle(s) covering the year | allocate survey-year data to districts (`w_a` = share of the 행정동 in the seat); `survey_code` joins the business survey (emd7+"0" ≤ 2021, emd8 ≥ 2022) |
| `xw_emd_year_current.csv` | year × that year's 행정동 × current 행정동 | harmonise any year to current units (`w_a` share of the historical unit, `w_b` share of the current unit) |
| `xw_current_district.csv` | current 행정동 × seat, every cycle | the final mapping: historical districts expressed in current 행정동 |
| `xw_coverage_*.csv` | each unit's covered share | gaps, coastline differences, unresolved areas |

Election years (2004, 2008, 2012, 2016, 2020) appear under both cycles, as in the existing code.
Area falling in unresolved units goes to the pseudo-seat `__unresolved__`.

## 5. Methodological decisions

* Geometry decides; names and codes only select units in step 1 (where the law is a name list).
* Overlap weights are area-based. Population or establishment weights would be better for
  splitting a unit between seats but are not available at sub-행정동 level here.
* Slivers: pieces under 0.5 % of both units or under 2,000 m² are flagged (`sliver=True`), not
  deleted; they come mostly from digitising differences between versions and coastlines.
* "Same unit across versions" threshold IoU 0.95: older (SGIS shapefile) and newer (GeoJSON)
  layers are digitised differently, so identical units rarely reach IoU 1.
* `primary` = largest non-sliver piece; `clean` = share ≥ 0.99. Analyses can keep only clean
  pieces as a robustness check.
* The current layer defaults to the latest admdongkor version. Set `CURRENT_EMD_PATH` in
  `config.py` to use your own current 행정동 file instead.

## 6. Known gaps and inconsistencies (to be filled from the run)

* **Split units**: 2020 화성 봉담읍 (리 lists). In the 21st crosswalk the OhmyNews polygons resolve it;
  in the reconstruction it stays `split_unit`.
* **2008 부칙 제2조**: allowed parts of 부산 해운대구, 부산 북구, 인천 서구 to be split by
  population; the table lists whole 동 only, so any such split is not represented.
* **2012 세종**: the law defines 세종 by 리 of 청원군/공주시; the version 20120401(or nearest)
  already has 세종 행정동, so the single 세종 seat should match by 시군구.
* **Version granularity**: before 2012 only Dec versions exist; 동 created between the law date
  and Dec of the year before the election are caught by the neighbour-version fallback, not
  always.
* **Printed-law misprints** fixed in the table (2000 안산 사1·2동, 고양 장항1·2동); others are
  listed in `../source_check_*.md`.
* **Unmatched observations**: `tables/cd{N}_unmatched_items.csv` (law items with no 행정동) and
  `cd{N}_unresolved.gpkg` (행정동 not placed). Add decisions to `manual_item_map.csv`
  (cd, ID, emdcd of the election-date version) and re-run step 1.
