# One Shot, Still Screened?
### HPV Vaccination and Cervical Cancer Screening Among Women Aged 21 to 45 in Seven U.S. States

A research proposal and statistical decision flowchart from **PUBH 6680 Health Analytics** (Fall 2026), University of New Haven, MPH program.

**Author:** Tanjina Akter Irin ([LinkedIn](https://www.linkedin.com/in/tanjina-akter-irin))

![Title slide](images/title_slide_preview.png)

## What this project is

The project has two parts.

| Part | Type | What I did |
|---|---|---|
| Part 1 | Group work with Chandira Malla | Statistical decision flowchart. I built branches A to D (methods 1 to 12); Chandira built E to H (methods 13 to 24). |
| Part 2 | Individual | A research proposal pitched to a funding committee: 8 slides plus a narrated video. |

## Part 2: Research proposal

**Research question:** Among women aged 21 to 45 in seven U.S. states, are women who received the HPV vaccine more likely to be up to date with cervical cancer screening than unvaccinated women?

**Hypothesis (directional):** Vaccinated women have higher odds of being up to date with screening than unvaccinated women, after adjusting for confounders (OR > 1). The null hypothesis is no association (OR = 1).

**Why it matters:** In 2023, only 75.8% of women aged 21 to 65 were up to date on screening, below the 79.2% national target. Among women aged 21 to 29, the share who have never been screened rose to 31.9%, about 1 in 3. The study asks whether the women missing the vaccine are also missing screening.

### Design at a glance

- **Design:** Cross-sectional
- **Data:** BRFSS 2024, using the optional HPV vaccination module (Delaware, Georgia, Hawaii, Kentucky, Missouri, Utah, Wyoming)
- **Population:** Women aged 21 to 45. Excluded: hysterectomy, missing vaccine or screening answers
- **Exposure:** At least one HPV vaccine dose
- **Outcome:** Up to date with cervical screening (screened in the past 3 years, or past 5 years with an HPV test for ages 30+)
- **Confounders (DAG):** Age, race/ethnicity, education, income, insurance, having a regular doctor
- **Mediator:** Perceived cancer risk (not adjusted for)
- **Test:** Multivariable binary logistic regression with BRFSS survey weights (`_LLCPWT`), reporting an adjusted odds ratio with a 95% CI
- **Assumptions checked:** Independent observations, linear logit for age (Box-Tidwell), VIF < 5, at least 10 events per variable
- **Predicted result:** Adjusted OR of about 1.3

![DAG](images/dag_slide_preview.png)

## Part 1: Statistical decision flowchart

A decision tree that takes a researcher from a research question to the right statistical test, using one shared example question from the Nurses' Health Study: *"How do lifestyle factors affect women's long-term health?"*

The chart covers all 24 methods in eight branches (A to H) and is laid out in two rows for 11 x 17 inch printing.

| Branches | Built by | Methods |
|---|---|---|
| **A to D** (top row) | **Tanjina Akter Irin (me)** | Descriptive statistics, t-tests, ANOVA, chi-square tests, simple and multiple linear regression |
| **E to H** (bottom row) | **Chandira Malla** | Non-parametric tests, logistic/multinomial/ordinal/Poisson regression, survival analysis, mixed effects models |

![Decision flowchart](flowchart/statistical_decision_flowchart.png)

My branches in detail:

- **A. Describe:** mean, median, mode, standard deviation, IQR
- **B. Compare groups:** one-sample, two-sample and paired t-tests, one-way, two-way and repeated measures ANOVA
- **C. Compare counts:** chi-square goodness of fit and independence
- **D. Predict a number:** simple and multiple linear regression

Every parametric test has an assumption check, and each "Violated?" path points to the matching non-parametric or mixed-model branch (E and H) from Chandira's half.

See [`flowchart/reflection.md`](flowchart/reflection.md) for how we divided the work.

## Repository structure

```
slides/       Proposal slides (PPTX and PDF)
video/        Narrated screen recording, about 6.5 minutes (MP4)
flowchart/    Full group decision tree (PNG, PDF, PPTX), plus my reflection
images/       Previews used in this README
```

## Tools

PowerPoint, Zoom (screen recording), BRFSS 2024 as the planned data source. The analysis itself is proposed, not run.

## Credits

Part 1 flowchart: Tanjina Akter Irin (branches A to D) and Chandira Malla (branches E to H). Part 2 proposal, slides and video: Tanjina Akter Irin.

## Note

This is a course project. The proposal describes a planned study, and the results shown are predictions, not findings.
