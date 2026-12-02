# 120 Years of the Olympics: How the Games Evolved to Be Won

DSC 106 Final Project, Team 59 (Philip Cai, Vidit Batta, Rayaan Ahmed).
Live site: https://philipcaiucsd.github.io/dsc106-final59build4/

An interactive D3 story about how the Olympics turned from a small amateur meet into a competition optimized
at every level. Readers make three guesses along the way; each one earns a gold, silver, bronze or no medal,
and a scorecard at the end compares their guesses with the data.

## Features

**Part 1 · Countries**
- *Guess 1:* how many of Rio 2016's 207 countries won a medal, guessed on a grid of flags in medal-table order.
- How widely the medals spread: countries that won a medal, and the top 10's share, at every Games.
- *Guess 2:* the Soviet medal count at the boycotted Moscow 1980 Games.
- Every country's medals since 1896: add countries, switch Summer/Winter and medal types, and measure by
  count, share of all medals, change since a chosen Games, or rank. Stories: the Cold War race, medals
  changing hands, home advantage, Norway's winter reign.
- Small Countries, Big Winners: medals against population (per million people or total), Winter vs Summer,
  with a search box to find any country.
- Which countries turn entries into medals: a flag bubble chart of entries against winrate, filterable by
  individual/team events and sex, with a draggable year window and over/underperformer tables.

**Part 2 · Participation**
- *Guess 3:* draw how the share of women Olympians changed from 1948 to 2016, then see the real line.
- Athletes, women's share and countries at every Games.

**Part 3 · Traits: What does a winner look like?**
- Enter your height and weight (imperial or metric), or pick a TV or film character, to find the sport whose
  average athlete is built most like you. The form shows and enforces the range in the data.
- Scatter plot of every athlete since 1960 with each sport's average, a height trend per sport, and a Play
  button that steps through five Games at a time to show sports pulling away from the average body.
- How old is an Olympian: average age per Games, overall and for any sport.
- Which traits pay off: winrate curves by height, weight, BMI or age, with adjustable bins, a 95% interval
  band, sport search, women vs men, preset scenarios, and a sortable sport breakdown.

**Takeaways:** the main message, your scorecard and medal haul, and six takeaways. Numbered footnotes and
credits are at the bottom of the page.

## Code

- `docs/`: the site (GitHub Pages serves this folder). Every script is an ES module that imports D3 from the
  CDN: `common.js` (shared helpers), `main.js` (Parts 1–3 charts), `guess.js` (the guesses and scorecard),
  `ages.js`, `winter.js`, `winrate.js`, and `decor.js` (banner, chapter bar, scroll motion, confetti).
- `prep/`: Python scripts that build `docs/data/*.json` from the Kaggle data.

## Data

- [120 years of Olympic history: athletes and results](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)
  (Kaggle; mirrored by its author at github.com/rgriff23/Olympic_history).
- Population: World Bank (SP.POP.TOTL, 2010). Country codes: github.com/datasets/country-codes.
- Flags: flagcdn.com, and Wikimedia Commons for countries that no longer exist.

To rebuild the data, put `athlete_events.csv` and `noc_regions.csv` in `raw/`, then run
`python3 prep/prepare_data.py`, `python3 prep/prepare_ages.py`, and
`python3 prep/prepare_build4.py raw <folder with country-codes.csv and pop2010.json>`.

Run locally: `cd docs && python3 -m http.server 8000`, then open http://localhost:8000.
