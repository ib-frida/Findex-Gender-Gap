# Can a model built elsewhere see a new country's gender gap in bank accounts?

Prepared by Frida Ibarra, December 2026. Data: World Bank Global Findex 2025, 91 low- and middle-income economies.

## Summary

- **The gender gap is not the same everywhere.** Men are ahead by 8.3 points in the average country. The gap runs from 33.8 points in Algeria to -14.1 in the Philippines, where more women than men have an account.
- **A borrowed model helps a little.** Tested on countries it had never seen, it missed the real gap by 5.7 points on average. Assuming the same gap everywhere misses by 6.8.
- **That only just passes the bar set in advance**, which was an improvement of at least 1 point. The estimate is 1.08 points, with a 95% interval of 0.49 to 1.71.
- **It misses the unusual countries.** In the 10 countries where men lead by more than 20 points, it predicted too small a gap every time, by about 12 points. It never predicted a country where women lead.
- **As a targeting rule, it overlooks women with more schooling.** Reaching the 30% of adults rated least likely to have an account would find 74% of women without accounts who have primary school or less, and 21% of those with more schooling.

A model like this can give a first estimate where there is no survey. It should not replace one.

## Question

Programmes often plan for a country using evidence from other countries. This project asks what that does to the gender gap: if a model learns who has an account in 90 countries, does it get the difference between men and women right in the 91st?

The closest earlier work I found is [Ngwenya (2026)](https://zenodo.org/records/24448333), which runs the same kind of test in 34 Sub-Saharan African economies. Its published tables do not compare predicted and real gender gaps, and sex is never an input.

## Data and method

| Item | Choice |
|---|---|
| Outcome | Has an account at a bank, similar institution or mobile money provider |
| Sample | 92,883 adults aged 15 and over, interviewed in 2024 |
| Main inputs | Age, education, income group, work status, rural or urban, sex |
| Models | Logistic regression and gradient boosting, with settings fixed in advance |
| Test | Leave out one country, train on the other 90, predict the one left out. Repeat for all 91 |
| Gap | Share of men with an account minus share of women, in percentage points |
| Bar to beat | The average gap of the training countries |

China is left out because the file has no work status for it, and Lesotho because it has no income groups. The rules were written in [design.md](design.md) before the test was run.

Two checks came first. My account figures match the World Bank's published ones for all 140 economies in the file, to within rounding. My code also reproduces Ngwenya's results for all 34 countries.

## Findings

### 1. A small gain over assuming the same gap everywhere

| Prediction | Average miss, points | Improvement | 95% interval |
|---|---|---|---|
| Same gap everywhere | 6.8 | | |
| Logistic regression | 5.7 | 1.08 | 0.49 to 1.71 |
| Gradient boosting | 5.7 | 1.04 | 0.46 to 1.67 |

The model was closer than the simple guess in 59 of 91 countries. The interval includes values below 1 point, so the true improvement may fall short of the bar.

Survey noise alone would produce a miss of about 2.8 points. Most of the error comes from the model.

### 2. It pulls every country towards the middle

![Predicted and real gender gap by country](figures/1_predicted_vs_real.png)

The boosting predictions run only from 1.3 to 20.8 points. Algeria's gap is 33.8 and the model predicts 13.0. In Pakistan, 30.4 becomes 20.8.

At the other end, the survey puts women ahead in 13 countries. Only in Lao PDR and the Philippines is that lead larger than survey noise could explain. The model predicts men ahead in both.

The model was wrong by more than 10 points in 14 to 16 countries, depending on the method.

### 3. The gain depends on the region

![Average miss by region and by input](figures/2_miss_by_region.png)

- **Sub-Saharan Africa:** almost no gain, 4.6 points against 4.8. I had seen Ngwenya's results for these countries before planning the test, so they are reported separately. In the other 57 countries the gain was 1.6 points.
- **Middle East and North Africa:** the model understates the gap by about 8 points on average.
- **East Asia and Pacific:** the gain is largest here, but the model still overstates the gap by about 8 points.
- **A whole region left out:** the gain falls to about 0.8 points, below the bar.

### 4. What each input adds

| Added input | Result |
|---|---|
| None: sex left out | The model still predicts 56% to 66% of the average gap. Men and women differ in schooling, income and work, and those differences carry much of it |
| Sex | Corrects the average gap, but hardly improves the ranking of countries |
| GDP per person and UNDP's Gender Inequality Index | Small help for logistic regression (gain of 1.35 against 1.19 points, 88 countries). Makes boosting worse (0.26 against 1.11) |
| Phone and internet use | Raises the gain to about 1.3 to 1.4 points. Having an account may itself lead people to use a phone or the internet, so this is a side test |

### 5. Who would be missed

Suppose a programme can reach 30% of adults and uses the model to choose them. Choosing at random would reach 30% of people without accounts.

![Share of people without accounts who are reached](figures/3_who_is_missed.png)

I expected rural and poor women to be overlooked. The opposite happened: the model reaches 56% of rural women without accounts and 61% of the poorest. It reaches only 21% of women without accounts who have secondary school or more, because it treats schooling as a sign that they already have one. That comparison covers the 20 countries with enough people in both groups.

## Limits

- **Patterns, not causes.** Nothing here shows why women lack accounts or what would change it.
- **Each country's gap is uncertain**, usually by 6 to 7 points either way. The file has no sampling areas, so the true uncertainty is somewhat larger.
- **The account rate itself is often wrong.** The model misses a country's rate for women by about 15 points on average, and for men by about 14.
- **Income groups are relative.** The poorest fifth in one country may be better off than the middle fifth in another.
- **Small regions.** South Asia has 5 countries and East Asia and Pacific 8.
- **Seven countries were surveyed by phone**, which may miss people without one. Leaving them out changes little (gains of 1.05 and 1.00 points).
- **One year only.** The test says nothing about change over time.

Changes after seeing the results: the main test and its rules stayed as planned. I added the comparison groups of women and the ranges in the third chart.

## When not to trust a borrowed model

Ask these before using a model trained in other countries:

1. **Is there a recent survey for this country?** Use it. Even a noisy local estimate describes the right place.
2. **Does other evidence suggest an unusual gap**, very large or with women ahead? The model will pull it towards the average.
3. **Are there no countries from the same region in the training data?** Expect a smaller gain, or none.
4. **Will it decide who gets help?** Check who it leaves out. Here, that was women with more schooling.
5. **Is the decision sensitive to an error of 6 points?** That is a typical miss, and the largest was 21.
6. **Has it been compared with a simple guess?** If it cannot beat the average, use the average.

## Sources

- Development Research Group, Finance and Private Sector Development Unit. (2025). *The Global Findex Database 2025: Connectivity and Financial Inclusion in the Digital Economy* [Dataset]. World Bank, Development Data Group. https://doi.org/10.48529/BK9N-8R43
- World Bank. *The Global Findex Database 2025* (report). https://doi.org/10.1596/978-1-4648-2204-9
- World Bank. GDP per capita, PPP (constant 2021 international $), NY.GDP.PCAP.PP.KD.
- UNDP. Human Development Report composite indices: Gender Inequality Index, 2023.
- Ngwenya, M. (2026). *When financial inclusion models cross borders: code and aggregate outputs*. https://zenodo.org/records/24448333

The World Bank and the other data providers bear no responsibility for this analysis.
