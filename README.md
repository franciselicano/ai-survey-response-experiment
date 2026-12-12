# Effect of AI-Authored Survey Invitations on Response Rates

## Project Materials

**Individual contributions:** Independently designed and conducted the cluster-level matched-pair randomization procedure, covariate balance assessment, simulation-based power analysis, and randomization inference.

- [Presentation Deck](Presentation.pdf) *(Individual contributions: Slides 5–11, covering matched-pair blocking, results analysis, and power analysis)*
- [Research Report](ai-survey-response-experiment.pdf) *(Finalizing – randomization inference, conclusion, appendix sections pending)*
  - [R Markdown](ai-survey-response-experiment.Rmd)

## Biggest Learnings
1. Randomization Inference
   
   I really enjoyed learning how randomization inference enables exact hypothesis testing without relying on an assumed parametric distribution for the test statistic. Over the holidays, I'm planning to explore bootstrapping, which is a similar approach that can be used for observational data.
   
2. Blocking
   
   I literally saw how important blocking was. Had we not done cluster-level matched pair blocking, with response rate proving to be strongly correlated with our output variable (response rate), the distribution seen in randomization inference would have been much wider, meaning higher standard errors, lower precision, and lower power to detect if the treatment had an effect.
   
4. Randomization Inference Must Match the Randomization Restrictions
   
   Otherwise, the generated null randomization distribution would not be representative to the true distribution
   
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
