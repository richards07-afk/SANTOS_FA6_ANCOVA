# Formative Assessment 6 — ANCOVA and Linear Contrasts

## Files
- `SANTOS_FA6_ANCOVA.Rmd` — complete R Markdown source, analysis code, tables, plots, diagnostics, interpretations, and reproducibility instructions.

## Dataset
The report uses R's built-in `iris` dataset (150 observations). It does not download, generate, or simulate observations.

## Variables
- Response: `Sepal.Width`
- Categorical factor: `Species`
- Covariate: `Sepal.Length`
- Species order: Setosa, Versicolor, Virginica

## Requirements
- R (4.x recommended)
- R packages: `rmarkdown`, `knitr`, `emmeans`, `car`
- Pandoc (normally bundled with RStudio)

The R Markdown setup chunk installs missing packages from CRAN.

## Reproduce
Open `SANTOS_FA6_ANCOVA.Rmd` in RStudio and click **Knit**, or run:

```r
rmarkdown::render("SANTOS_FA6_ANCOVA.Rmd", output_format = "html_document")
```

The output is `SANTOS_FA6_ANCOVA.html`.

## Important interpretation note
The report tests the Species × Sepal.Length interaction before interpreting species differences. If the interaction is significant, it retains the interaction model and evaluates the two specified orthogonal contrasts at the overall sample mean of Sepal.Length. Those comparisons are conditional on that reference value.
