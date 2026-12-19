# Scoping: who is still left out of the financial system, and does the gender gap look the same everywhere?

Frida Ibarra, 18 December 2026. **Status: approach A chosen, see [design.md](design.md). Analysis done since, see [Report.md](Report.md).**

*Updated the same day after reading the Ngwenya archive: sections 1, 4, 5 and 7 corrected.*

How sure: **High** = read on the primary source. **Medium** = from a search summary, or inferred. **Low** = not settled.

## 1. Short version

- The data is good enough. 144,090 adults in 140 economies, with clean basic inputs and no missing values on account ownership.
- The raw data cannot go in the repo.
- **The original ML idea has been done in part.** In November 2026 a researcher published code for the same kind of test on 34 Sub-Saharan African economies. A plain "train elsewhere, predict a new country" project would look like a repeat.
- Not found: the same test worldwide with **the gender gap** as the thing being tested, or a test of **how many local interviews** would fix a borrowed model. The African study does test one size, about 500.
- The first of those is recommended, with the second as a later stage (Approach A, then B).

## 2. The data

Source: World Bank, [Global Findex 2025, catalogue entry 7860](https://microdata.worldbank.org/index.php/catalog/7860), reference `WLD_2024_FINDEX_v02_M`.

| Fact | Finding | Sure? |
|---|---|---|
| Size | [144,090 adults, 199 variables](https://microdata.worldbank.org/index.php/catalog/7860/data-dictionary) | High |
| Economies | **140 listed for the file.** The description and the report say 141. The United Arab Emirates is in the report but not in the file's list. It is a high-income economy, so the main test is unaffected | High on the mismatch |
| Fieldwork | May to December 2024, adults aged 15 and over | High |
| Sample per economy | About 1,000 on average (144,090 / 140). Not checked one by one | Medium |
| Weights | One weight per person, `wgt`, described as making each economy nationally representative | High |
| Sampling design | No variable for sampling areas or strata among the 199 | High |
| Interview mode | No variable for it. Mostly face to face in poorer economies and by phone in richer ones. Seven had a shortened phone version: Algeria, China, Iran, Libya, Mauritius, Russia and Ukraine. The catalogue page omits Russia; the report includes it | High |

### Possible inputs

| Input | Variable | Adults with a value | Note |
|---|---|---|---|
| Sex | `female` | 144,090 | |
| Age | `age` | 144,090 | 15 to 100 |
| Education | `educ` | 143,502 | Three levels only |
| Income group | `inc_q` | 143,070 | Fifths **within** each economy. The poorest fifth in Norway and in Niger are not alike |
| In the workforce | `emp_in` | 140,070 | Yes or no only. **Not available for China**, according to the report |
| Rural or urban | `urbanicity` | 141,564 | |
| Mobile phone | `con1` | 144,090 | Leakage risk, see below |
| Internet, past 3 months | `internet_use` | 144,090 | Leakage risk, see below |
| Has an ID | `fin46` | 126,323 | Not asked of everyone |

### Possible outcomes

| Outcome | Variable | Adults with a value | Usable? |
|---|---|---|---|
| **Has any account** | `account` | 144,090 | **Yes, best choice** |
| Account at a bank or similar | `account_fin` | 144,090 | Yes |
| Mobile money account | `account_mob` | 81,924 | Only where it was measured |
| Saved, or used a digital payment | `saved`, `anydigpayment` | 102,954 | Yes, but with fewer economies |
| Reasons for no account | `fin11a` to `fin11f` | 22,273 | Pooled or by region. Too few for each country |

Counts and definitions come from the entry's [codebook and PDF documentation](https://microdata.worldbank.org/index.php/catalog/7860/related-materials). They are unweighted. **Sure: High.**

### Four traps

1. **Leakage.** A mobile money account is defined by using mobile money services, so phone ownership is close to the answer. Both phone and internet should stay out of the main model and appear only in a side test.
2. **Phone interviews.** Phone surveys mostly reach people with phones. Interview mode is tied to country wealth, so it can look like a country effect. It would have to be added by hand from the report's methodology table.
3. **Small samples.** With 1,000 adults, half of them women, a country's gender gap has a margin of about ±6 points, or about ±8 allowing for the survey design. *Own estimate, worst case, design effect assumed to be 1.6.* The average gap is about 5 points, so **one country's gap is often too noisy to judge alone.**
4. **Relative income.** The model cannot see that one country is richer than another unless we add national figures such as GDP per person.

### Earlier rounds

| Round | Economies | Adults | Variables | Phone question? |
|---|---|---|---|---|
| [2021](https://microdata.worldbank.org/index.php/catalog/4607) | 139 | 143,887 | 128 | Yes, and internet |
| [2017](https://microdata.worldbank.org/index.php/catalog/3324) | 144 reported | 154,923 | 105 | Yes; no general internet question among the 100 variables listed |
| [2014](https://microdata.worldbank.org/index.php/catalog/2512) | 142 | 146,688 | 86 | Not checked |
| [2011](https://microdata.worldbank.org/index.php/catalog/1097) | 148 reported | 149,761 | 53 | Not checked |

- The core variables carry over from 2021 to 2024 under the same names: sex, age, education, income group, work and account. The rural variable changed from `urbanicity_f2f` to `urbanicity`. **Sure: High for names. Medium for meaning**, as question wording was not compared.
- **67 economies switched to phone interviews in 2021**, and 22 went back to face to face in 2024. Part of any change over time may come from that.
- These are different people each round, not the same people followed over time.

## 3. Terms of use

The [terms shown for entry 7860](https://microdata.worldbank.org/index.php/catalog/7860/get-microdata) are the same as for 7865, which is the Australia-only file. **Sure: High.**

| Question | Answer |
|---|---|
| Can the raw data go in the repo? | **No.** It "shall not be redistributed" without prior written agreement |
| Can results be published? | Yes, as aggregate statistics for research, with the citation they specify |
| Is an account needed? | Not for 2024: the page asks only to accept the terms. The 2021 and 2017 files need a free login |
| Can GDP per person be added? | Probably. The ban covers links that could identify people or organisations. This is a reading of the terms, not legal advice |

So the repo holds code, download steps, summary tables and charts. No individual rows, including in notebook outputs.

Some copies online carry an open licence label, such as [this African extract](https://huggingface.co/datasets/electricsheepafrica/africa-financial-inclusion-all), which has country-level figures. That label does not change the terms for the individual file.

## 4. What already exists

| Work | What it did | What it leaves open |
|---|---|---|
| [Ngwenya, November 2026](https://zenodo.org/records/24448333) | **Closest work.** Findex 2025, account ownership, leaves out one economy at a time across 34 in Sub-Saharan Africa. Checks accuracy, calibration and subgroups. Its file list also shows gap tables, a sex-by-residence table and a 2021 check | The rest of the world, and predicted against real gender gaps. It does test local data at one size: about 500 interviews per country. Sex is never an input. **Its plan and result tables were read, not the manuscript** |
| [Sustainable Inclusion Intelligence](https://github.com/sitesh777/sustainable-inclusion-intelligence) | Findex 2025 models tested on 28 held-out countries. Simple logistic regression was kept because boosting gained too little | Gender gap not the focus |
| [Sen, course project](https://github.com/Malini-Sen/Financial-Inclusion) | Leaves out one country at a time, worldwide, for digital payments among account holders | Not about people without accounts |
| [Khoshnafs](https://github.com/amirkhoshnafs/financial-inclusion-ml) | Findex 2025 account ownership, ordinary random split. Boosting barely beat logistic regression (AUC 0.831 against 0.822) | Lists country-level testing as a next step |
| [Jallow and Tajmouati, 2025](https://arxiv.org/abs/2511.12179) | 17 West and Central African countries, Findex 2021, includes gender | Every country is also in the training data |
| [Center for Global Development, 2020](https://www.cgdev.org/node/3128406) | Splits the gender gap in 99 countries, Findex 2017. About two thirds is explained by differences such as education and work | Uses 2017 data. No prediction |
| [Henry, 2024, PhD thesis](https://digital.lib.washington.edu/researchworks/items/8726635b-8632-4638-9c53-002d8c54d065) | ML on account ownership with another survey. Gender was not a consistent predictor | Only the abstract was read |
| [Ding and others, 2021](https://arxiv.org/abs/2108.04884) | Income and similar predictions across US states, including fairness when the place changes | US only. Useful for method |

**What would be new**

- Not new: ML on Findex, or leaving countries out.
- Probably new: asking worldwide whether a borrowed model gets the **gender gap** right, not only the average.
- Partly new: measuring how many local interviews repair it. Ngwenya tests about 500, not smaller numbers.
- "Probably" because the search covered the web, not the journal databases. No public copy of the Ngwenya manuscript was found.
- This is not a claim to a research first.

**Expect a modest ML result.** Two projects found that boosting barely beats logistic regression here. The focus is therefore trust in new places.

## 5. Approaches

All three describe patterns. None shows what causes exclusion.

### A. Does a borrowed model see the gender gap? (recommended)

**Question:** if a model has never seen a country, does it get the gap between women and men there right, and which women does it miss?

**How**
1. Leave out one country, train on the rest, predict the one left out. Repeat for every country.
2. Compare the predicted gender gap with the real one, with margins of error.
3. Check whether errors are larger for women than for men, and for which women: rural, poorest, least schooled.
4. Repeat leaving out a whole region, which is harder and closer to a real "new place".
5. Compare logistic regression, boosting and a simple baseline.

**Output:** a chart of real against predicted gaps, one dot per country, and a chart of who the model misses.

**Decision it informs:** an NGO or multilateral entering a country with no recent survey can judge whether a model from elsewhere is safe for planning outreach to women, or whether it would hide the problem.

| For | Against |
|---|---|
| Answers both halves of the question | Overlaps with Ngwenya in Africa; must cite it and go beyond it |
| Keeps the focus on gender | Single-country gaps are noisy, so findings must be by region or pattern |
| Any result is useful, including "it fails" | Needs care to separate real error from survey noise |

### B. How many local interviews make a borrowed model safe?

**Question:** if a programme can afford 100, 250 or 500 local interviews, is it better to add them to a borrowed model or use them alone?

**How:** hold back about half of each country's sample for testing. Add small slices of the other half to the borrowed model, and compare with a model built from those slices only.

**Output:** a curve of error falling as local interviews are added, for women and for men.

**Decision it informs:** survey budget. Whether to borrow, run a short survey, or pay for a full one.

| For | Against |
|---|---|
| Most practical for MEAL work, though Ngwenya already tests one size, about 500 | Technical; harder to explain to a general reader |
| Strong on method | Test samples of about 500 make each country noisy |
| | Says less about who is left out |

### C. What explains the gender gap in each country, 2017 to 2024?

**Question:** how much of the gap comes from women having less schooling or paid work, and how much remains among similar women and men? Has that changed?

**How:** repeat the Center for Global Development method on 2024 and compare with 2017.

**Output:** a ranked chart splitting each country's gap in two.

**Decision it informs:** where the unexplained part is large, schooling and jobs programmes alone may not close the gap, so it is worth looking at products, rules and norms.

| For | Against |
|---|---|
| Easiest to explain | Almost no ML |
| Standard econometrics | Largely an update of existing work |
| | Easy to misread as causal. Changes in interview mode blur the comparison |

### Side by side

| | A. Gender gap | B. Local interviews | C. Explained gap |
|---|---|---|---|
| Answers the question | Fully | Partly | The gender half |
| ML content | High | High | Low |
| Originality | Medium | Medium to high | Low |
| Easy to explain | Good | Fair | Very good |
| Main risk | Overlap, noise | Noise | Looks like an update |

## 6. Recommendation

**A first, as a complete project. B is an optional later part.**

A covers the whole question, and the gender angle is what separates it from the closest existing work. B reuses A's models, so little is wasted.

## 7. To settle before the design is approved

| Check | Why |
|---|---|
| ~~Read the Ngwenya archive~~ **Done** | Its gender tables do not compare predicted and real gaps, so A stands. Details in the design |
| ~~Read the official report's gender passages~~ **Done** | It gives regional gaps and a regression across countries. No test of predicting an unseen country was found |
| Which economy is missing, and which ones lack mobile money questions | Defines the country list |
| Question wording, 2021 against 2024 | Only if an earlier round is used |

## 8. Not verified

- The average gender gap of about 5 points in low- and middle-income economies (73% of women) comes from [World Bank](https://blogs.worldbank.org/en/opendata/more-women-have-financial-accounts--yet-equal-access-and-use-rem) [blogs](https://blogs.worldbank.org/en/developmenttalk/the-power-of-payments--what-s-driving-women-s-financial-inclusio), and is confirmed in the report: 78% of men and 73% of women.
- None of the prior projects' numbers were re-run.
- Whether phone and internet questions mean the same in 2017, 2021 and 2024.
