# Natural disasters 2000 to 2026 (EM-DAT): earthquakes, floods and storms

Final project of Programming for Data Science (ESILV, Hugo Alatrista-Salas).
We look at where, when and how earthquakes, floods and storms happen in the world, and how many we can expect in the next years.

**Group:** Group 9, DIA 3
**Members:** Eléa SCHOM (team head), Lydia CHAIB, Clorie HU, Quentin PERRIGAULT
**Repository:** https://github.com/ClorieHu/Programming-in-Data-Science
**Data (copy on Google Drive):** https://drive.google.com/drive/folders/1Ztt4zx-fPcerV6YFeUzwRhiopqKUHkKZ?usp=sharing (the same files are in `data/`)

## Dataset
`data/quakes_floods_storms.csv` comes from [EM-DAT](https://doc.emdat.be), the international disaster database (CRED, UCLouvain).
It has 7,969 rows and 47 columns. One row is one disaster in one country, which gives 6,571 events from January 2000 to October 2026.

`data/naturalearth_lowres.*` is the world map of Natural Earth (1:110m, same map as Lab 8). We use it to check the coordinates and to draw the maps.

## What is in the repository
| File | What it is |
|---|---|
| `Schom_notebook.ipynb` | The notebook: all the functions, then one main block that loads the data, explores it, checks and corrects it, runs the 4 queries and launches the dashboard |
| `Schom_slides.pdf` / `Schom_slides.pptx` | The presentation |
| `Schom_dashboard.pdf` | Screenshots of the 4 tabs of the dashboard, as proof that it works |
| `requirements.txt` | The library versions we used (Python 3.12 and 3.13) |
| `data/` | The original data (never modified), the world map and `corrections.csv`, our 239 cleaning decisions with their reason and source |
| `outputs/emdat_clean.csv` | The cleaned table |
| `outputs/events.csv` | One row per event, with one point per event for the clustering |
| `outputs/q1_*.csv` to `outputs/q4_*.csv` | The results of the 4 queries |

## The four queries
| Query | Method | Main result |
|---|---|---|
| Q1 Grouping | Events and reported deaths by subregion and type, 2000 to 2025 | Sub-Saharan Africa has the most events (80% floods), but most deaths are in South-eastern Asia, Southern Asia and Latin America, often from one catastrophe (Haiti 2010 is 87% of Latin America's deaths) |
| Q2 Frequent patterns | Apriori and association rules (Lab 9) on 7,804 country rows | Tropical cyclones come with floods and landslides (lift 5.6), clear seasons (East Asian monsoon, Caribbean hurricane season), big affected populations go with more deaths and emergency declarations |
| Q3 Forecasting | Prophet (Lab 7) compared with 4 simpler models on past years. We kept AR(1) with a constant, which has the smallest errors for floods and storms | About 147 floods, 79 storms and 24 earthquakes a year by 2030, no lasting trend since 2000 |
| Q4 Spatial clustering | DBSCAN with the distance in km on the globe (haversine), eps = 300 km, min_samples = 5 | 25 earthquake hotspots along the plate boundaries. A frequent zone is not always a deadly one: the two deadliest disasters are in small clusters |

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `Schom_notebook.ipynb` in Jupyter, keep the `data/` folder next to it, and click Run All.
3. The last cell starts the dashboard. Open http://127.0.0.1:8050 in a browser. To stop it, interrupt the kernel.

To run the notebook without starting the dashboard (for example with nbconvert), set `SKIP_DASH=1`:
```
SKIP_DASH=1 jupyter nbconvert --to notebook --execute Schom_notebook.ipynb    # macOS / Linux / Git Bash
$env:SKIP_DASH="1"; jupyter nbconvert --to notebook --execute Schom_notebook.ipynb    # Windows PowerShell
```

## Our main decisions (details in the notebook)
- We never modify the original file. The 239 decisions are read from `data/corrections.csv` and applied to a copy.
- We only correct a value when we have a proof (another row of the same event, or a source like USGS, NHC, IFRC, OCHA). If a value is wrong and no source gives the right one, we set it to NaN. Doubtful values are flagged.
- An empty impact means "not reported", never 0.
- We count events for frequencies and forecasts, and rows for rankings by country.
- 2026 is not complete, so we don't use it in the queries.
- Subtypes are grouped into labels that don't change over time (EM-DAT renamed the flood subtypes around 2018).
- The clustering uses one point per event, mostly earthquakes. We chose eps = 300 km and min_samples = 5 with a stability grid.
