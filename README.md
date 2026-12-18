# Red on Paper, Blue at the Polls?
### Exploring Election Data in Bucks County, Pennsylvania

**Collaborators: Pritika Kharkwal · Gabri Kurtzer-Ellenbogen · James Wan**

Final Data Project · COMM 1280: Data Science for Communication · University of Pennsylvania · Fall 2026

## Project Overview
Bucks County, the suburban county just northeast of Philadelphia, is one of the most closely watched counties in Pennsylvania on election night. Between 2018 and 2025, the voter registration edge flipped from Democrats to Republicans. But registering isn't voting!

We analyzed 17 elections (every primary and general from spring 2018 through spring 2026) to look at who is showing up where. 

> **Important:** our data shows who turned out by party registration, not who anyone voted for.

Feel free to run the analysis yourself by looking at the Python notebooks in the `data_analysis` folder. These notebooks clean up the datasets and produce graphs and maps that are saved to the `data_analysis/output` folder.

## Repository Structure
* [`data`](data)
  * Contains precinct election CSVs, precinct GeoJSON for mapping, and `summary_data.csv` for the whole county based on the precinct election files
* [`data_analysis`](data_analysis)
  * Contains notebooks used to produce the visuals
  * `Aggregations.ipynb` - creates `summary_data.csv` and produces graphs for registration and turnout
  * `precinct_maps.ipynb` - creates maps that show precinct-level details for Republican vs. Democrat turnout % and turnout %
  * `Turnout vs registration analysis.ipynb` - a look at how registration has changed over time and registration vs. turnout in 2025
* [`data_story`](data_story)
  * Contains `data_story.ipynb`, a data story explaining our findings in a Python notebook
  * Also links to "The Three of Us Cam," our creative output
* [`presentations`](presentations)
  * In-class progress presentations

## Main Output
- **[Data Story](data_story/data_story.ipynb)**: our narrative with maps and charts
- **[The Three of Us Cam](https://drive.google.com/file/d/1xB5CdcWjd2j3mK-NMYR0mBWuMSFpKjnP/view?usp=sharing)**: our creative output loosely based on NBC election night coverage and the Kornacki Cam

## Research Questions
1. How has voter registration changed over time?
2. How does turnout differ across on-years, off-years, primaries, and generals?
3. How do registration and turnout relate?
4. What do these details look like on the precinct level?

## Key Findings
* Republicans gained the registration edge
  * Democrats led registration by about 10,400 in 2018. By 2025, Republicans led by about 10,200. This shift happened between 2023 and 2024.
* Republicans gained new voters
  * From 2018 to 2025, Republicans added 16,791 registered voters, "Other" (independents and third parties) added 10,995, and Democrats lost 3,813. "Other" grew fastest: +14.6%.
* Registration is moving in opposite directions in different areas
  * 223 of 304 precincts (73%) got redder on paper. The biggest shifts were in Lower Bucks: Bristol Borough (+23.1 points), Bristol Township (+16.4), Falls (+14.6). Upper Makefield (−8.7), Doylestown Township (−7.9), and Solebury (−7.6) moved the other way.
* Historically, Republicans have turned out at higher rates…
  * Republicans had the higher turnout rate in every on-year general (2018, 2020, 2022, 2024) and in the 2019 and 2021 off-year generals.
* ...until recent off-years
  * Democrats out-turned-out Republicans in 2023 (47.0% vs 45.0%) and 2025 (57.9% vs 50.1%). The number of precincts where Democrats turned out at a higher rate jumped from 57 in 2024 to 288 in 2025.
  * Democrats also had high turnout in the primaries for those years.
* Where the registration edge lies in 2026
  * Democrats: Lower Bucks (though it is diminishing here), Doylestown, New Hope
  * Republicans: Upper Bucks and area between Central Bucks and Lower Bucks
* Where the parties punch above their weight
  * Democrats: most of the count and especially in Doylestown and along the Delaware River
  * Republicans: Lower Bucks
* Where turnout is high or low relative to the county average
  * High: Doylestown and a few isolated precincts
  * Low: Lower Bucks, Quakertown

## Methodology
We used Python (pandas, NumPy, matplotlib, GeoPandas) to...
* consolidate election results
* analyze turnout and registration over time
* merge to GeoJSON and map precinct results

## Limitations
- Turnout by party is not vote choice
- This data doesn't tell us why registration changed
- "Other" combines unaffiliated voters and all minor parties
- Off-year and presidential-year turnout behave differently! It's hard to draw a conclusion from just one election

## AI Disclosure

### Pritika
**Claude (Anthropic), via Claude Code and claude.ai.** Transcripts:
- https://claude.ai/share/2ad670d6-4dbb-475e-8f99-7047c02835a7

**How it was used:**
- **Analysis code:** Claude provided a step-by-step notebook guide with explanations. I typed and ran each cell, checked the outputs, and later restyled the code to match course conventions.
- **Techniques beyond course content:** `os.makedirs`, `os.path.exists` + `continue`, `read_csv(thousands=, dtype=)`, `pd.concat`, `.all().all()` (merge check), counting with True = 1, index alignment, `Patch` legends, r², and chart formatting (`spines`, `set_major_formatter`, `axhline`/`axvline`, `invert_yaxis`, `loc="left"`, `frameon`, `"{v:+,}"`).
- **Writing:** Claude drafted early versions of some notebook interpretation paragraphs, connector text for the first third of the data story, and my video monologue. I revised these.
- **Workflow:** GitHub/Git troubleshooting and README structure.

**From a teammate:** `TwoSlopeNorm` and `pad_inches=0.25` were adapted from James's `precinct_maps.ipynb`.

### Gabri
- Error fixes and moving files between folders (Claude): https://claude.ai/share/43abb4c6-8287-419f-8e0d-84600a227800
- Converting election data to CSV, plus reminders on appending columns and plotting (Claude); final plots used syntax from course assignments instead: https://claude.ai/share/abea8c29-a398-4a45-bdb1-b7fc9bc5a1c3
