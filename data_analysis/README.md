## Data analysis notebooks for COMM1280 Final Data Project

* `output` folder contains PNG images of graphs and maps created by the notebooks in this folder
  * From `Aggregations.ipynb`
    * `countywideregistration`
    * `turnoutbyyear`
  * From `precinct_maps.ipynb`
    * `rd_registration_diff` - maps of Republican vs. Democratic registration difference
    * `rd_turnout_diff` - maps of Republican vs. Democratic % turnout differential
    * `rd_turnout_diff_vs_avg` - maps of Republican vs. Democratic % turnout differential compared to county average
    * `avg_party_turnout_diff.png` - across 2018 to 2025
    * `avg_all_turnout_diff.png` - across 2018 to 2025
  * From `Turnout vs registration analysis.ipynb`
    * `correlation`
    * `maps`
    * `registration`
    * `tables`
* `precinct_maps.ipynb`
  * Cleans each precinct election file and merges it with the GeoJSON for mapping
  * Creates maps as described above
* `Aggregations.ipynb`
  * Create `summary_data.csv` by extracting toplines from election datafiles and concatenating
  * Calculate total registrants and turnout percentages
  * Plot turnout data
    * create dataframes narrowing summary data by election year/type; plot raw numbers and plot percentages using matplotlib
  * Plot registration data
    * create various registration dataframes narrowing summary data by election year/type; append columns calculating difference (and difference percentage) in registration by year/year intervals; plot changes in registration by party/year/election-type using matplotlib (bar graph and line plots)
* `Turnout vs registration analysis.ipynb`
  * Did Bucks County actually turn Republican on paper?
  * Where did registration change the most?
  * Do registered voters actually show up?
  * Is the registration change connected to who shows up?
