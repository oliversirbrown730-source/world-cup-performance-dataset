README.md

Software and platform

1.  R version: 4.6.1.

2.  Base R packages: stats, graphics, grDevices, utils, datasets, methods, base.

3.  Additional packages used: tidyverse, rvest, jsonlite, httr2. The tidyverse provides dplyr, readr, tidyr, stringr, purrr, tibble, and ggplot2.

4.  Platform: RStudio / Posit environment with Quarto and GitHub. Operating system and exact package versions should be recorded from the final execution environment; they have not been independently confirmed.

Documentation map

The following directory tree, based on TIER Protocol 4.0 and the DSC 210 project requirements, shows how the project files are organized.

``` text
world-cup-performance-dataset/
├── README.md
├── data/
│   ├── imported_data/
│   │   ├── fifa_rankings.csv
│   │   ├── world_cup_players.csv
│   │   ├── world_bank_population.rds
│   │   ├── fifa_confederations.csv
│   │   ├── fox_world_cup_stats.csv
│   │   ├── world-cup-2026-final-standings.json
│   │   └── metadata/
│   │       ├── fifa_rankings_source.txt
│   │       ├── world_cup_players_source.txt
│   │       ├── world_bank_population_source.txt
│   │       ├── fifa_confederations_source.txt
│   │       ├── fox_world_cup_stats_source.txt
│   │       └── world-cup-2026-final-standings_source.txt
│   └── cleaned_data/
│       ├── team_averages.csv
│       ├── world_cup_teams.csv
│       └── metadata/
│           ├── team_averages_source.txt
│           └── world_cup_teams_source.txt
├── scripts/
│   ├── import.qmd
│   └── cleaning.qmd
└── output/
    ├── final_data.csv
    └── metadata/
        ├── final_data_source.txt
        └── final_data_codebook.txt
```

Reproduction

1.  Begin by opening the RStudio project and loading the necessary packages in the first code block of import.qmd. Make sure the imported data, cleaned data, scripts, and output folders are organized correctly.

2.  In import.qmd, run the first code block to import the FIFA rankings CSV. Move into cleaning.qmd and run the corresponding code block to standardize the country names using str_replace_all().

3.  Return to import.qmd and run the web-scraping code to collect the 2026 World Cup squad information from Wikipedia. Combine the squad tables into one dataframe containing player information for all 48 teams and save the results as world_cup_players.csv.

4.  In cleaning.qmd, run the code block to extract player ages from the date-of-birth column and convert them to numeric values. Then group the players by team to calculate average squad age and average international caps. Join these averages with the FIFA rankings to create the initial world_cup_teams dataframe.

5.  Return to import.qmd and run the World Bank API request to collect 2025 population data for all countries. Parse the JSON response and save the data as world_bank_population.rds.

6.  In cleaning.qmd, load the population data and use unnest_longer() and unnest_wider() to convert the nested observations into a tibble. Remove missing population values and empty country codes. Then standardize the country names and join the population information with world_cup_teams.

7.  Continue in cleaning.qmd to create a small tibble containing the official 2025 population estimates for England and Scotland. Use left_join() and coalesce() to fill the missing population values for these two teams.

8.  In import.qmd, import the FIFA confederations CSV. Move into cleaning.qmd and select the country names and confederations. Use distinct() to remove repeated observations, standardize the country names, and join the confederation data with world_cup_teams.

9.  Return to import.qmd and run the FOX Sports web-scraping code to collect tournament statistics. Extract the HTML table containing games played, goals scored, goals conceded, and expected goals. Save the resulting dataframe as fox_world_cup_stats.csv.

10. In cleaning.qmd, select and rename the necessary FOX Sports columns. Use mutate() to calculate goal differential by subtracting goals conceded from goals scored. Additionally, calculate goals per game by dividing goals scored by games played and rounding to two decimal places. Standardize the team names and join these statistics with world_cup_teams.

11. In import.qmd, import the downloaded JSON file containing the final tournament standings. Move into cleaning.qmd and use unnest_longer() and unnest_wider() to organize the records into a tibble. Standardize the team names, convert final placement to numeric values while preserving the tied seventh-place ranking, and join the results with world_cup_teams.

12. Finally, run the remaining code blocks in cleaning.qmd to select and organize the 13 variables included in the final dataset. Check for missing values and duplicate teams, confirm that the dataframe contains 48 observations, and export the cleaned results as a CSV file. Save the final dataset in the output folder along with its codebook and source metadata.
