# Lottery Probability Calculator (6/49)

An R Markdown project building the core probability logic for a lottery mobile app, designed to help gambling addicts understand their realistic odds of winning Canada's 6/49 lottery.

## Features

The notebook implements four probability functions intended as the back-end logic for a mobile app:

- **Single ticket probability** — calculates the odds of winning the big prize with one ticket
- **Historical data check** — checks whether a given combination has ever appeared in past Canadian lottery draws
- **Multi-ticket probability** — calculates odds for any number of tickets purchased
- **Partial match probability** — calculates the probability of matching 2, 3, 4, or 5 numbers (smaller prizes)

## Data

- **data_649.csv** — historical Canadian 6/49 lottery draw results; must be placed in the project root before knitting

## Key Results

| Scenario | Probability |
|----------|-------------|
| 1 ticket, jackpot | 0.000007% |
| 6,991,908 tickets (50% of all combinations) | ~50% |
| Match 3 numbers | ~1.77% |
| Match 4 numbers | ~0.097% |
| Match 5 numbers | ~0.002% |

## Requirements

- R 4.0+
- R packages: `tidyverse`

```r
install.packages("tidyverse")
```

## Setup

1. Clone the repository
2. Place `data_649.csv` in the project root
3. Open `notebook.Rmd` in RStudio and knit to HTML

## Project Structure

```
├── notebook.Rmd      # Main analysis notebook
├── data_649.csv      # Historical lottery data (not tracked in git)
└── .gitignore
```
