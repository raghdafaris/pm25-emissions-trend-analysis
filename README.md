# PM2.5 Emissions Trend Analysis (U.S. EPA, 1999–2008)

Exploratory analysis of fine particulate matter (PM2.5) emissions in the United States, using the U.S. Environmental Protection Agency's National Emissions Inventory (NEI) for 1999, 2002, 2005 and 2008.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Questions and scripts
| Script | Question | Chart |
|---|---|---|
| `Q1.R` | Have total U.S. PM2.5 emissions decreased from 1999 to 2008? | `plot1.png` |
| `Q2.R` | Have total emissions decreased in Baltimore City, Maryland? | `plot2.png` |
| `Q3.R` | Which source types (point, non-point, on-road, non-road) increased or decreased in Baltimore? | `plot3.png` |
| `Q4.R` | How have emissions from coal combustion sources changed across the U.S.? | `plot4.png` |
| `Q5.R` | How have motor vehicle emissions changed in Baltimore? | `plot5.png` |
| `Q6.R` | How do Baltimore's motor vehicle emissions compare with Los Angeles County? | `plot6.png` |

## Approach
- Load the NEI emissions records and the Source Classification Code (SCC) lookup table.
- Filter by location (FIPS code) and by source category, using the SCC table to find coal-combustion and vehicle sources.
- Aggregate total emissions per year and compare trends with base R and ggplot2 charts.

## Data
`exdata_data_NEI_data.zip` contains `summarySCC_PM25.rds` (emissions) and `Source_Classification_Code.rds`. Unzip it into the repository folder before running the scripts.

## How to run
```r
source("Q1.R")   # writes plot1.png; repeat for Q2–Q6
```

**Tools:** R · base graphics · ggplot2
