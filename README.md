# Natural disasters 2000–2026 (EM-DAT): earthquakes, floods and storms

Final project in Programming for Data Science (ESILV, Hugo Alatrista-Salas).
Analyze spatial and temporal patterns of earthquakes, floods and storms worldwide (2000–2025).

**Group:** Group 9, DIA 3
**Members:** Eléa SCHOM (team head), Lydia CHAIB, Clorie HU, Quentin PERRIGAULT
**Repository:** https://github.com/ClorieHu/Programming-in-Data-Science
**Data (copy on Google Drive):** https://drive.google.com/drive/folders/1Ztt4zx-fPcerV6YFeUzwRhiopqKUHkKZ?usp=sharing (the same files are in `data/`)

## Dataset
`data/quakes_floods_storms.csv`: extract of [EM-DAT](https://doc.emdat.be), the international disaster database (CRED, UCLouvain).
7,969 rows (one disaster in one country), 47 columns, 6,571 events, 2000 – October 2026.
`data/naturalearth_lowres.*`: Natural Earth 1:110m country polygons, used for the spatial checks and the maps.

## Repository content
| Path | Content |
|---|---|
| `Schom_notebook.ipynb` | Main notebook: function definitions, then a main block that runs data collection, exploration, quality checks, documented corrections, preparation, the four queries and the dashboard |
| `requirements.txt` | Library versions used (tested with Python 3.12 and 3.13) |
| `data/` | Original data (never modified), base map (Natural Earth 1:110m) and `corrections.csv`, the table of the 239 cleaning decisions (row, check, action, old and new value, reason, source) |
| `outputs/emdat_clean.csv` | Cleaned table with the analysis columns (`event_id`, `subtype_group`, `deaths_class`, `complete_year`, `damage_usable`, `has_coords`) |
| `outputs/events.csv` | One row per event, with one point per event for spatial clustering |
| `outputs/q1_*.csv` … `outputs/q4_*.csv` | Results of the four queries |
| `Schom_dashboard.pdf` | Evidence of the dashboard: the four tabs |

## The four queries
| Query | Method | Main result |
|---|---|---|
| Q1 Grouping | events and reported deaths by subregion × type (2000–2025) | Sub-Saharan Africa has the most events (80% floods), but deaths concentrate in South-eastern Asia, Southern Asia and Latin America, often in one catastrophe (Haiti 2010 = 87% of Latin America's deaths) |
| Q2 Frequent patterns | Apriori + association rules on 7,804 country-rows | tropical cyclones come with floods and landslides (lift 5.6); clear seasons (East-Asian monsoon, Caribbean hurricane season); large affected populations go with higher tolls and emergency declarations |
| Q3 Forecasting | Prophet (course model) compared with 4 simpler models on past years; AR(1) + constant kept (smallest 5-year errors for floods and storms; for earthquakes it equals the long-run mean) | about 147 floods, 79 storms and 24 earthquakes recorded per year by 2030, with 80% / 95% intervals; no lasting trend over 2000–2025 |
| Q4 Spatial clustering | DBSCAN, haversine, eps = 300 km, min_samples = 5 | 25 earthquake hotspots along the Alpine–Himalayan belt and the Pacific Ring of Fire; the number of earthquakes does not tell how deadly a zone is (the two deadliest disasters sit in small clusters, Japan's large cluster has a median of 2 deaths) |

## How to run
```
pip install -r requirements.txt
jupyter notebook Schom_notebook.ipynb   # then Run All
```
Keep the `data/` folder next to the notebook. The last cell starts the dashboard: open http://127.0.0.1:8050 in a browser.
To execute the notebook without starting the server (for example with `nbconvert`), set `SKIP_DASH=1`:
```
SKIP_DASH=1 jupyter nbconvert --to notebook --execute Schom_notebook.ipynb    # macOS / Linux / Git Bash
$env:SKIP_DASH="1"; jupyter nbconvert --to notebook --execute Schom_notebook.ipynb    # Windows PowerShell
```

## Main data decisions (details in the notebook)
- The original file is never modified; the 239 decisions are read from `data/corrections.csv` and applied to a copy.
- A value is corrected only with proof (internal inconsistency or a citable source such as USGS, NHC, IFRC, OCHA); a value proven wrong (for example a point far outside its declared country) whose true value no source gives is set to NaN; doubtful values are flagged.
- Empty impact cells mean "not reported", never 0.
- Frequencies and forecasts count events; country rankings count rows.
- 2026 is incomplete and excluded from every query (it is only compared with the 2026 forecast).
- Subtypes are grouped into labels that are stable over time (EM-DAT relabelled floods around 2018).
- Spatial clustering uses one point per event, mainly on earthquakes; DBSCAN with eps = 300 km, min_samples = 5, haversine distance (chosen by a stability analysis).
