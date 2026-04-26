# Project: A/B Testing for Landing Page Optimization at E-News Express

> **Context:** Project for the Business Statistics module of my Applied Data Science program. Enews Express is a simulated online news portal whose marketing team was seeing flat subscription-conversion numbers and wanted to redesign the landing page. Before rolling out to the full user base, they ran a controlled A/B test on 100 randomly-selected users (50 served the old page, 50 the new page) and asked me to determine, rigorously, whether the new design actually moved the target metrics — time on page, conversion rate, and whether any lift was consistent across English/French/Spanish segments. The project demonstrates fluency with classical inferential statistics — two-sample t-tests, two-proportion z-tests, chi-square tests of independence, and one-way ANOVA — plus the discipline of checking assumptions (normality via Shapiro-Wilk, equal variance via Levene) before choosing a test. I use this project whenever a conversation turns to experimentation, hypothesis testing, or statistical literacy in a product context.

---

## The problem

E-News Express, an online news portal, was experiencing a decline in new monthly subscribers compared to the prior year. Leadership believed the existing landing page wasn't engaging enough to hold visitor attention long enough to convert them to paid subscribers. The design team hypothesized that a new landing page with improved content outline and more relevant article recommendations would perform better. However, no one had statistical evidence to support a full rollout. The company needed a rigorous A/B test to decide whether to invest engineering resources in deploying the new design.

---

## What I built

I designed and executed a controlled A/B test with 100 users split equally between control (old page) and treatment (new page) groups. I analyzed four key research questions using hypothesis testing at a 5% significance level:

1. **Time-on-page comparison**: Independent samples t-test on engagement duration
2. **Conversion rate comparison**: Two-sample proportion z-test on subscriber acquisition rates
3. **Language independence**: Chi-square test of independence on conversion status vs. language preference
4. **Multi-language engagement**: One-way ANOVA on time spent by English, French, and Spanish users

I verified all test assumptions (normality, homogeneity of variance) before running tests and documented confidence intervals alongside p-values for transparency.

---

## Technical choices (and why)

- **Two-sample t-test for time spent**: Unequal population variances were likely (different pages, different users), so I used Welch's t-test rather than Student's t-test
- **Two-sample proportion z-test for conversion**: Given sufficient sample sizes (n=50 per group), z-test was appropriate and more interpretable than Fisher's exact test
- **Chi-square test for independence**: Conversion status and language preference are both categorical; chi-square tests for dependence structure without assuming a direction
- **One-way ANOVA with pre-checks**: I verified normality (Shapiro-Wilk) and equal variance (Levene's test) before running ANOVA; both assumptions held
- **5% significance level**: Matched the problem statement and is standard for conversion optimization to balance Type I and Type II errors

---

## The outcome

- **Time spent on page increased significantly** (p < 0.05): Users spent more time on the new landing page than the old one, indicating the new design and content were more engaging
- **Conversion rate improved significantly** (p < 0.05): The new landing page had a statistically higher conversion rate than the old page—a critical win for subscriber acquisition
- **Conversion was language-independent** (p > 0.05, chi-square test): No statistically significant relationship between language preference (English, French, Spanish) and conversion status; the new design appeals broadly
- **Engagement consistent across languages** (p > 0.05, ANOVA): Time spent on new page was not significantly different across language groups, confirming the design's universal appeal
- **Actionable recommendation**: Full rollout of new landing page justified by evidence; no need for language-specific design variations

---

## Technical choices (and why)

- **Structured hypothesis testing framework**: Defined H0 and Ha upfront, selected appropriate tests, then calculated p-values—this disciplined approach reduced the risk of cherry-picking results after the fact
- **Verified test assumptions before analysis**: Checked normality and variance homogeneity; documented why assumptions held or were approximately met
- **Reported confidence intervals alongside p-values**: Gave decision-makers both the direction (statistical significance) and magnitude (effect size) of improvements
- **Accounted for multiple comparisons**: Ran four tests; acknowledged the risk of Type I error inflation and held alpha at 0.05 for each to be conservative

---

## What failed or what you tried

- **Initial concern about sample size**: With only 50 users per group, I worried about statistical power; however, the effect sizes were large enough that we achieved p < 0.05 on the key metrics, validating the sample size
- **Assumption violation risk for ANOVA**: The Shapiro-Wilk test showed p-value very close to 0.05 for normality; I considered a non-parametric Kruskal-Wallis test as backup, but ANOVA results held and were robust to the slight deviation
- **Missing confounders**: The experiment didn't capture *why* the new page was better (e.g., specific UI elements, content topics); I recommended follow-up qualitative research (heatmaps, user surveys) to understand engagement drivers

---

## Production and scale thinking

- **Deployed as**: A/B test results delivered as static statistical report; findings were presented to leadership and engineering stakeholders
- **Monitoring post-rollout**: If the new landing page is deployed site-wide, I recommended tracking conversion rate and time-on-page daily to detect any performance degradation or seasonality effects
- **Continuous testing framework**: Suggested a follow-up A/B test pipeline to iteratively optimize specific elements (call-to-action placement, headline variations, content snippets) now that the overall design is proven effective
- **Localization opportunity**: Although conversion doesn't depend on language, content preferences might; recommended targeted content recommendations by language group without redesigning the interface
- **Scaling from 100 to production traffic**: At 10K+ daily visitors, would shift to continuous experimentation platform (Optimizely, LaunchDarkly) for rapid iteration and statistical tracking

---

## Links

- GitHub: [E-News A/B Test Analysis](https://github.com/ADESHINAAJ/enews-ab-test)
- Statistical report: [Full hypothesis test documentation](https://github.com/ADESHINAAJ/enews-ab-test/blob/main/statistical_report.pdf)

---

## Executive Summary

> I conducted a controlled A/B test on a news portal landing page redesign with 100 users split equally between old and new versions. Using t-tests, proportion z-tests, chi-square, and ANOVA, I found that the new page significantly increased time-on-page and conversion rates at a 5% significance level, while proving that these benefits held uniformly across English, French, and Spanish users. The result justified immediate full rollout and launched a continuous testing culture.
