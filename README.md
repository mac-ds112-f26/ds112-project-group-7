# Income and Twitter Activity Across U.S. States (2013–2023)

**COMP/STAT 112 — Final Project**  
**Authors:** Lionel Liu and Hazel Chen

## Project Overview

This GitHub repository contains the code, data analysis, visualizations, and final report for our COMP/STAT 112 project.

Our project explores the relationship between per capita personal income and Twitter activity across U.S. states from 2013 to 2023. We combine state-level Twitter activity data with personal income and population data to investigate whether states with higher income levels tend to have more Twitter activity per person.

We also examine how this relationship changes over time and how it differs among states with different population densities and income growth rates.

### Research Questions

1. How does the relationship between per capita personal income and tweets per capita across U.S. states vary from 2013 to 2023?
2. How does this relationship vary across states with different population densities?
3. How does this relationship differ between states with slow and fast income growth?

## Data Sources

Our project uses two main datasets:

**1. Twitter Activity Data**

- File: `flourishingStateYear.csv`
- Source: Human Flourishing Geographic Index, Harvard Dataverse
- Contains state-level Twitter-based indicators and tweet counts across multiple years.
- We use the number of tweets and state population to calculate tweets per capita.

**2. Personal Income and Population Data**

- File: `CAINC1__ALL_AREAS_1969_2025.csv`
- Source: U.S. Bureau of Economic Analysis (BEA), CAINC1
- Provides annual state-level personal income and population data.
- We use per capita personal income (PCPI) and population from 2013 to 2023.

We also use the built-in R dataset `state.x77` to calculate state population density.

## Software Requirements

The project was developed using R, RStudio, Quarto, and the tidyverse package collection.

| Software | Version |
|---|---|
| R | 4.5.2 (Lionel) / 4.6.1 (Hazel) |
| RStudio | ‘2026.9.0.174’ |
| Quarto | 1.8.27 |
| tidyverse | 2.0.0 |
| ggplot2 | 4.0.4 |
| ggthemes | 7.0.0 |

The project also uses `renv` to manage R package dependencies. The repository includes an renv.lock file for managing package dependencies. Some packages may need to be installed separately if the lockfile has not been updated..

Different R versions were used by team members, so installing the project dependencies and testing the complete report is recommended when setting up the project on another computer.

## How to Run the Project

### Step 1: Install the Required Software

Install R, RStudio, and Quarto if they are not already installed.

- R: https://cran.r-project.org/
- RStudio: https://posit.co/download/rstudio-desktop/
- Quarto: https://quarto.org/docs/get-started/

### Step 2: Download the Repository

Clone the repository using Git,

Alternatively, select **Code → Download ZIP** on GitHub and extract the downloaded folder.

Open the project folder in RStudio.

### Step 3: Check the Data Files
Make sure the required datasets are available in the `data/raw/` folder:

data/raw/flourishingStateYear.csv
data/raw/CAINC1__ALL_AREAS_1969_2025.csv

The project requires these files to run successfully. File paths must remain consistent with those used in the Quarto documents.

### Step 4: Set Up R Packages
This project uses `renv` to record package dependencies.
Install `renv` if necessary:
```r
install.packages("renv")
```
To reproduce the package environment recorded in `renv.lock`, open the project in RStudio and run:
```r
renv::restore()
```
This may install or change package versions to match the lockfile.
Alternatively, the main packages used in our analysis can be installed with:
```r
install.packages(c("tidyverse", "ggthemes"))
```

### Step 5: Render the Report

Open the project in RStudio and run the following command in the Terminal:

```
quarto render
```

Alternatively, use the **Render** option in RStudio.
Quarto will execute the R code, generate the visualizations, and create the project website.
The rendered website is saved in:
Open this file in a web browser to view the report locally.


**Main files:**

- `index.qmd`: Main data story report, including research questions, analysis, and visualizations.
- `_quarto.yml`: Configuration for the Quarto website.
- `eda/`: Individual exploratory data analyses prepared by team members.
- `data/raw/`: Original datasets used for the analysis.
- `renv.lock`: Records the R package environment.
- `docs/`: Contains the rendered HTML website.

## Expected Output

After successfully rendering the project, the main output is an HTML data story report titled **Income and Twitter Activity Across U.S. States**.

The report includes five main visualizations:

1. **Income and Twitter Activity in 2023:** A scatterplot showing the relationship between PCPI and tweets per capita across states.
2. **Income and Twitter Activity Across Years:** A series of scatterplots comparing the relationship from 2013 to 2023.
3. **Income and Twitter Activity by Population Density:** Scatterplots comparing states with low, medium, and high population densities in 2023.
4. **Average Pearson Correlation by Population Density:** A bar chart comparing the average annual correlations for the three density groups.
5. **Income and Twitter Activity by Income Growth:** Scatterplots comparing states with slow and fast income growth from 2013 to 2023.

Each scatterplot includes a fitted linear regression line to help visualize the relationship between the variables.

The website also contains the exploratory data analysis pages for both team members.

The final rendered report is designed to display the visualizations and explanations without unnecessary R code, warning messages, or intermediate data-cleaning outputs.

## Project Website

The published project website can be accessed here:
https://mac-ds112-f26.github.io/ds112-project-group-7/

## Limitations

Twitter activity does not necessarily represent the entire population of each state. Differences in Twitter usage and data collection may influence the results.
Income growth is measured using nominal per capita personal income without adjusting for inflation. In addition, our findings describe statistical relationships rather than causal effects.

