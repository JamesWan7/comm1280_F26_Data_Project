# Red on Paper, Blue at the Polls?
### Exploring Election Data in Bucks County, Pennsylvania

**Pritika Kharkwal · Gabri Kurtzer-Ellenbogen · James Wan**
Final Data Project · COMM 1280: Data Science for Communication · University of Pennsylvania · Fall 2026

---

## Project Overview
Bucks County, the suburban county just northeast of Philadelphia, is one of the most closely watched counties in Pennsylvania on election night. Between 2018 and 2025, it flipped from majority-Democratic to majority-Republican *on paper*. But registering isn't voting.

We analyze **17 elections** (every primary and general from Spring 2018 through Spring 2026) across all **304 precincts** to ask: **if Bucks County turned red on paper, who actually shows up at the polls, and where?**

> **Important:** our data shows **who turned out, by party registration**, not who anyone voted for.

## Final Deliverables
- **[Data Story](data_story/README.md)**: the full narrative, with maps and charts
- **[The Three of Us Cam](LINK-TO-VIDEO)**: our creative output, an election-night-style breakdown of our findings
- **[Data Analysis](data_analysis/)**: cleaning, analysis, and mapping notebooks
- **[Data](data/)**: raw precinct files and our county summary file
- **[Presentations](presentations/)**: our initial and progress-update slides

## Research Questions
1. Did Bucks County actually turn Republican on paper, and who gained or lost?
2. Where did registration change the most?
3. Does registration match who actually turns out?
4. How does turnout differ across on-years, off-years, primaries, and generals?

## Key Findings
**1. Bucks flipped red on paper.**
Democrats led registration by about 10,400 in 2018; by 2025, Republicans led by about 10,200. That's a swing of roughly 20,600 voters, and the lines crossed between 2023 and 2024.

**2. Republicans gained; they didn't just benefit from Democrats leaving.**
From 2018 to 2025, Republicans added 16,791 registered voters, "Other" (independents and third parties) added 10,995, and Democrats lost 3,813. "Other" grew fastest: +14.6%.

**3. Two Bucks Counties.**
223 of 304 precincts (73%) got redder on paper. The biggest shifts were in Lower Bucks: Bristol Borough (+23.1 points), Bristol Township (+16.4), Falls (+14.6). Upper Makefield (−8.7), Doylestown Township (−7.9), and Solebury (−7.6) moved the other way.

**4. Republicans usually turn out at higher rates…**
Republicans had the higher turnout rate in every on-year general (2018, 2020, 2022, 2024) and in the 2019 and 2021 off-year generals.

**5. …until recent off-years.**
Democrats out-turned-out Republicans in 2023 (47.0% vs 45.0%) and 2025 (57.9% vs 50.1%). The number of precincts where Democrats turned out at a higher rate jumped from 57 in 2024 to 288 in 2025.

**6. Red on paper, blue at the polls.**
In November 2025, 44 precincts had more registered Republicans but more Democratic voters. Precincts that moved red on paper were barely more likely to turn out Republican (r ≈ 0.17).

*These are descriptive patterns in aggregate precinct data. They don't explain why registration changed (party switching, new registrants, and voter-roll updates look identical in this data) and don't establish cause.*

## Data Sources
- **Bucks County precinct turnout-by-party files, 2018–2026**: https://www.buckscounty.gov/186/Voter-Statistics
- **Bucks County precinct boundaries (GeoJSON)**

- Brainstorming document with all rough drafts/notes: https://docs.google.com/document/d/1sjWeI0OyZ6-yINxfIJGi7ReOu9K-7fwMJyH9-MgOh78/edit?usp=sharing

## Repository Structure
| Folder | What's inside |
|---|---|
| `data/` | 17 raw precinct files, precinct map GeoJSON, `summary_data.csv` (county totals per election) |
| `data_analysis/Turnout vs registration analysis.ipynb` | **Pritika**: registration vs turnout by county, precinct, and town; paper-vs-polls map; correlation |
| `data_analysis/Aggregations.ipynb` | **Gabri**: countywide turnout and registration trends by party, on-years vs off-years, primaries vs generals |
| `data_analysis/precinct_maps.ipynb` | **James**: Republican-vs-Democratic turnout-gap maps for every election |
| `data_analysis/output/` | All figures and tables, organized by type (`registration/`, `maps/`, `correlation/`, `tables/`, `turnoutbyyear/`, `rd_turnout_diff/`) |
| `data_story/` | Data story and creative output |
| `presentations/` | Project slides |

## Methodology
We used Python (pandas, NumPy, matplotlib, geopandas) to:
- combine all 17 election files into one table;
- compute registration (voted + did not vote), the Republican registration lead, and each party's turnout rate;
- compare 2018 and 2025 at the precinct and town level;
- join results to precinct boundaries to map them.

**A data quirk we handled:** odd-year files include two small branch precincts (Hilltown Twp *Fairhill 2A* and New Britain Twp *West 2A*) that don't appear in even years. We merged each into its parent precinct and verified that county totals were identical before and after, so no voters were lost.

## Reproducibility
Run each notebook top to bottom from the `data_analysis/` folder (**Kernel → Restart Kernel and Run All Cells**). Figures save automatically to `data_analysis/output/`.
<!-- Only add a line like "All notebooks ran successfully from a fresh kernel on [date]" once you've actually done it. -->

## Limitations
- Turnout by party is not vote choice.
- We can't tell why registration changed.
- "Other" combines unaffiliated voters and all minor parties.
- Off-year and presidential-year turnout behave differently, so single elections shouldn't be over-read.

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

### James
- James: No AI tools used.
