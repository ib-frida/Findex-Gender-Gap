# Design: does a model built elsewhere see a new country's gender gap?

Frida Ibarra, 18 December 2026. **Status: approved on 18 December 2026, before the survey data was downloaded. Both checks (steps 2 and 3) passed the same day, and the main test was then run under section 11 with no change to the rules.**

*The wording of this document was edited for publication after the test. No rule, setting or figure was changed.*

Items marked *(judgement call)* are choices the data does not dictate. Claude (Anthropic) proposed them. Facts about the data and their sources are in [scoping.md](scoping.md).

## 1. Purpose

Some countries have no recent survey on who has a bank or mobile money account. A model trained on other countries can fill the hole. If it misjudges the gap between women and men, a programme built on it will plan for too few women, and nobody will notice.

**Main question:** when a model has never seen a country, does it get the gender gap in account ownership right, and which women does it miss?

**Who can use it:** an NGO or multilateral entering a country without recent data, deciding whether a borrowed model is safe for planning outreach to women or whether to pay for a survey first.

**It succeeds if** a MEAL officer can tell when not to trust a borrowed model, and a researcher finds no basic flaw in the test.

## 2. What already exists, and what this adds

The closest work is [Ngwenya, 2026](https://zenodo.org/records/24448333), a manuscript submitted to *Data & Policy*. This design draws on its plan, code notes and result tables, but not the manuscript, which is not in the archive.

| | Ngwenya | This project |
|---|---|---|
| Countries | 34 in Sub-Saharan Africa | Low- and middle-income economies worldwide |
| Main concern | Overall accuracy, calibration, stable explanations | The size of the gender gap |
| Is sex an input? | No, only used to check errors | Tested both ways |
| Gender results | Errors at a fixed cut-off, averaged over countries | Predicted against real gap, country by country |
| Harder test | Leaves out one country | Also leaves out a whole region |
| National facts as inputs | No | Yes, as a side test |

**What its tables already suggest.** The figures below compare real and predicted gaps using its published summary table. Its published tables do not report this comparison.

| 34 African economies | Points |
|---|---|
| Real gap, men minus women, average | 8.9 |
| Gap predicted by logistic regression | 5.3 |
| Gap predicted by boosting | 4.6 |
| Average miss, logistic regression | 4.6 |
| Average miss, boosting | 5.2 |
| Average miss when guessing the same 8.9 gap everywhere | 4.8 |

So there, a borrowed model shrinks the gap and is hardly better than one guess for all. Those models were not told who was a woman, which may be why. **This project tests whether that holds worldwide, and whether adding sex or national facts repairs it.**

Because these African numbers were seen first, Africa is not a blind test. Results for Africa and for the rest of the world will be shown separately.

## 3. Approaches considered

| Approach | Trade-off | Decision |
|---|---|---|
| **A. Does a borrowed model see the gender gap?** | Answers the whole question; overlaps with Ngwenya in Africa | **Chosen** |
| B. How many local interviews make it safe? | Practical, but Ngwenya already tests about 500 interviews per country | Possible later part |
| C. What explains each country's gap, 2017 to 2024? | Easy to explain; almost no ML | Left out |

## 4. Data

**Source.** World Bank Global Findex 2025, `WLD_2024_FINDEX_v02_M`. Unit: one adult aged 15 or over.

**Outcome.** Has any account, at a financial institution or through mobile money (`account`).

**Countries** *(judgement call)*. The main test uses low- and middle-income economies, because ownership is close to universal in rich ones and there is little gap to find. The file's region variable marks high-income economies as their own group. A side test adds them back.

An economy is dropped if an input is blank for everyone in it. **Checked in the data on 18 December 2026, without looking at account ownership:** 93 low- and middle-income economies, minus China (no work status) and Lesotho (no income group), leaves **91 economies and 92,883 adults**. The list is in [data/country_list.csv](data/country_list.csv) and is fixed from here.

Where only some adults in a country lack an answer, they are kept and marked "unknown" *(judgement call)*. The highest shares are for rural or urban in Venezuela (18%) and Russia (17%).

The comparison using national facts covers 88 economies. Kosovo, Venezuela, and West Bank and Gaza lack at least one figure.

**Inputs**

| Set | Inputs | Purpose |
|---|---|---|
| 1. Without sex | Age, education, income group, in the workforce, rural or urban | What Ngwenya tests, plus rural or urban |
| **2. With sex (main)** | Set 1 plus sex | Can it learn the gap when told who is a woman? |
| 3. With national facts | Set 2 plus GDP per person and UNDP's Gender Inequality Index, both for 2023 | Does knowing the country help? |
| 4. With phone and internet | Set 2 plus phone ownership and internet use | Side test only, as both are close to the outcome |

Never used: country name, region, survey weight, or anything about using financial services.

Only two national facts *(judgement call)*. There are 88 countries with both figures, so a longer list would let the model memorise them. Countries missing either figure are left out of that comparison, for every input set, so the sets are always judged on the same countries.

## 5. The test

1. Leave out one country. Train on all the others, each counting equally.
2. Predict every adult in the country left out. The model sees their inputs, never their answers on accounts.
3. Average the predictions for women and for men, using survey weights. The difference is the **predicted gap**.
4. Compare with the **real gap** in that country's survey.
5. Repeat for every country, then again leaving out a whole region.

**Models**

| Model | Role |
|---|---|
| Same gap everywhere | The bar to beat. Uses the average gap of the training countries |
| Logistic regression, with sex interacting with each input | The usual approach |
| Gradient boosting | The ML challenger |

**Main measure:** the average miss, in percentage points, between predicted and real gap across countries.

**What counts as useful** *(judgement call)*. The model beats "same gap everywhere" by at least 1 point, and the 95% interval for that improvement excludes zero. This is set now so it cannot be adjusted to fit the result.

**Other measures**

| Measure | Question it answers |
|---|---|
| Direction of the miss | Does the model usually make the gap look smaller? |
| Link between real and predicted gaps | Does it know which countries have large gaps? |
| Level error, women and men separately | Does it overstate women's access more than men's? |
| **Who is missed** | If a programme reaches the 30% of adults the model rates least likely to have an account, what share of women and of men without accounts does it reach? Shown also for rural, poorest and least-schooled women, and for coverage from 10% to 50% |

### Protecting the result

- **Separate error from noise.** One country's real gap is itself uncertain by about 6 to 8 points either way. Each chart shows that range, and the report states how much of the average miss is survey noise.
- **No tuning.** Model settings are fixed in advance, because every country is also a test country.
- **The plan comes first.** This document, the country list and the settings are saved with a date before any model is run. Later changes are listed in the report.
- **Uncertainty.** Headline intervals come from resampling countries. The file has no sampling areas, so each country's own range is approximate and uses the design effect in the World Bank's methodology table.
- **Small groups.** No figure for any group with fewer than 100 people without an account in a country *(judgement call)*. Those are shown by region instead.
- The random seed is fixed.

**What would count as a finding.** Any of these is publishable:
- Borrowed models shrink the gap everywhere, or only in some regions.
- Adding sex or national facts repairs it, or does not.
- The average looks right, but rural or poor women are missed.
- The model does well, and the African result does not hold elsewhere.

## 6. Planned outputs

Three charts:
1. Real against predicted gap, one dot per country, with the line where they would match.
2. Average miss by input set and region, against the "same gap everywhere" bar.
3. Share of people without accounts who would be reached: women and men, then groups of women.

```
predicted gap
  20 |                         /
     |                      /
  10 |                  /        .
     |     .   . /   .  .   .  .      <- dots flat and below the line:
   0 |__._/__.____________________       the model shrinks large gaps
     0        10        20   real gap
```

Files: `README.md`, `Report.md`, one notebook, `figures/`, `LICENSE`, and a table of results by country. In English, in Python. Report of two to three pages, ending with a short "when not to trust a borrowed model" checklist.

## 7. Limits to state in the report

- It describes patterns. It does not show why women lack accounts.
- It assumes the new country's mix of age, schooling, work and income is known. In practice that comes from a census or another survey, with its own errors.
- Income groups are relative within each country. The poorest fifth in two countries may live very differently.
- China is left out, so the results do not cover a very large country.
- Having an account is not the same as using it or benefiting from it.
- Surveys left out some areas for security reasons: about 30% of the population in Ethiopia and 23% in Mali and Chad. Women there may be worse off than the data shows.
- Most interviews in these economies were face to face, but a few were by phone. They are checked separately.
- Neighbouring countries resemble each other, so leaving out one country is an easier test than a truly new place. That is why whole regions are left out too.

## 8. Not included

- No ranking of countries by how badly they treat women.
- No test over time, and no 2021 data.
- No test of added local interviews. That would be a later part.
- No deep learning, live app or dashboard.
- No individual rows in any published output, including notebook cells. The World Bank's terms forbid it.

## 9. Downloads

| File | Note |
|---|---|
| Findex 2025 microdata | Needs acceptance of the World Bank's terms. Saved in `data/raw/`, which is kept out of the repo |
| Findex 2025 report, PDF, 13.65 MB | For interview mode, design effects and official country figures |
| GDP per person, 2023, World Bank | Country-level figures |
| Gender Inequality Index, 2023 | UNDP Human Development Report, composite indices |

## 10. Order of work

1. Downloads. Fix the country list before any model is run.
2. Reproduce the World Bank's published account ownership by country. Most should match within 1 point. If not, stop and find out why.
3. Rerun the African countries with Ngwenya's inputs and compare with the published table. A close match shows the test is built correctly.
4. Run the full test, once, with the settings fixed.
5. Charts, report and README, then review.
6. Publish.

**Stop rule** *(judgement call)*. If survey noise explains nearly all of the differences between countries' gaps, country-level claims are dropped and the report covers regions only.

## 11. Exact settings

Written on 18 December 2026, after the two checks and **before the main test was run**. All are judgement calls proposed by Claude unless stated above.

| Item | Setting |
|---|---|
| Gap | Men minus women, in percentage points, using survey weights |
| Headline test | Input set 2, leaving out one country, 91 countries, for each of the two models |
| Bar to beat | The average real gap of the training countries, each counting equally |
| Improvement | The bar's miss minus the model's miss, per country. 95% interval from 10,000 resamples of countries |
| Models | Logistic regression (C = 1). Boosting with 80 rounds and 15 leaves. The same settings as in the second check |
| Sex in logistic regression | Sex, plus sex combined with every other input. Boosting finds combinations by itself |
| GDP per person | 2023, constant 2021 prices adjusted for purchasing power, in logarithms |
| National facts | Sets 2 and 3 are both run on the 88 countries with both figures |
| Survey noise | Each country's gap variance uses the effective sample implied by the weights, which is how the World Bank computes its design effect. It ignores clustering, so true noise is somewhat larger |
| Stop rule | Country-level claims are dropped if noise explains 80% or more of the differences between countries' gaps |
| Who is missed | Adults are ranked inside each country by predicted chance of having an account. Ties at the cut-off are shared out equally |
| Groups of women | Rural; poorest two fifths; primary school or less |
| Regions | The World Bank's six, from the data file |
| Phone interviews | Seven of the 91: Algeria, Iran, Libya, Mauritius, Russia, Ukraine and Venezuela. Results are shown with and without them |
| High-income side test | Set 2 on 138 economies |
