---
title: AI Disclosure
---

# AI Disclosure

We used AI tools to build this project. This page describes what they did and what we did ourselves.
The questions, the design choices, and the review of every result were ours.
AI worked as a tool for writing code and text, and we checked what it produced.

## Where AI Was Used

- **Data Processing.** The code that builds the data tables from the OWID dataset was written with AI, working from the questions we agreed on in Milestone 1.
- **Sketches.** The Matplotlib sketches were generated with AI from our written design choices.
- **This Site.** The Observable Framework app, its d3.js charts, its styling, and its page text were written with AI.
- **Project Writing.** AI helped draft the proposal, report, and poster text, which we then reviewed and edited.
- **Poster.** AI exported the poster charts from this site.

## Who Did What

### Yathin Reddy Duvuru

**Tools:** Codex GPT 6-Sol (OpenAI) for the sketches and data code, and Claude Code with Sonnet 5.5 (Anthropic) for this site and the poster figures.

- AI wrote the code that builds the data tables from the full OWID dataset, given the Milestone 1 questions.
- I chose the plot types, color scales, color schemes, legends, and axis scales for the Q2–Q4 sketches. AI wrote and refined the Matplotlib code.
- For this site, I supplied a notebook from an earlier course assignment as a reference for the low-level d3.js style I wanted, and AI recreated the sketches in d3.js from it.
- AI also wrote the CSS for the interactive elements, including full screen, and the extra interactivity we added in response to feedback.
- I reviewed the generated code to confirm it uses the data tables correctly and implements the designs. Automated tests check data selection, source totals, and plot structure.
- AI was only ever a syntax generation tool. I performed the design process, choices, and iteration.
- Milestone 4: AI added styling to declutter the interactive elements, and I used it to query figures and examples for the write-up so the numbers are correct.
- Final Poster: AI exported the charts from the running app as 300 DPI PNGs and enlarged the tick labels, legends, and titles to be readable in print. The content of the visualizations was not modified. I compared the images against the app and checked the text sizes.

### Yusuke Katsuki

**Tools:** Claude Code (Anthropic; mostly Claude Opus 5.5, occasionally Sonnet 5.5) throughout, and Codex (OpenAI; GPT-6 Astra) for parts of the Milestone 2 report and for reviews in Milestones 4 and 5.

- Milestone 1: AI helped brainstorm the problem statement, dataset, and six questions, and draft the proposal text. I reviewed each section.
- Milestone 2: AI set up the repository and wrote the data build script, its checks, and the sensitivity table. I chose the minimal setup with two shared tables. I drafted the Q1, Q5, and Q6 chart forms, and AI refined them and wrote the plotting code. I reviewed the figures and requested changes, such as the fossil colors and showing the Q5 country detail as lines. AI produced the report outline, draft, and wording edits I asked for. I reviewed the draft and wrote the report.
- Milestone 3: AI wrote the d3.js code and page text for Q1, Q5, and Q6, including the changes made after Milestone 2 feedback and the matched-pair chart. I checked every page and opened the pull request.
- AI drafted my sections of the report from the page text and captured the chart images. I reviewed and edited them.
- Milestone 4: AI rewrote the Q1, Q5, and Q6 pages to match the Q2–Q4 structure and drafted my report sections, and Codex checked the numbers and wording. I chose which feedback to address and reviewed every change.
- Milestone 5: AI drafted my poster sections (Q1, Q5, Q6, and the Conclusion) from the Milestone 4 report, placed them in Canva, and drafted the Workload Breakdown, Links, and the Milestone 4–5 parts of my report statement. Codex checked them against the report and the assignment. I chose the charts and headline claims and edited the final text.
