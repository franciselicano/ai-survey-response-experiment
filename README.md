# A/B Test: Effect of AI-Authored Survey Invitations on Response Rates

## Contributions

**My contributions:** Matched-pair cluster randomization, covariate balance assessment, power analysis, and the entire analysis of experimental results (including descriptive statistics and randomization inference)

**Teammates' contributions:** Survey invitation development, survey design and distribution, data collection, and summarization of student scheduling preferences from survey to inform future course offerings

## Project Materials

- [Presentation Deck](Presentation.pdf)
  - My contributions: Slides 5–11, covering matched-pair blocking, results analysis, and power analysis
- [Research Report](Research-Report.pdf)
  - My contributions: Most of the Experimental Design section; All of the Statistical Methods, Power Analysis, and Experimental Results sections
  - [R Markdown](Research-Report.Rmd)

## Description

A cluster-randomized experiment examining whether AI-authored survey invitations affect student survey response rates relative to human-authored invitations.

The experiment used cluster-level matched-pair randomization across 24 MIDS and MICS Slack cohort channels. The project includes experimental design, cluster-level treatment assignment, covariate balance assessment, simulation-based power analysis, and randomization inference respecting the cluster-level matched-pair design.

## Methods

- Matched-pair cluster randomization (blocking)
- Covariate balance assessment
- Treatment effect estimation
- Randomization inference
- Simulation-based power analysis using binomial response model

## Biggest Learnings
**1. Randomization Inference**
   
   I really enjoyed learning how randomization inference enables exact hypothesis testing that does not rely on an assumed parametric distribution for the test statistic. Over the holidays, I'm planning to explore bootstrapping, which is a similar approach that can be used for observational data.

**2. Randomization Inference Must Match the Randomization Restrictions**
   
   Randomization inference reassignments need to match the randomization design, specifically cluster-level matched-pair randomization in this experiment. If this was not maintained in the reassignments, the generated randomization distribution would not be representative of the true null distribution, and the p-value obtained would be inaccurate.
   
**3. Importance of Blocking**
   
   I literally saw how important blocking was in maximizing the power of the experiment for detecting a statistically significant treatment effect. With cohort age proving to be strongly correlated with the output variable (survey response rate) - where survey response rates decreased as cohort age increased. Had we not done cluster-level matched pair blocking by cohort age and MIDS/MICS program, our null randomization distribution would have contained permutations where all the younger cohorts were assigned to test and all older cohorts assigned to control and vice versa, resulting in a wider distribution (i.e. higher standard error), which means lower precision and lower power to detect statistical significance.
   
**4. Statistically Significant vs Statistically Significant and Meaningfully Relevant**

   Statistics is important for guarding against invalid generalizations (those which are just a product of random chance), which are more likely to happen when you only have a few independent data points. In my experience, generalizations based on a relatively high number of data points are usually statistically significant even when the difference is very small — i.e. even generalizations on small differences are likely valid since it's based on so many independent data points. After confirming the validity or a generalization, the important question becomes, what threshold of what's being measured matters to me — do I only care if there is a 0.5 pp, 5 pp, or 10 pp change in survey response rate?

   I actually half-jokingly floated the idea with my team of making either the human- or AI- authored message really bad (and the other really good) so that we could report a statistically significant finding — but this would not have been very realistic!
