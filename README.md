# Malawi insurance data

Malawi's life and non-life insurance market, from the annual reports of the Registrar of Financial Institutions at the Reserve Bank of Malawi. Part of a set of country repositories that share one structure with the Kenya data.

**Explorer:** https://claude.ai/artifact/1aUK7T6vtHZJc8utZ8r4rY

**Country profile:** [COUNTRY_PROFILE.md](COUNTRY_PROFILE.md) has the main indicators, premium by class and every insurer's premium for the latest two years, in local currency and US dollars. The explorer's Country profile page shows the same for every year, and `data/processed/country_profile.csv` holds the table. Rebuild with `python tools/country_profile.py`.

**Registered companies:** the explorer lists insurers and reinsurers by year on one page, and brokers and other licensed firms on another, one type at a time. `reference/register.csv` holds the names as printed, with the source; `reference/register_counts.csv` holds the numbers the regulator (or insurers' federation) published; `data/processed/register.csv` is the joined table. `reference/register_aliases.csv` holds the names joined by hand (renames and spellings); correct it there if a link is wrong. The `basis` column says where a name comes from: `register` is a printed list for that year, `filings` or `returns` means the insurer reported figures for the year (used when no list is available, so a licensed company that did not report is missing), and `licence_date` means the year was worked out from the licence date on a later list (so companies that have since closed are missing). Individual agents are counted, not named. Rebuild with `python tools/register.py`.

**Filled gaps (asterisk):** for a year with no published list of a type of company, a company is added when it is on both the last list before the gap and the first list after it. These rows have the basis `filled` and carry an asterisk in the explorer. Gaps longer than two years are left empty; the limit is in `reference/register_options.csv`. A firm that joined or left inside the gap is missing, so the filled number is a minimum. An insurer left off a published list is also added if it reported figures for that year and is in the data before and after. Filled rows are never used to work out who joined or left. Used for loss adjusters in 2017.

## What is here

Each annual report has appendix tables with five years of general insurance by class (premium, reinsurance, earned premium, claims, underwriting result), life premium by product, and premium and assets for every insurer. Claims ratios for group risk and individual life come from the reports' text and charts.

1,199 values on standard lines, 14 insurers, 2008 to 2026.

| File | What it is |
|---|---|
| `reference/figures.csv` | Every figure taken from the reports, with file, page and table |
| `data/processed/life_consolidated.xlsx` | Everything for Excel |
| `data/processed/life_annual_by_company.csv` | Per insurer, year and line: premium, claims, ratios, share, rank |
| `data/processed/life_market_by_line.csv` | The market per year and line |
| `data/processed/life_standard.csv.gz` | Every value on standard lines, in local currency and US$ |
| `data/raw/` | The source reports, with links and checksums in `manifest.csv` |
| `validation/` | Checks and coverage |

File names keep the `life_` prefix used in the Kenya repository; the `line` column gives the segment (`nl_` = non-life).

## Read this before using the data

- Source: the Registrar's annual reports for 2011 to 2025, and the Reserve Bank's Financial Stability Report of June 2026 for half-year general insurance figures.
- Group risk loss ratio (2017 to 2023): the reports print no group risk claims amount, only a claims ratio. The 2017 ratio (29.6%) is printed in the text; 2018 to 2023 are read off the regulator's line charts, to within about 1 point. The ratio's definition is not given, so it may differ from the Kenya risk loss ratio. No ratio by product is published for 2024 or 2025.
- Group risk claims jumped to about 48.5% in 2021 (50% as first published), against 24% to 30% in every other year.
- Life premium leaves out pension contributions, which the regulator reports separately and which are larger (about 63% of life offices' income in 2025).
- Life premium by product starts in 2016, and life premium by insurer covers 2011, 2012 and 2019 onwards. The 2013 and 2014 reports show only a pie chart of shares.
- From 2024 insurers are reported by IFRS 17 insurance revenue, not premium. Old Mutual's 2025 life revenue (K374.7bn, against K48.8bn in 2024) appears to include business the others leave out, so 2025 life market shares are not comparable with earlier years.
- General insurance claims by class are net of reinsurance and run to 2023. For 2024 and 2025 only totals are printed (claims incurred K27.8bn and K47.5bn) and the printed claims ratios (62.8% and 55.2%) are not on the earlier basis, so no loss ratio is shown.
- Commission is not printed. It is derived as earned premium less net claims less the underwriting result; from 2018 it reproduces the regulator's combined ratio. The combined ratios printed for 2009 to 2017 are 6 to 13 points higher than the ones here.
- Several printed tables have rows or columns shifted by one year or one class (earned premium 2023; premium totals 2019 to 2022; reinsurance by class 2021 to 2025). Personal accident earned premium for 2010 is taken from the 2011 report, because the 2012 report misprints it. The shifted rows were put back in place using the other tables in the same report. Reinsurance by class for 2025 is left out because it does not add up to its printed total.
- The 2025 insurance service result by class adds up to K21.1bn, as its own table says, but the results table prints K23.6bn. Both are kept as printed.
- Figures for 2020 were revised: 2020 general premium by insurer includes inward reinsurance and adds up to slightly more than the market total.
- US dollar amounts for 2024 onwards use the Reserve Bank's year-end market rate, because the World Bank has no average for those years. The kwacha was devalued in 2022 and 2023, so growth in dollars is much lower than in kwacha.

## Checks

| Check | Pass |
|---|---|
| Classes add up to the insurer's or market's total | 29 of 29 |

Figures were typed from the tables and checked against the printed totals and the printed claims and combined ratios.

## Rebuild

```bash
pip install -r requirements.txt
python tools/build_figures.py   # reads data/raw into reference/figures.csv (needs poppler-utils)
./run_all.sh                    # figures.csv to all outputs
python -m pytest -q tests
```

To add a report: put it in `data/raw/`, add its tables to `tools/build_figures.py`, and run the three commands. Figures are the regulator's; check them against the source page before relying on one.
