# Electric Vehicle Adoption in Washington State

**Python data analysis | EV market growth | County-level adoption | Geographic segmentation**

[View the full Python analysis](evs_adoption_analysis.ipynb) · [Explore the cleaned data](data/cleaned/) · [View exported figures](figures/)

---

## 1. Background and Overview

Washington State's rapidly expanding electric vehicle population creates important planning questions for mobility teams, utilities, charging-network operators, policymakers and automotive market stakeholders. Statewide growth provides the overall direction, but effective planning also requires an understanding of **where adoption is concentrated, which regions are growing and how the current EV fleet is structured**.

This project aims to provide an overview of the adoption of electric vehicles in Washington State by comparing data across the entire state, the total number of vehicles by county, and detailed vehicle registration data. The analysis addresses five key questions:

* How quickly has Washington's registered EV population grown?
* Is the market shifting toward battery electric vehicles (BEVs) or plug-in hybrids (PHEVs)?
* Which counties have the largest EV markets, and which have the strongest EV penetration?
* Which county markets are established, emerging, or growing more slowly?
* What do the current manufacturer, model, vehicle-age, and city-level patterns imply for future monitoring?

The project uses Python to clean and validate the data, explore statewide and regional trends, prepare reporting tables and create publication-ready visualizations. Together, these outputs provide a clear and reproducible overview of EV growth, geographic differences and the structure of Washington’s current EV population.

### Tools

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `GeoPandas` · `Jupyter Notebook`

### Main deliverables

- Reproducible Python notebook
- Cleaned source-level datasets
- Analysis-ready reporting tables
- PNG and SVG visualizations
- County performance scorecard
- County adoption and growth segmentation
- Geographic county and city views

---

## 2. Data Structure Overview

The analysis uses three public datasets that describe Washington's EV market at different levels of detail.

