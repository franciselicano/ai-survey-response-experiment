# Effect of AI-Authored Survey Invitations on Response Rates

## Project Materials

**Individual contributions:** Independently designed and conducted the cluster-level matched-pair randomization procedure, covariate balance assessment, simulation-based power analysis, results analysis including randomization inference.

- [Presentation Deck](Presentation.pdf)
  - Individual contributions: Slides 5–11, covering matched-pair blocking, results analysis, and power analysis
- [Research Report](Research-Report.pdf)
  - Individual contributions: Most of experimental details; All of statistical methods, power analysis, and experimental results
- [R Markdown](Research-Report.Rmd)

## Biggest Learnings
**1. Randomization Inference**
   
   I really enjoyed learning how randomization inference enables exact hypothesis testing that does not rely on an assumed parametric distribution for the test statistic. Over the holidays, I'm planning to explore bootstrapping, which is a similar approach that can be used for observational data.

**2. Randomization Inference Must Match the Randomization Restrictions**
   
   Randomization inference reassignments need to match the randomization design, specifically cluster-level matched-pair randomization in this experiment. If this was not maintained in the reassignments, the generated randomization distribution would not be representative of the true null distribution, and the p-value obtained would be inaccurate.
   
**3. Importance of Blocking**
   
   I literally saw how important blocking was in maximizing the power of the experiment for detecting a statistically significant treatment effect. With cohort age proving to be strongly correlated with the output variable (survey response rate) - where survey response rates decreased as cohort age increased. Had we not done cluster-level matched pair blocking by cohort age and MIDS/MICS program, our null randomization distribution would have contained permutations where all the younger cohorts were assigned to test and all older cohorts assigned to control and vice versa, resulting in a wider distribution (i.e. higher standard error), which means lower precision and lower power to detect statistical significance.
   
**4. Statistically Significant vs Statistically Significan and Meaningfully Relevant**
   
   Granted that the statistical power for our 24 cluster experiment was low, which may have caused our failure to detect a treatment effect. I actually half-jokingly floated the idea of making either the human- or AI- authored message really bad so that we can have a finding that rejects H0 - but also this would not have been reflective of real life! Our exact p-values were so high, 0.81 at the overall-level and 1.00  at the program-level (1.00 - wow, how "unlucky"; our observed average treatment estimates were "extremely un-extreme") that maybe there really was no treatment effect or at least one that is meaningful. In my not so vast experience, most hypotheses that are generated reasonably achieve statistical significance (i.e. a difference that likely didn't just happen by chance), but even with statistical significance, the question is whether the difference is relevant to you. If there would be a +/- 3 pp effect on response rates between human- and AI- authored surveys, many people would care, but if the difference is just 0.10 pp effect (just as an example, our observed effect was actually higher than this), then most people would probably decide authorship agnostic of the statistically significant treatment effect.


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
