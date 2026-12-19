# Can a model built elsewhere see a new country's gender gap in bank accounts?

A test on 91 low- and middle-income economies, using the World Bank's Global Findex 2025 survey.

**Question:** if a model learns who has an account in other countries, does it get the gap between men and women right in a country it has never seen?

## Main findings

- The gap differs widely. Men are ahead by 8.3 points in the average country, from 33.8 in **Algeria** to -14.1 in the **Philippines**, where women are ahead.
- The model misses the real gap by 5.7 points on average. Assuming the same gap everywhere misses by 6.8. That improvement of about 1 point **only just passes the bar set in advance**.
- It understates the largest gaps and never predicts a country where women lead.
- Used to choose who a programme reaches, it overlooks **women with more schooling** who have no account.

These are patterns, not causes. Full findings, limits and a checklist on when not to trust a borrowed model are in [Report.md](Report.md).

![Predicted and real gender gap by country](figures/1_predicted_vs_real.png)

## How it was tested

Each country was left out in turn and predicted from the other 90, with logistic regression and gradient boosting. The rules were written before the test was run. Before that, the code matched the World Bank's published figures for 140 economies and reproduced [an earlier study of 34 African economies](https://zenodo.org/records/24448333).

## Files

| File | Content |
|---|---|
| `Report.md` | Findings, limits and checklist |
| `financial-inclusion-gender-gap.ipynb` | Data checks, models, results and charts |
| `design.md` | The plan and rules, written before the main test |
| `scoping.md` | Data, terms of use and earlier work |
| `results/gaps_by_country.csv` | Real and predicted gap for each country |
| `results/run_record.json` | Versions, settings and file checksums |
| `data/country_list.csv` | Which economies are in, and why others are not |
| `data/official_table_b1.csv` | The World Bank's published figures, used as a check |
| `data/reference_ngwenya_2026/` | Two result tables from the earlier study, used as a check |
| `figures/` | Charts |

## Run it

The survey answers are **not in this repository**, because the World Bank does not allow them to be shared. Download these files yourself and save them, still zipped where applicable, in `data/raw/`:

| File | Where |
|---|---|
| `WLD_2024_FINDEX_v02_M_STATA14.zip` | [World Bank Microdata Library](https://microdata.worldbank.org/index.php/catalog/7860/get-microdata), after accepting the terms |
| `API_NY.GDP.PCAP.PP.KD_DS2_EN_csv_v2_136.zip` | [World Bank, GDP per person](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD), CSV download |
| `HDR26_Composite_indices_complete_time_series.csv` | [UNDP Human Development Reports](https://hdr.undp.org/data-center/documentation-and-downloads) |

```
pip install -r requirements.txt
jupyter notebook financial-inclusion-gender-gap.ipynb
```

A full run takes about 11 minutes. The notebook stops if the survey file is a different release. The World Bank updates its GDP file, so a later download may have another name and slightly different values.

## Licence

Code: MIT, see [LICENSE](LICENSE). The data belongs to its providers and is not covered by that licence. The tables in `data/reference_ngwenya_2026/` are by Mfanasibili Ngwenya, also under MIT. `data/official_table_b1.csv` comes from the World Bank's Global Findex 2025 report, CC BY 3.0 IGO.

Frida Ibarra set the question and approved the design. Claude (Anthropic) helped with the code, checks and drafting.
