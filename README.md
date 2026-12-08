# FDS2-F26-FinalProject-Group3

Team 3: Lukas (GitHub: lmc4578), PJ (GitHub: pjrefakis), Krrishh (GitHub: Emperor-Karma)

## The story

Data centers get described as the physical side of the AI boom, but it is less clear where they sit or what they connect to. We wanted to know whether they follow the economy, the jobs, and the electricity grid. We started with countries, then looked inside countries, and last asked whether the type of data center follows the region.

The short version: data centers correlate with GDP across countries, but not with unemployment. Their carbon footprint depends as much on the grid as on the size of the buildings. And they pile up in many hubs rather than a few, with the US and Europe much more clustered than the rest of the world.

## Summary of findings

### Question 1: Does economic development correlate with the number of data centers?

*Can the number of data centers in a country be positively correlated with GDP? How is unemployment affected by the number of data centers, and does this vary by continent?*

- Countries with higher GDP tend to have more data centers. The pattern holds globally and within each continent, though Africa is skewed by South Africa.
- Unemployment does not follow the same pattern. A multiple regression had a very weak R-squared, so the idea that unemployment rises with data centers is not supported globally.
- Africa is the exception, and South America shows a weaker version of it. In both, unemployment and GDP rise with the number of data centers. This needs more work, since data center type and political history could matter.

Notebook: `q1_PJ_Final.ipynb`

### Question 2: How does the number of data centers relate to carbon?

*How does the number of data centers in a country correlate with its carbon footprint? Which countries have the most footprint per data center, and why?*

- More data centers means more carbon, but not in a straight line. Size and grid intensity matter too.
- The number of data centers says little about how big they are. Sweden, Mexico and Malaysia build the largest typical sites, with only a few dozen each. France and Germany have hundreds of smaller ones.
- The grid matters at least as much as the building. Carbon per site is highest where large buildings sit on fossil-heavy grids, such as Malaysia, Mexico, the UAE, Indonesia and South Africa. Sweden has large sites but low emissions, because its grid is very clean.
- The cleanest outcomes come from countries running on hydro, geothermal or nuclear power, such as Sweden, Norway, Iceland, France and Switzerland.

Notebook: `Q2_Lukas.ipynb`

### Question 3: Do data centers pile up in a few hubs?

*Do data centers pile up in a few hubs, or are they spread fairly evenly around the world? Is the type of data center connected to its region? Does crowdedness help predict whether a facility is hyperscale, colocation or telecom?*

This question replaced the original Question 3, which asked whether hyperscale sites run on cleaner grids. The notebook still uses grid intensity as one input.

- **Data centers cluster, but in many hubs.** 76% of the 4,802 mapped facilities sit inside one of 110 hubs, where a hub is a group of at least 8 facilities within 50 km of each other. The five biggest hubs hold 25% of the facilities, but the median hub has only 16.
- **Region matters.** 88% of US facilities and 79% of European ones are inside a hub. Asia-Pacific is at 60%, and the rest of the world is at 44%.
- **Type is linked to region.** Hyperscale is 55% of the labeled US sites but 20% of the labeled European ones. Europe is mostly colocation (63%).
- **Crowdedness helps a little, mostly by saying where a facility is.** On hubs the model has never seen, the random forest reaches an AUC of 0.78. On countries it has never seen, it reaches 0.72. Crowdedness adds about 0.03 to 0.04 on new hubs and does not help reliably on new countries. Footprint and grid intensity alone score 0.71 on new countries.
- **The model misses US hyperscale sites.** On unseen US hubs it catches only 43% of hyperscale sites, and it is barely better than guessing there.

Notebook: `q3_Krrishh_Final_V2.ipynb`

## Limitations

Shared across the project:

- **Building area is a proxy for electricity use.** It is the closest comparison we have, but the data does not show how much power each site really uses.
- **Grid intensity is a national average for 2024.** Large operators often buy renewable power directly, and grids can differ within a country. We assume every site uses its country's mix.
- **OpenStreetMap is volunteer-made.** Well-mapped places look more crowded than they are. China appears under-counted because its coverage is thin. Only about 31% of the facilities have a type.

Question 1:

- Some countries were dropped in the merge because their names did not match.
- Some countries lacked data.
- Unemployment is from 2025, the most recent year available, so 2026 may show a different trend.
- The analysis counts data centers but does not look at their type.
- It does not address political or social factors.

Question 3:

- The 50 km radius links neighboring metros together. Nine hubs cross a national border, so the big European hubs are better read as metro regions.
- The hub settings are our choices. At 25 km, 68% of facilities fall inside a hub instead of 76%.
- Asia-Pacific and the rest of the world have only 105 and 88 labeled sites, so their type mix is rough.
- Facilities in the same hub are not independent, which is why the tests hold out whole hubs and countries.

## Data sources

- **Data center facilities:** OpenStreetMap, a volunteer-made map (https://www.openstreetmap.org). Used in `K Dataset/data centers.csv`, with 4,802 facilities. The data dictionary is in `K Dataset/data dictionary.pdf`.
- **Grid carbon intensity, 2024:** Ember, yearly electricity data, "Total generation" rows for countries (https://ember-energy.org/data/yearly-electricity-data). Used in `K Dataset/ember carbon intensity.csv`. The merged facility file is `K Dataset/merged energy datasets.csv`, joined on ISO3 country code.
- **Country outlines for maps:** Natural Earth (https://www.naturalearthdata.com). Used in `K Dataset/world_countries.geojson`.
- **Global GDP by country, 2026:** Kaggle (https://www.kaggle.com/datasets/shreyashkale0/global-gdp-by-country-2026-csv). Used in `PJ Dataset/global_gdp_by_country_2026.csv`.
- **Unemployment, 2025:** data-mechanics.com (https://data-mechanics.com/metrics/unemployment/). Used in `PJ Dataset/data-mechanics-unemployment.csv`.
- **Country summary:** `PJ Dataset/country_summary.csv` counts OpenStreetMap facilities and their features for each country. The build step is not in any notebook in this repo.

## Running the notebooks

Every file path in the notebooks is relative to the repo root, so open and run each notebook from the root folder. Question 3 also reads `K Dataset/world_countries.geojson` for its maps. That file is tracked on the `main` branch, so a fresh clone includes it.

## AI use

Each notebook has its own AI note. Question 1 and Question 3 describe what AI helped with, which covered code cleanup, formatting, debugging, and checking explanations. Question 2 has no AI note.
