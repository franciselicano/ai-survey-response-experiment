# A/B Test: Effect of AI-Authored Survey Invitations on Response Rates

## Contributions

**My contributions:** Matched-pair cluster randomization, covariate balance assessment, power analysis, and entire analysis of experimental results (including descriptive statistics and randomization inference)

**Teammates' contributions:** survey invitation development, survey design and distribution, data collection, and summarization of student scheduling preferences from survey to inform future course offerings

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

- Cluster-randomized experimental design
- Matched-pair randomization
- Covariate balance assessment
- Randomization inference
- Simulation-based power analysis
- Binomial response modeling

## Biggest Learnings
**1. Randomization Inference**
   
   I really enjoyed learning how randomization inference enables exact hypothesis testing that does not rely on an assumed parametric distribution for the test statistic. Over the holidays, I'm planning to explore bootstrapping, which is a similar approach that can be used for observational data.

**2. Randomization Inference Must Match the Randomization Restrictions**
   
   Randomization inference reassignments need to match the randomization design, specifically cluster-level matched-pair randomization in this experiment. If this was not maintained in the reassignments, the generated randomization distribution would not be representative of the true null distribution, and the p-value obtained would be inaccurate.
   
**3. Importance of Blocking**
   
   I literally saw how important blocking was in maximizing the power of the experiment for detecting a statistically significant treatment effect. With cohort age proving to be strongly correlated with the output variable (survey response rate) - where survey response rates decreased as cohort age increased. Had we not done cluster-level matched pair blocking by cohort age and MIDS/MICS program, our null randomization distribution would have contained permutations where all the younger cohorts were assigned to test and all older cohorts assigned to control and vice versa, resulting in a wider distribution (i.e. higher standard error), which means lower precision and lower power to detect statistical significance.
   
**4. Statistically Significant vs Statistically Significant and Meaningfully Relevant**

   In my opinion, Statistics is especially important when you have small sample sizes because it guards against making inferences from observations which are really just a product of random chance. In my experience, observations based on very large sample sizes usually are statistically significant (i.e. the likelihood that your observation is just due to random chance is very low). With large sample sizes, the more important question becomes what is a meaningful observation for you. In this experiment, is a 1 pp difference in response rate relevant to you or would it have to be a 10 pp difference to be relevant.

   I actually half-jokingly floated the idea with my team of making either the human- or AI- authored message really bad so that we can have a finding that rejects H0 - but this would not have been very realistic!