| Dataset | Grain | Raw size | Primary analytical use |
|---|---|---:|---|
| [Electric Vehicle Population Data](https://data.wa.gov/Transportation/Electric-Vehicle-Population-Data/f6w7-q2d2/about_data) | One current EV registration record | 287,763 rows × 16 columns | Manufacturers, models, EV type, model year, range, cities and vehicle locations |
| [Electric Vehicle Population Size History by County](https://catalog.data.gov/dataset/electric-vehicle-population-size-history-by-county) | County × month × vehicle-use category | 34,671 rows × 10 columns | EV and non-EV totals, EV share, county trends, Passenger/Truck comparison and regional growth |
| [Electric Vehicle Population Size History](https://catalog.data.gov/dataset/electric-vehicle-population-size-history) | One statewide monthly observation | 113 rows × 4 columns | Statewide EV, BEV and PHEV growth from January 2017 to May 2026 |

The datasets are related by topic, geography, time and EV technology anf they have different levels of detail. Each dataset is used to address the specific problems for which it can provide a reliable answer:

```mermaid
flowchart LR
    A[Vehicle-level snapshot] --> D[Current fleet and market structure]
    B[State history] --> E[Statewide growth and technology shift]
    C[County history] --> F[Regional adoption, growth and vehicle-market share]
    D --> G[Decision-support insights]
    E --> G
    F --> G
```

### Data preparation and quality checks

The cleaning workflow was kept explicit and stepwise:

* Standardized column names and data types
* Converted historical dates to datetime values
* Retained Washington State records for the main analysis
* Removed missing values
* Simplified column names and labels
* Treated zero electric-range values as unknown rather than true zero-mile range
* Extracted latitude and longitude for spatial analysis

After cleaning, the main analytical datasets contain:

| Cleaned dataset | Rows | Columns |
|---|---:|---:|
| Vehicle-level EV data | 287,024 | 21 |
| Washington county history | 8,814 | 16 |
| Statewide history | 113 | 8 |

The datasets are treated as complementary sources: the state history is used for statewide KPIs, while the county history is used for regional comparisons and EV-share calculations.

---

## 3. Executive Summary

### Key performance indicators

<table>
  <tr>
    <td align="center"><strong>Latest EV population</strong><br><h3>287,763</h3><sub>May 2026</sub></td>
    <td align="center"><strong>Absolute growth</strong><br><h3>+265,338</h3><sub>Since January 2017</sub></td>
    <td align="center"><strong>Total growth</strong><br><h3>+1,183.2%</h3><sub>2017–2026</sub></td>
  </tr>
  <tr>
    <td align="center"><strong>Annualized growth</strong><br><h3>31.5%</h3><sub>Approximate CAGR</sub></td>
    <td align="center"><strong>Latest BEV share</strong><br><h3>80.7%</h3><sub>Of registered EVs</sub></td>
    <td align="center"><strong>Top-5 manufacturer share</strong><br><h3>64.1%</h3><sub>Current EV records</sub></td>
  </tr>
</table>

### Overview of findings

* Washington's registered EV population increased from **22,425 in January 2017 to 287,763 in May 2026**, with the strongest acceleration occurring after 2022.
* Growth was driven mainly by BEVs, which now represent approximately **80.7% of the registered EV population**.
* Passenger vehicles account for approximately **97% of EVs represented in the county data**. Truck electrification remains much smaller, although it is still relevant for longer-term infrastructure planning.
* EV adoption is geographically concentrated. **King, Snohomish, Pierce and Clark** are the largest county EV markets and have recorded the strongest absolute growth.
* Market size and adoption intensity are not the same. Smaller counties such as **San Juan and Jefferson** show relatively high EV shares despite much lower vehicle volumes.
* **Yakima, Cowlitz, Franklin, Lewis and Grant** have below-median current EV penetration but above-median three-year growth, placing them in the emerging-growth group.
* Tesla remains the leading manufacturer, and the five largest manufacturers account for approximately **64% of current EV registration records**.

### Washington State EV Adoption Growth

![Registered EV growth in Washington State](figures/01_state_ev_growth.png)

---

## 4. Insights Deep Dive

### 4.1 Statewide growth and technology shift

Washington's EV market expanded more than twelvefold over the analysis period. The growth curve becomes considerably steeper after 2022, indicating that EV adoption moved from gradual expansion into a faster growth phase.

The fleet composition also changed. BEVs grew faster than PHEVs and now make up most registered EVs. This matters because a market increasingly dominated by fully electric vehicles may create different charging-capacity and network-reliability requirements than a market with a larger plug-in hybrid share.

![BEV and PHEV growth over time](figures/02_bev_phev_growth.png)

![BEV and PHEV growth over time](figures/18_pie_ev_type_mix.png)

State-level growth establishes the scale of the transition, while the BEV/PHEV split shows which technology is driving it. Planning based only on total EV counts would miss this shift in fleet composition.

---

### 4.2 County market size versus EV adoption

County-level analysis uses both EV and non-EV vehicle totals. This makes it possible to calculate the share of EVs among all represented vehicles.

King County has the largest EV market and the highest EV share among the state's major counties. Snohomish, Pierce and Clark also stand out by volume, while several smaller counties are showing high rates of EV adoption despite having fewer vehicles overall.

![EV share by Washington county](figures/24_county_ev_share_map.png)

- High EV count indicates current market volume.
- High EV share indicates adoption intensity.
- Large markets with moderate EV share may still have substantial adoption headroom.
- Small high-share markets may require more localised planning because strong penetration does not always mean high absolute demand.

---

### 4.3 County performance and market positioning

A county performance scorecard compares:

* Current EV population
* EV share among all vehicles
* Three-year absolute growth
* Three-year percentage growth
* Total vehicle-market size
* County rankings for volume, share and growth

The adoption and growth matrix then places counties into four transparent comparative groups using median EV share and median three-year growth:

1. **High adoption, high growth**
2. **Emerging growth**
3. **High adoption, slower growth**
4. **Lower adoption and growth**

![County EV Adoption and Three-Year Growth Matrix](figures/23_county_adoption_growth_matrix.png)

The segment map adds geographic context to the matrix. High-adoption, high-growth markets are concentrated mainly in western Washington and several larger regional centres. Emerging-growth counties are more geographically dispersed.

![County EV adoption and growth segments](figures/25_county_adoption_growth_segments_map.png)

The matrix does not identify definitive investment opportunities. It provides a consistent way to separate mature markets from counties where EV growth is increasing despite lower current penetration. These counties can then be prioritised for deeper infrastructure and market research.

---

### 4.4 City-level EV concentration

The vehicle-level data shows strong EV concentration around Seattle and nearby cities such as Bellevue, Redmond, Kirkland, Sammamish, Renton and Bothell. Vancouver, Olympia, Tacoma and Spokane form additional regional centres.


![EV concentration and technology mix by city](figures/26_city_ev_concentration_map.png)


The city map uses bubble size to represent EV-record concentration and colour to represent the BEV share within each city's EV records.

The map also suggests a geographic difference in technology mix. Cities in and around the Seattle metropolitan area generally show higher BEV shares, while several locations farther from the region have relatively larger PHEV shares. This may indicate that plug-in hybrids remain more common in areas where longer travel distances or more limited charging availability make fully electric vehicles less practical. However, this explanation would require additional charging-infrastructure and travel-pattern data investigation.

**Important interpretation:** This is a map of EV concentration, not city-level EV adoption. It does not compare the total number of EV and non-EV vehicles for each city.

---

### 4.5 Current EV market structure

The current fleet is characterised by:

* A vast majority of BEVs
* A relatively young model-year distribution
* High manufacturer and model concentration
* Tesla leadership at both manufacturer and model level

The Tesla Model Y and Model 3 are the most common models in the dataset. The top five manufacturers account for approximately 64% of EV records, while the top ten account for more than 80%.

![Top EV manufacturers by type](figures/16_top_manufacturers_by_ev_type.png)

![Top EV models](figures/17_top_models.png)

Washington's current EV market structure is influenced by a relatively small number of manufacturers and models. Changes in their availability, pricing or market performance could significantly affect the statewide fleet composition.

---

## 5. Recommendations, Limitations and Outlook

### Recommendations

The analysis supports different priorities for different county groups:

* **Large, established markets** — King, Snohomish, Pierce and Clark should remain central to monitoring of charging capacity, network reliability and continuing demand growth.
* **Emerging-growth counties** — Yakima, Cowlitz, Franklin, Lewis and Grant should be examined more closely to determine whether recent EV growth is matched by charging coverage, utility readiness and local market conditions.
* **Smaller counties with high EV shares** — counties with strong adoption but limited absolute volume may require targeted, localised solutions rather than large-scale deployment strategies.
* **Technology monitoring** — BEV share and manufacturer concentration should be tracked alongside total EV growth because they affect the type and concentration of future demand.

This project provides a consistent framework for comparing EV adoption across Washington counties by combining market size, EV share and recent growth. It helps distinguish established EV markets from regions that may require closer investigation and presents the results through maps, scorecards and reporting-ready tables.

### Limitations

* The vehicle-level dataset represents the currently registered EV population, not annual vehicle sales or new registrations.
* Electric-range information is unavailable for a large share of records and is therefore not used in the county prioritisation analysis.
* Registration counts do not directly measure vehicle usage, travel behaviour or charging demand.
* City-level data shows EV concentration but cannot measure city-level EV adoption because total vehicle counts are not available by city.
* The analysis does not include charger locations, charger utilisation, traffic volumes, household characteristics, income, housing type or electricity-grid capacity.

### Outlook

The project can be extended with further analysis by combining the outcome with data of:

* Public charging-station locations and charger type
* Charger availability
* Population, income and housing characteristics
* Commuting and traffic patterns
* Utility territories and grid-capacity indicators
* Planned public and private infrastructure investments

These additions would allow the county segmentation to move from a descriptive market view toward a stronger infrastructure-gap analysis.

---

## Repository Structure

```text
.
├── data/
│   ├── raw/                 # Original source files
│   └── cleaned/             # Cleaned CSV files
├── figures/                 # Exported PNG and SVG visualizations
├── evs_adoption_analysis.ipynb
├── README.md
└── .gitignore
```

## License

The analysis code and project documentation are available under the [MIT License](LICENSE).
The source datasets remain subject to the terms and conditions of their respective Washington State and Data.gov publishers.