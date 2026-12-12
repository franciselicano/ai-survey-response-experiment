# Effect of AI-Authored Survey Invitations on Response Rates

## Project Materials

**Individual contributions:** Independently designed and conducted the cluster-level matched-pair randomization procedure, covariate balance assessment, simulation-based power analysis, and randomization inference.

- [Presentation Deck](Presentation.pdf) *(Individual contributions: Slides 5–11, covering matched-pair blocking, results analysis, and power analysis)*
- [Research Report](ai-survey-response-experiment.pdf) *(Finalizing – randomization inference, conclusion, appendix sections pending)*
  - [R Markdown](ai-survey-response-experiment.Rmd)

## Biggest Learnings
**1. Randomization Inference**
   
   I really enjoyed learning how randomization inference enables exact hypothesis testing that does not rely on an assumed parametric distribution for the test statistic. Over the holidays, I'm planning to explore bootstrapping, which is a similar approach that can be used for observational data.

**2. Randomization Inference Must Match the Randomization Restrictions**
   
   Randomization inference reassignments need to match the randomization design, specifically cluster-level matched-pair randomization in this experiment. If this was not maintained in the reassignments, the generated randomization distribution would not be representative of the true null distribution, and the p-value obtained would be inaccurate.
   
**3. Importance of Blocking**
   
   I literally saw how important blocking was in maximizing the power of the experiment for detecting a statistically significant treatment effect. With cohort age proving to be strongly correlated with the output variable (survey response rate), had we not done cluster-level matched pair blocking by cohort age and MIDS/MICS program, the null distribution, observed through randomization inference, would have been much wider, meaning a higher standard error, resulting in lower precision and power.
   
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
