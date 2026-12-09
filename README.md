# Patent Influence and Stock Returns

## Research question

Does patent quantity or patent influence predict firms' future abnormal stock returns? Do these return patterns grow over 12-, 36-, and 60-month horizons, and are they stronger for pharmaceutical firms?

## Data sources

The analysis combines U.S. patent metadata and firm links with Compustat North America annual fundamentals and CRSP monthly stock and market-return data, accessed through Wharton Research Data Services (WRDS). Patent grants cover 2011–2019; accounting data cover 2010–2019; stock-return data extend through June 2025 to measure the five-year post-grant window.

The licensed source datasets and extracted `.rds` files are not included. They must be accessed through an authorized WRDS account. Only project code and permitted report outputs should be published.

## Methods

The analysis builds a firm-month panel, measures patent quantity and grant-year-normalized forward citations, and estimates cumulative abnormal returns over 12-, 36-, and 60-month post-grant windows. OLS models include firm controls for size, leverage, book-to-market, profitability, and R&D; industry-interaction models compare pharmaceutical firms with other firms. Robustness checks use fractional allocation of co-assigned patents and citations scaled by lagged R&D.

## Main findings

The report finds positive associations between patent measures and future abnormal returns. Patent quantity has the larger association in the 12-month models, while the patent-influence coefficient increases across longer return horizons. The pharmaceutical interaction for patent influence is positive and grows over the 12-, 36-, and 60-month windows; the corresponding non-pharmaceutical effect is smaller and less consistently significant.

These are predictive associations, not proof of causation. The report notes overlapping return windows, pooled OLS standard errors, retrospective citation measurement, and possible omitted variables as limitations.

## Files and report

- `patent-influence-stock-returns.Rmd` — anonymized analysis source.
- `index.html` — add the knitted HTML report here after rendering the R Markdown file.

The R Markdown source expects the WRDS extracts locally when it is knitted. Keep those data files outside this public repository. Once `index.html` is added, enable GitHub Pages from `main` and the repository root to publish the report.
