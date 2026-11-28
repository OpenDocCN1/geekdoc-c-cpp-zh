
## THE BREAST DATA SET: SURVIVAL DATA FOR BREAST CANCER PATIENTS

The BREAST data set (displayed in Output 5.4) contains survival data for 45 breast cancer patients. The data are taken from Collett (1994) except that survival time for the 8th patient is changed from 26 to 25 to eliminate ties. The variables are as follows:

- SURV is the survival time (or censoring time) in months, beginning with the month of surgery.
- DEAD 1 = dead; 0 = alive.
- X has a value of 1 if the tumor had a positive marker for metastasis; otherwise, X has a value of 0.

## THE JOBDUR DATA SET: DURATIONS OF JOBS

The JOBDUR data set consists of 100 simulated observations of jobs and job holders. Results of analyzing these data were reported in Output 5.9 and 5.10. The variables are as follows:

- DUR is the length of the job in years (integer values only).
- EVENT 1 = quit; 2 = fired; 0 = censored.
- ED is the number of years of completed schooling.
- PRESTIGE is a measure of the prestige of the job.
- SALARY is the salary in thousands of dollars.

For the analyses in Chapter 5, firings were treated as censoring.

## THE ALCO DATA SET: SURVIVAL OF CIRRHOSIS PATIENTS

The ALCO data set, displayed in Output 5.15, consists of simulated data for 29 alcoholic cirrhosis patients. The variables are as follows:

- SURV is the number of months from diagnosis until death or termination of the study.
- DEAD has a value of 1 if the patient died; otherwise, DEAD has a value of 0.
- TIME2-TIME10 represent the time of clinic visits in months since diagnosis.
- PT1-PT10 is the blood coagulation measure at diagnosis and at subsequent clinic visits.

## THE LEADERS DATA SET: TIME IN POWER FOR LEADERS OF COUNTRIES

The LEADERS data set, analyzed in Chapter 6, “Competing Risks,” is described in detail by Henry Bienen and Nicolas van de Walle (1991), who generously provided me with the data. Each record in the data set corresponds to a spell in power for a primary leader of a country. I used a subset of the original data, restricting the spells to countries outside of Europe, North America, and Australia; spells that began in 1960 or later; and only the first leadership spell for those leaders with multiple spells. This left a total of 472 spells.

Each record includes the following variables:

- YEARS is the number of years in power, integer valued. Leaders in power less than 1 year have a value of 0.
- LOST 0 = still in power in 1987; 1 = exit by constitutional means; 2 = death by natural causes; and 3 = nonconstitutional exit.
- MANNER specifies how the leader reached power: 0 = constitutional means; 1 = nonconstitutional means.
- START is the leader's year of entry into power.
- MILITARY is the background of the leader: 1 = military; 0 = civilian.
- AGE is the age of the leader, in years, at the time of entry into power.
- CONFLICT is the level of ethnic conflict: 1 = medium or high; 0 = low.
- LOGING is the natural logarithm of GNP per capita (dollar equivalent) in 1973.
- GROWTH is the average annual rate of per capita GNP growth between 1965 and 1983.
- POP is the population, in millions (year not indicated).
- LAND is the land area, in thousands of square kilometers.
- LITERACY is the literacy rate (year not indicated).
- REGION 0 = Middle East; 1 = Africa; 2 = Asia; 3 = Latin America.

## THE RANK DATA SET: PROMOTIONS IN RANK FOR BIOCHEMISTS

The RANK data set, analyzed in Chapter 7, “Analysis of Tied or Discrete Data with PROC LOGISTIC,” contains records for 301 biochemists who at some point in their careers were assistant professors at graduate departments in the U.S. The event of interest is a promotion to associate professor. The data set includes the following variables:

- **DUR** is the number of years from the beginning of the job to promotion or censoring (ranges from 1 to 10, in integers).
- **EVENT** has a value of 1 if the person was promoted; otherwise, EVENT has a value of 0.
- **UNDGRAD** specifies the selectivity of the undergraduate institution (ranges from 1 to 7).
- **PHDMED** has a value of 1 if the person received a Ph.D. from a medical school; otherwise, PHDMED has a value of 0.
- **PHDPREST** is a measure of the prestige of the Ph.D. institution (ranges from 0.92 to 4.62).
- **ART1–ART10** specify the cumulative number of articles published in each of the 10 years.
- **CIT1–CIT10** specify the number of citations in each of the 10 years to all previous articles.
- **PREST1** is a measure of the prestige of the first employing institution (ranges from 0.65 to 4.6).
- **PREST2** is the measure of the prestige of the second employing institution (same as PREST1 for those who did not change employers). No one had more than two employers during the period of observation.
- **JOBTIME** is the year of employer change, measured from the start of the assistant professorship (coded as missing for those who did not change employers).

