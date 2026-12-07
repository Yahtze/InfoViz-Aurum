# Aurum: Cleaner Share, More Fossil Power? (Working Title)

CS-GY 6313 Information Visualization (NYU, Fall 2026), group project.
Team Aurum: Yathin Reddy Duvuru (yd3288), Yusuke Katsuki (yk3183).
Data source: [Our World in Data](https://ourworldindata.org/energy), `owid_energy` dataset.

Many countries raised the share of clean electricity between 2000 and 2024.
We ask whether they also generated less electricity from fossil fuels.
Of the 79 countries (out of 108 compared) that raised their clean share, 44 still generated more fossil electricity.

## Milestones

The report submitted for each milestone is kept in `reports/`.

| Milestone | Report |
|---|---|
| M1: Proposal | [PDF](reports/milestone1Report.pdf) |
| M2: Sketches (Nov 2) | [PDF](reports/milestone2Report.pdf) |
| M3: D3 Implementation (Nov 16) | [PDF](reports/milestone3Report.pdf) |
| M4 | [PDF](reports/milestone4Report.pdf) |
| M5: Final Submission (Dec 7) | [PDF](reports/milestone5Report.pdf) |

Final poster: [PDF](InfoVizPoster.pdf), [PNG](InfoVizPoster.png)

## Submission Commits

The last commit before each deadline (11:59 PM Eastern). Earlier commits may not contain that milestone's PDF, so find the PDFs for all milestones in `reports/` in the current state of the repository.

| Milestone | Deadline | Commit |
|---|---|---|
| M1: Proposal | Oct 19 | None (the repository's first commit, `91339b5`, is from Oct 25) |
| M2: Sketches | Nov 2 | `793e9e3` |
| M3: D3 Implementation | Nov 16 | `ddb3f82` |
| M4 | Nov 30 | `563a50e` |
| M5: Final Submission | Dec 7 | `a89d33c` (the commit following this one was the last commit) |

## Questions

1. How has the global electricity mix changed from 2000 to 2024, in both percentage shares and absolute generation (TWh)?
2. How do countries compare in their clean electricity shares in 2024, which have the highest and lowest shares, and what is each country's electricity generation mix made of?
3. Which countries experienced the largest increases or decreases in clean share between 2000 and 2024, and how did that change unfold over the years?
4. In the countries with the largest increases and decreases in clean share, how much did wind, solar, hydro, nuclear, bioenergy, and other renewables each contribute, and how did each country's mix of clean sources change from year to year?
5. Which countries increased their clean share while also reducing fossil-fuel generation, and which increased their clean share but still generated more?
6. How do electricity demand growth and the initial mix in 2000 differ between countries that reduced fossil-fuel generation and those that did not?

## Run the App

The interactive app is an [Observable Framework](https://observablehq.com/framework/) project (pages in `src/`, config in `observablehq.config.js`).
It needs Node.js 18 or later.

```sh
npm install
npm run dev
```

`npm run dev` starts the live preview, usually at <http://127.0.0.1:3000>. Pages reload as you edit them.
To check that every page compiles, run `npm run build`; the static site is written to `dist/`.
The app reads the tables in `data/processed/`, so rebuild them with the steps under Rebuild the Data if they change.

## Layout

```
src/               the Observable Framework app (pages, components, data loaders)
prep/report_q234.py      source-data processing and checks
prep/report_q156.py      the Q1, Q5, and Q6 report and its tables
sketches/          configurable Matplotlib EDA views (not the final D3 app)
tests/             data-selection, configuration, map, and report tests
reports/           data-handling reports, sample tables, and feature dictionaries
data/raw/          pinned copies of the source files (do not edit)
data/processed/    the tables, made by prep/report_q234.py (do not edit by hand)
outputs/           exported sketch figures
```

## Tables

Two tables cover all six questions. Each chart picks its rows with a filter.

| Table | One row per | Used for |
|---|---|---|
| `country_year.csv` | country (and World) × year, 2000–2024 | Q1: `country == "World"` · Q2: `year == 2024 && country != "World"`, then sort by `clean_share_pct` (highest first, blanks last) · Q5 detail view: the selected country |
| `comparison_2000_2024.csv` | country, the 108 compared | Q3–Q4, and a check for Q5–Q6: the 2000 and 2024 values, the changes, demand growth, and the 2000 mix (the Q5–Q6 sketches recalculate them from `country_year.csv` for the configured dates; the Q1, Q5, and Q6 report always uses the fixed 2000–2024 baseline) |
| `robustness.csv` | setting | the main result for other start years and TWh thresholds |

## Rebuild the Data

Install [uv](https://docs.astral.sh/uv/getting-started/installation/). Python 3.11 or later is supported;
`.python-version` selects Python 3.12 for local runs.

```sh
uv sync --locked
uv run python prep/report_q234.py
```

`pyproject.toml` declares dependencies; `uv.lock` records the resolved versions.
Use `uv add <package>` to add a dependency. There is no separate pip requirements file.

The script rebuilds the current baseline tables in `data/processed/` and checks the numbers. It stops with an error if the main result changes.
The old `comparison_2010_2024.csv` stays unchanged for reference. The current baseline uses `comparison_2000_2024.csv`.
The rules (which rows count as countries, which years, how missing values are handled) are commented at the top of `prep/report_q234.py`.

## Initial EDA Sketches

The Matplotlib sketches are preliminary; the Observable Framework app is the real deliverable.
See `sketches/` for the code and `outputs/` for the exported figures.

```sh
uv run python -m sketches --preview outputs/sketchesQ2-4.png
uv run python -m unittest discover -s tests -v
```

## Reports and Sample Tables

See `reports/` for the data-handling reports, sample tables, and feature dictionaries.

## Data Notes for Sketching

- **Which countries:** Q1 uses the World row. Q2 uses every country (221). Q3–Q6 compare 108 countries:
  those with data in both 2000 and 2024 and at least 10 TWh of generation in 2024. Q6 leaves out the 4
  of them with no fossil generation in either year, so it compares 104.
- **Blank means unknown, not 0.** Q2 has 25 countries with no 2024 clean share (Ukraine is one). Show them as "no data".
- **The map can't draw 8 of Q2's places** (`on_map` = false in `country_year.csv`), including Gibraltar,
  which has one of the lowest shares (0%). Pair the Q2 map with a ranked list.
- **"Clean" includes nuclear**, and shares are shares of generation, not of demand.

## Data

- **Energy:** Our World in Data, `owid_energy` (CC BY 4.0).
  <https://catalog.ourworldindata.org/energy/owid_energy/owid_energy.csv> · documentation: <https://github.com/owid/energy-data>.
  That URL always serves the latest version, so we use a copy pinned to the 30 Sep 2026 version: `data/raw/owid_energy_2026-09-30.csv`.
- **World map:** world-atlas 2.0.2, `countries-50m.json` (ISC license, made from Natural Earth).
  <https://cdn.jsdelivr.net/npm/world-atlas@2.0.2/countries-50m.json> · pinned copy in `data/raw/`.

## AI Use

Course policy allows generative AI if we disclose which parts it produced. We are responsible for any errors, and we can explain all submitted work.

Yusuke used Claude Code (mostly Claude Opus 5.5, occasionally Sonnet 5.5) and Codex (GPT-6 Astra). Yathin used Codex (GPT 6-Sol) and Claude Code (Sonnet 5.5).

| Date | Tool | What it produced | How we checked it |
|---|---|---|---|
| 2026-10-18 | Claude Code (Anthropic) | The M1 proposal text: brainstorming problem statement, dataset, and the six questions. | Yusuke reviewed each section |
| 2026-10-25 to 10-26 | Claude Code (Anthropic) | The repository setup, the data build script (`prep/report_q234.py`) with its checks, and the sensitivity table. Yusuke chose a minimal setup with two shared tables | Yusuke and Yathin reviewed and merged it |
| 2026-10-27 to 10-31 | Claude Code (Anthropic) | Q1, Q5, and Q6 sketch draft based on Yusuke's designs: Yusuke drafted the chart forms, and Claude refined them. | Yusuke reviewed the figures and asked for changes (fossil colors, Q5 detail as lines) |
| 2026-10-27 to 11-02 | Claude Code (Anthropic), Codex (OpenAI) | The report outline and the draft; wording edits Yusuke asked for | Yusuke reviewed the draft and wrote the report |
| 2026-11-14 | Claude Code (Anthropic) | All the D3 code and text for the Q1, Q5, and Q6 pages, and addressed the M2 feedback, including the matched-pair chart | Yusuke checked all of them and created the PR |
| 2026-10-31 | Codex (OpenAI) | The Python code that builds the data tables from the full OWID dataset, written entirely by AI from the domain questions agreed in M1. The Matplotlib syntax for the Q2–Q4 sketches, written from design choices Yathin made: the plot types, color scales and color schemes, legend use, and axis scales. AI generated and iteratively refined the syntax, and only turned these choices into code | Yathin manually reviewed the code for correct use of the derived data tables and any transformations. Automated tests check data selection, source totals, and plot structure |
| 2026-11-12 | Claude Code with Sonnet 5.5 (Anthropic) | The Observable Framework app (M3). Yathin passed a notebook from a course assignment as reference syntax for low-level d3.js, and AI used it to recreate the Matplotlib sketches in d3.js. The CSS styling of all interactive elements, including the full screen capability. The additional interactivity features added in response to feedback. AI was only ever a syntax generation tool; Yathin performed the design process, choices, and iteration | Yathin manually verified that the code implements the designs correctly and follows the low-level d3.js syntax requirements |
| 2026-11-14 | Claude Code (Anthropic) | Yusuke's sections of the M3 report (Q1, Q5, Q6, his part of the changes since M2, and his AI statement), drafted from the page text, and the chart images | Yusuke reviewed and edited them |
| 2026-11-24 to 11-29 | Claude Code with Sonnet 5.5 (Anthropic) | Additional styling to declutter the interactive elements. Figures and examples queried to support the M4 visualization write-up | Yathin used the queried figures to ensure the numbers in the write-up are correct |
| 2026-11-24 to 11-29 | Claude Code (Anthropic), Codex (OpenAI) | Claude Code rewrote the Q1, Q5, and Q6 pages to match the Q2–Q4 structure and drafted Yusuke's M4 report sections. Codex checked the numbers and wording | Yusuke chose which feedback to address and reviewed every change |
| 2026-11-30 to 12-07 | Claude Code (Anthropic), Codex (OpenAI) | Claude Code drafted Yusuke's poster sections (Q1, Q5, Q6, and the Conclusion) from the M4 report, placed them in Canva, and drafted the Workload Breakdown, Links, and the M4–M5 parts of his AI statement. Codex checked them against the report and the assignment | Yusuke chose the charts and headline claims and edited the final text |
| 2026-12-06 | Claude Code with Sonnet 5.5 (Anthropic) | The poster figures. AI exported the charts from the running app as 300 DPI PNGs and enlarged the tick labels, legends, and titles so they are readable on the printed poster. The content of the visualizations was not modified | Yathin compared the exported images against the app and checked that the text sizes are readable at the printed size |
