syntax. The replicate weights specified in the REPWEIGHTS statement are the full-sample JRR replicate weight variables generated in the pre-imputation step (above). If an additional level of subpopulation analysis (e.g., by male and female) is desired within the subset of cases (e.g., persons age eight and older) that were imputed, follow the standard procedure and include a DOMAIN statement (e.g., DOMAIN RIAGENDR;) in the SURVEY procedure.

**PROC MIANALYZE Estimation and Inference (Step 3):** Follow standard PROC MIANALYZE procedures for survey data described in Section 4.4 above.

This four-step procedure to correctly impute and analyze data for restricted subsets of a complex sample requires only the one-time addition of the pre-imputation step and minor modifications to PROC MI and SURVEY analysis procedures. We illustrate this sequence of steps in detail in the example analyses presented in sections 5.3.1, 5.3.2, 5.3.4, 6.4.1, and 6.4.2.

# 4.6 Summary

This chapter has focused on the role that an experimental or observation data collection design may play in multiple imputation of missing observations in the study data set. A special emphasis has been placed on practical methods of incorporating features of complex sample survey designs in a SAS MI analysis conducted using the MI and MIANALYZE procedures. In the chapters to follow, the procedures described in this chapter will be used for all examples that are based on a complex sample survey data set such as the NHANES, NCS-R, or HRS.