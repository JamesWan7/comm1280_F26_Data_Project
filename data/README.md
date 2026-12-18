## Data files for COMM1280 Final Data Project
This folder contains several raw precinct election files, a GeoJSON precinct file, and a processed data file of summary data.

* Raw data files for turnout by precinct for each election from 2018 to 2025
  * Named `20XX_primary_by_precinct.csv` or `20XX_general_by_precinct.csv`
  * Sourced: https://www.buckscounty.gov/186/Voter-Statistics
* `bucks_county_precincts.geojson` - GeoJSON file for precinct map visualizations
  * Source: https://maps.buckscounty.gov/datasets/precincts/explore?location=40.328430%2C-75.098841%2C10 
* `summary_data.csv`
  * created in [`Aggregations.ipynb`](https://github.com/JamesWan7/comm1280_F26_Data_Project/blob/main/data_analysis/Aggregations.ipynb) notebook in `data_analysis` folder by summing toplines from each election file and concatenating; additional columns added (appended) in 'Aggregations' notebook to calculate total registrants and turnout percentages using raw numbers from original data files
