Nelson Hernandez

Website: https://nelson-hernandez47.github.io

This repository holds the source code for my personal website, where I share data analysis projects I have done in R and SQL. The site is built with Quarto 
and hosted on GitHub Pages.

These are the projects:
Palm Trees: compares the maximum stem height of palm species across palm subfamilies, using the PalmTraits 1.0 database.
Coffee Ratings: compares Coffee Quality Institute ratings of coffee beans by country of origin.
The Office: uses string functions and regular expressions on every line of The Office to look at who speaks the most, how the ratings changed after Michael 
Scott left, and what the stage directions say about each character.
The Office Writers: uses permutation tests to compare the IMDb ratings of episodes written by cast members with the ratings of other episodes, across all 
episodes and within seasons.
Traffic Stops: uses SQL to compare pedestrian and vehicular police stops in Los Angeles, New Orleans, and Oakland, by year and by hour of the day.
The AI Gaydar Study: an ethical analysis of a study that used deep learning to predict sexual orientation from photos of faces.

Each page is a Quarto document (.qmd) in the main folder, and _quarto.yml sets up the website and its navigation bar. Running quarto render in the main folder 
builds every page into the docs/ folder, which GitHub Pages publishes.

To build the site yourself, you need R with the tidyverse, knitr, and schrute packages. The Traffic Stops page also uses the DBI and RMariaDB packages to 
read from a MariaDB database, and it needs the database host, user name, and password saved as TRAFFIC_HOST, TRAFFIC_USER, and TRAFFIC_PWD in a .Renviron file, 
which is not part of this repository.

Each page lists its full sources at the bottom. The data come from PalmTraits 1.0 and the Coffee Quality Institute (both shared through TidyTuesday), 
the schrute R package for The Office, and the Stanford Open Policing Project.
