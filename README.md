# Walmart Retail Analytics

An exploratory R analysis of retail transactions, examining relationships between sales, profit, order quantity and categorical attributes such as customer segment, product category and region.

The R Markdown source contains descriptive plots, contingency tables, chi-squared association tests and correlation analysis. The updated analysis includes Holm-adjusted p-values and expected-cell-count diagnostics to make the interpretation of multiple comparisons more reliable.

**Contents:** [Files](#files) · [Reproduce](#reproduce)

## Files

- [R Markdown analysis](EDA%20on%20WALMART%20RETAIL%20DATA.Rmd)
- [Historical HTML report](EDA%20on%20WALMART%20RETAIL%20DATA.html)
- [Input workbook](Walmart%20Retail%20Dataset.xlsx)

## Reproduce

Open R from the repository root and run:

```r
install.packages(c("knitr", "readxl", "RColorBrewer", "ggplot2", "rmarkdown"))
rmarkdown::render("EDA on WALMART RETAIL DATA.Rmd")
```

The automated workflow executes the R Markdown chunks and checks the statistical calculations. The checked-in HTML is an earlier rendering; regenerate it to see the current analysis.

The tests are exploratory measures of association, not evidence of causal effects. A nonsignificant test does not establish independence.
