# Where Should a Family Rent in Boston?

A geospatial suitability analysis that scores Boston ZIP codes for a family of four (two parents, two kids) looking for a rental apartment. Final project for UEP 239: Geospatial Programming in Python (Tufts).

![Weighted suitability score by ZIP code](images/weighted_score_by_zip.png)

*Darker red = more suitable. Map tiles by Stamen Design (CC BY 3.0), map data © OpenStreetMap contributors.*

## The question

Which parts of Boston give a family the best mix of affordable rent, nearby public schools, access to hospitals, and safety?

## Data

| Indicator | Source | Size |
|---|---|---|
| Rental listings (price, bedrooms, location), Jan–Apr 2023 | [Jeff Kaufman's Boston apartment price listings](https://www.jefftk.com/apartment_prices/data-listing) | 18,529 listings |
| Public schools | [City of Boston Open Data](https://data.boston.gov/) (`Public_Schools.csv`) | 134 schools |
| Hospitals | [City of Boston Open Data: Hospital Locations](https://data.boston.gov/dataset/hospital-locations) (`hospital-locations.csv`) | |
| Crime incidents, 2018 | [Crimes in Boston (Kaggle / Analyze Boston)](https://www.kaggle.com/datasets/AnalyzeBoston/crimes-in-boston) (`crime.csv.zip`) | 298,271 incidents matched to ZIP codes |
| ZIP code boundaries | `ZIP_Codes.geojson` | 43 areas |

## Method

1. **Join everything to ZIP codes.** Crime incidents and rental listings were turned into points and spatially joined to the ZIP code polygons with GeoPandas.
2. **Score each indicator.**
   - **Rent:** listings were binned by price (cheaper = higher score), number of bedrooms (more = higher) and distance from downtown, added up, averaged per ZIP and rescaled to 1–5.
   - **Schools:** each ZIP was scored by its distance to the nearest public school (closer = higher), then rescaled.
   - **Hospitals:** each hospital was scored by its neighborhood and services, then averaged per ZIP.
   - **Crime:** offense types were grouped by severity (homicide = 1, least severe = 5) and averaged per ZIP.
3. **Combine with weights** chosen for this family:

   | Rent | Schools | Hospitals | Crime |
   |---|---|---|---|
   | 35% | 30% | 20% | 15% |

4. **Map** the weighted and unweighted scores, plus each indicator on its own (see `images/`).

## Findings

- **Highest weighted scores:** ZIP codes **02128** (East Boston), **02109**, **02203**, **02108** and **02110** (downtown, Beacon Hill and the waterfront).
- **Lowest:** **02026**, **02186**, **02459**, **02021** and **02132**. Most of these sit on the city's edge (West Roxbury) or only partly overlap Boston (Dedham, Milton, Newton, Canton).

**Limitations:** the scores depend on the bins and weights chosen. The hospital score is based on judgment, not a published rating, and the crime data is from 2018. ZIP codes that only partly overlap Boston have few data points, which pulls their scores down.

## Run it

```bash
git clone https://github.com/evarda17/Suitability-Analysis-w-Python.git
cd Suitability-Analysis-w-Python
pip install -r requirements.txt
mkdir -p Boston_crime_data && unzip crime.csv.zip crime.csv -d Boston_crime_data
jupyter notebook UEP239_FinalProject_Eliza.ipynb
```

The rental data is read directly from jefftk.com, so you'll need an internet connection. To read the analysis without running anything, open `UEP239_FinalProject_Eliza.html` or `.pdf`.

## Files

```
UEP239_FinalProject_Eliza.ipynb   the full analysis
UEP239_FinalProject_Eliza.html    the same notebook, exported (also .pdf)
Public_Schools.csv                public school locations
hospital-locations.csv            hospital locations
crime.csv.zip                     2018 crime incidents
ZIP_Codes.geojson                 ZIP code boundaries
images/                           maps for each indicator and the final score
```

**Tools:** Python, pandas, GeoPandas, Shapely, Matplotlib, contextily, scikit-learn (MinMaxScaler), Folium.
