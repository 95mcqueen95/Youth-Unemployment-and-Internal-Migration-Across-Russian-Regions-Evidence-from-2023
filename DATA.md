# Data sources and territorial coverage

[Return to the study](README.md) · [Inspect the preparation code](notebooks/01_data_preparation.ipynb)

## Required inputs

The analysis uses two prepared UTF-8 CSV extracts and a text-readable PDF. The source links identify the providers. They do not download the prepared CSVs. Exact reproduction requires files with the following structure and territorial labels. Keep one copy of each in `data/raw/`.

### 1. Interregional migration

`EMISS_58615_2023_Interregional_20-29.csv` · [EMISS indicator 58615](https://www.fedstat.ru/indicator/58615)

The extract contains 336 rows covering 84 territorial labels, two age groups and two sexes. Select 2023, interregional migration and all settlement types combined. Preserve the signed balance in persons. The notebook sums the two sexes within each age group.

```text
Год,Территория,Возраст,Поток миграции,Тип поселения,Пол,"Миграционный прирост, человек"
```

The expected age labels are `20-24 лет` and `25-29 лет`. The two flow filters are `Межрегиональная` and `Всего по территории`.

### 2. Population by age and sex

`Rosstat_Population_20-24_25-29_2023_2024.csv` · [Rosstat demographic statistics](https://rosstat.gov.ru/folder/12781)

For each of 85 labels, the file contains ages `20-24` and `25-29` on 1 January 2023 and 1 January 2024. The 340 rows use ISO dates and population counts in persons. Preserve leading zeros in OKATO codes. Region names must match the migration extract exactly wherever both have data.

```text
date,okato,region,age_group,male,female,both_sexes
```

Notebook 01 checks that the two sex counts sum to the combined count. It uses only the combined count to construct each January stock. The denominator is the arithmetic mean of those two stocks, an approximation to the population exposed during 2023.

### 3. Regional indicators

`Region_Pokaz_2024*.pdf` · Rosstat, *Регионы России. Социально-экономические показатели. 2024*. [Rosstat publications](https://rosstat.gov.ru/)

| Table | Printed pages | Measure used |
|---|---|---|
| 2.1 | 45–46 | Geographic definitions checked against total population |
| 2.3 | 49–50 | Urban share of all residents at the end of 2023, percent |
| 3.23 | 168–169 | Unemployment rate among the labour force aged 20–29 in 2023, percent |
| 4.6 | 204–205 | Average monthly nominal accrued wage of employees of organisations in 2023, RUB, all ages |

The tested PDF has 1,083 pages including a cover. Extraction uses column coordinates and PDF pages one higher than the printed numbers. If an alignment check fails, compare the edition, page layout and text layer with the expected tables before changing the parser. Install PyMuPDF for the legacy `fitz` import.

## From 85 population labels to 83 observations

The yearbook lists inclusive and exclusive oblast rows. Applying the inclusive convention to both CSVs is a working assumption. The extracts do not independently confirm the coverage of every parent label.

- **Arkhangelsk.** Subtract Nenets from each parent age balance and each January population stock. Keep Nenets separately. Use the published exclusive oblast rates and wage.
- **Tyumen.** Khanty-Mansi has population data but no separate migration entry. Keep the aggregate Tyumen row with both districts and omit the standalone Yamal row. Treating the parent as one unit avoids inventing missing balances.

The outcome is 1,000 times the sum of the two age-specific migration balances divided by the mean youth population. The overlap calculation gives 9,771 − 126 − 702 = 8,943 persons. Under identical coverage and matching registration at both ends, internal flows would cancel. The extracts alone cannot explain this residual. We keep it visible and do not interpret it as a national gain.

## Reproduction checks

| Local file | What to verify |
|---|---|
| `data/processed/regions_2023.csv` | 83 unique territories, 12 fields |
| `results/data_dictionary.csv` | Units, definitions and sources for all fields |
| `results/pdf_audit.csv` | Extracted labels and values for the three indicator tables |
| `results/territory_crosswalk.csv` | Original labels, source OKATO codes and analysis units |
| `results/balance_audit.csv` | Balances of 3,752 for ages 20–24 and 5,191 for ages 25–29 |
| `results/robustness_contrasts.csv` | Seven specifications with HC3 intervals for unemployment and wages |

The log-wage comparison uses a change from the sample median of 54,739 RUB to 64,739 RUB. Notebook 04 applies this same 10,000 RUB difference to all wage specifications.
