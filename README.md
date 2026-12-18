# Red on Paper, Blue at the Polls? Exploring Election Data in Bucks County, Pennsylvania

Final data project for COMM 1280 (Data Science for Communication) fall 2026, an undergraduate class at the University of Pennsylvania

**Collaborators:** Pritika Kharkwal, Gabri Kurtzer-Ellenbogen, James Wan

## Overview
Bucks County, Pennsylvania — located just northeast of Philadelphia — is known as one of the nation’s swingiest counties, often looked to as a bellwether for the political direction of Pennsylvania and the nation as a whole. Our project dissects what makes Bucks such a district to watch on election nights. We analyze and map voter registration and turnout trends over the last 17 elections (primaries and generals from Spring 2018 - Spring 2026) on a countywide and precinct level to tell a riveting voter data story! 

## Contents
* `data` -- here is where our raw data files can be found, along with the summary file we created pulling top-lines from the last nine election cycles.
* `data_analysis` -- here we get messy with the details and analysis. Pritika's comparison of voter registration and turnout on a precinct and county level can be found in the notebook `Turnout vs registration analysis.ipynb`, Gabri's topline analyses of by-party turnout and voter registration trends in generals and primaries, off-years and on-years, can be found under  `Aggregations.ipynb` while James' magic with the maps putting it all together is under...`precinct_maps.ipynb`
* `data_story` -- are you ready to be an expert on all things Bucks County voter trends? Read our data story and you'll have some good statistics and analyses to pull out as party-tricks at your next election night watch party.
* `presentations` - want a brief overview of our process? check out our slides here to see where we were at -- what we had found and where we hoped to keep exploring -- just a few weeks ago. 

## AI Disclosure
### Pritika
The following external resources and AI tools were used for assistance with data preparation, troubleshooting, and analytical methods beyond the material covered in class.

**1. Code and Methods Beyond Course Content**
* The following Python functions, methods, and concepts were used that were not covered directly in course instruction:
* Data loading and preparation: pd.concat, os.path.exists, continue, and the thousands= and dtype= parameters when reading files.
* Data validation: .all().all() for comparing tables during the data merge process, particularly to account for inconsistencies in precinct-level data.
* Mapping and visualization: TwoSlopeNorm for diverging color scales (referenced from an existing course-related notebook) and Patch for custom map legends.
* Data analysis: (x > 0).sum() for counting positive values and index alignment when calculating precinct-level changes.
* Statistical analysis: R-squared (R²) as a measure of fit in scatterplot analysis.
* Additional visualization and formatting: spines, set_major_formatter, axhline, axvline, invert_yaxis, loc="left", frameon, and custom numeric formatting ("{v:+,}").
* Data organization: as_index=False in pandas grouping operations.

**2. Claude AI Assistance**

Claude was used as a supplementary resource for understanding unfamiliar syntax, troubleshooting errors, and assisting with data preparation. The shared conversations documenting this assistance are linked below.
* Data analysis and implementation: https://claude.ai/share/2ad670d6-4dbb-475e-8f99-7047c02835a7 — Assistance with Python code and analytical methods extending beyond course content.
* Error resolution and file organization: https://claude.ai/share/43abb4c6-8287-419f-8e0d-84600a227800 — Assistance troubleshooting code errors and moving files between folders.
* Data conversion and Python syntax reference: https://claude.ai/share/abea8c29-a398-4a45-bdb1-b7fc9bc5a1c3 — Assistance converting Bucks County election data into CSV files, along with examples of appending columns to a DataFrame and creating plots. The plotting syntax ultimately used was drawn from concepts and examples practiced in course assignments rather than Claude's suggested implementations.

**3. Additional Reference Material**
* Existing course-related notebook: Referenced for the implementation of TwoSlopeNorm and pad_inches=0.25 in map visualization.

Claude was used as a reference and troubleshooting tool; the final code and analytical implementations were adapted and applied within the project.

### Gabri
* Code I needed help with to resolve errors and move files between folders (Claude): https://claude.ai/share/43abb4c6-8287-419f-8e0d-84600a227800

* Code to convert Bucks County election data to csv files, also includes code reminding me how to append columns to a data frame and plot (for the plots, I ended up finding syntax I practiced in different assignments for line plots and bar charts, so I didn’t use what Claude gave me) (Claude): https://claude.ai/share/abea8c29-a398-4a45-bdb1-b7fc9bc5a1c3