## THE JOBMULT DATA SET: REPEATED JOB CHANGES

The JOBMULT data set contains simulated information for 395 jobs observed over a period of 20 years for 100 people. The first 20 cases are displayed in Output 8.1, with analytic results in Output 8.2 through 8.9.

- **ID** is a unique identification number for each person.
- **EVENT** has a value of 1 if the job was terminated; EVENT has a value of 0 if censored.
- **ED** is the number of years of schooling completed.
- **SEQ** is the number of the job in each person's sequence.
- **DURATION** is the length of the job until termination or censoring.
- **PRESTIGE** is a measure of the prestige of the job, ranging from 1 to 100.
- **LOGSAL** is the natural logarithm of the annual salary at the beginning of the job.

## REFERENCES

Aitkin, M.; Anderson, D. A.; Francis, B.; and Hinde, J. P. (1989). Statistical Modelling in GLIM, Oxford: Clarendon Press.

Allison, P. D. (1982). “Discrete-Time Methods for the Analysis of Event Histories,” in Sociological Methodology 1982, ed. S. Leinhardt, San Francisco, CA: Jossey-Bass, 61–98.

Allison, P. D. (1984). Event History Analysis, Beverly Hills, CA: Sage Publications.

Allison, P. D. (1987). “Introducing a Disturbance Into Logit and Probit Regression Models,” Sociological Methods and Research, 15, 355–374.

Allison, P. D. (1996). “Fixed Effects Partial Likelihood for Repeated Events,” Sociological Methods and Research, 25, 207–222.

Allison, P. D. (2002). “Bias in Fixed-Effects Cox Regression with Dummy Variables,” unpublished paper, Department of Sociology, University of Pennsylvania.

Andersen, P. K. and Gill, R. D. (1982). “Cox’s Regression Model for Counting Processes: A Large Sample Study,” The Annals of Statistics, 10, 1100–1120.

Begg, C. B. and Gray, R. (1984). “Calculation of Polychotomous Logistic Regression Parameters Using Individualized Regressions,” Biometrika, 71, 11–18.

Bienen, H. S. and van de Walle, N. (1991). Of Time and Power, Stanford, CA: Stanford University Press.

Breslow, N. E. (1974). “Covariance Analysis of Censored Survival Data,” Biometrics, 30, 89–99.

Chamberlain, G. A. (1985), “Heterogeneity, Omitted Variable Bias, and Duration Dependence,” in Longitudinal Analysis of Labor Market Data, eds. J. J. Heckman and B. Singer, New York: Cambridge University Press, 3–38.

Collett, D. (2003), Modelling Survival Data in Medical Research, Second Edition, London: Chapman & Hall.

Cox, D. R. (1972), “Regression Models and Life Tables” (with discussion), Journal of the Royal Statistical Society, B34, 187–220.

Cox, D. R. and Oakes, D. (1984), Analysis of Survival Data, London: Chapman & Hall.

Cox, D. R. and Snell, E. J. (1989), The Analysis of Binary Data, Second Edition, London: Chapman & Hall.

Crowley, J. and Hu, M. (1977), “Covariance Analysis of Heart Transplant Survival Data,” Journal of the American Statistical Association, 72, 27–36.

Daniels, M. J. and Hogan, J. W. (2008), Missing Data in Longitudinal Studies: Strategies for Bayesian Modeling and Sensitivity Analysis, London: Chapman and Hall.

DeLong, D. M.; Guirguis, G. H.; and So, Y. C. (1994), “Efficient Computation of Subset Selection Probabilities with Application to Cox Regression,” Biometrika, 81, 607–611.

Efron, B. (1977), “The Efficiency of Cox’s Likelihood Function for Censored Data,” Journal of the American Statistical Association, 76, 312–319.

Elandt-Johnson, R. C. and Johnson, N. L. (1980), Survival Models and Data Analysis, New York: John Wiley & Sons, Inc.

Farewell, V. T. and Prentice, R. L. (1977), “A Study of Distributional Shape in Life Testing,” Technometrics, 19, 69–75.

Farewell, V. T. and Prentice, R. L. (1980), “The Approximation of Partial Likelihood with Emphasis on Case-Control Studies,” Biometrika, 67, 273–278.
