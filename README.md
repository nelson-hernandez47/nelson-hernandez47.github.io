# Nelson Hernandez

Website: <https://nelson-hernandez47.github.io>

This repository holds the source code for my personal website, where I share data analysis projects I have done in R and SQL. The site is built with [Quarto](https://quarto.org) and hosted on GitHub Pages.

## Projects

- [Palm Tree Heights by Subfamily](https://nelson-hernandez47.github.io/palmtrees.html): compares the maximum stem height of palm species across palm subfamilies, using the PalmTraits 1.0 database, with an interactive plotly version of the main plot.
- [Coffee Ratings by Country](https://nelson-hernandez47.github.io/coffee.html): compares Coffee Quality Institute ratings of coffee beans by country of origin, with an interactive plotly version of the main plot.
- [Text Analysis of The Office](https://nelson-hernandez47.github.io/theoffice.html): uses string functions and regular expressions on every line of The Office to look at who speaks the most, how the ratings changed after Michael Scott left, and what the stage directions say about each character.
- [The Office Writers and IMDb Ratings](https://nelson-hernandez47.github.io/officewriters.html): uses permutation tests to compare the IMDb ratings of episodes written by cast members with the ratings of other episodes, across all episodes and within seasons.
- [Pedestrian and Vehicle Police Stops (SQL)](https://nelson-hernandez47.github.io/traffic-stops.html): uses SQL to compare pedestrian and vehicular police stops in Los Angeles, New Orleans, and Oakland, by year and by hour of the day. Each plot has a colorblind mode tab that redraws it with the colorblind-friendly palette from the ggthemes package.
- [Data Ethics: The AI Gaydar Study](https://nelson-hernandez47.github.io/ethics.html): an ethical analysis of a study that used deep learning to predict sexual orientation from photos of faces.
- [Presentation: Interactive Graphs](https://nelson-hernandez47.github.io/presentation.html): a short Quarto revealjs presentation on the interactive plotly versions of the Palm Trees and Coffee Ratings graphs, and on colorblind mode.

## How the site is built

Each page is a Quarto document (`.qmd`) in the main folder, and `_quarto.yml` sets up the website and its navigation bar. Running `quarto render` in the main folder builds every page into the `docs/` folder, which GitHub Pages publishes.

To build the site yourself, you need R with the tidyverse, knitr, plotly, ggthemes, and schrute packages. The Traffic Stops page also uses the DBI and RMariaDB packages to read from a MariaDB database, and it needs the database host, user name, and password saved as `TRAFFIC_HOST`, `TRAFFIC_USER`, and `TRAFFIC_PWD` in a `.Renviron` file, which is not part of this repository.

## Data sources

Each page lists its full sources at the bottom. The data come from PalmTraits 1.0 and the Coffee Quality Institute (both shared through TidyTuesday), the schrute R package for The Office, and the Stanford Open Policing Project.