
- Adverse Events (AE)
- Protocol Deviations (DV)
- Inclusion/Exclusion Criterion Not Met (IE).

Below are important details for how JMP Clinical defines various terms necessary to conduct the analysis.

- Subjects are considered RANDOMIZED if there is at least one record from DS where index(upcase(DS.DSDECOD),"RANDOMIZED") is true.

- Depending on the available information, subjects are considered SCREEN FAILURES if
  - a upcase(DM.ARM) or upcase(DM.ACTARM) = "SCREEN FAILURE", or
  - b upcase(DS.EPOCH) = "SCREENING" and upcase(DS.DSCAT) = "DISPOSITION EVENT" and upcase(DS.DSDECOD) = "^ COMPLETED", or
  - c upcase(DS.EPOCH) = "SCREENING" and upcase(DS.DSDECOD) ^= "COMPLETED", or
  - d subject is not randomized based on (1).

- To determine if subjects COMPLETED the trial, a SAS WHERE statement can be supplied in the dialog to pick the appropriate DS records (this statement should also pick the records that indicate whether a subject alternatively is marked as DISCONTINUED or WITHDRAWN). If this where statement is supplied and upcase(DS.DSDECOD) = "COMPLETED" then the subject will be considered to have completed the trial. Otherwise, based on the available variables the subject is considered to have completed the trial if
  - a upcase(DS.EPOCH) = "TREATMENT" and upcase(DS.DSCAT) = "DISPOSITION EVENT" and upcase(DS.DSDECOD) = "COMPLETED", or
  - b upcase(DS.EPOCH) = "TREATMENT" and upcase(DS.DSDECOD) = "COMPLETED", or
  - c upcase(DS.DSCAT) = "DISPOSITION EVENT" and upcase(DS.DSDECOD) = "COMPLETED".

- Similarly, subjects will be considered to have DISCONTINUED or WITHDRAWN if this where statement is supplied and upcase(DS.DSDECOD) ^= "COMPLETED". Otherwise, based on the available variables the subject is considered to have discontinued the trial if
  - a upcase(DS.EPOCH) = "TREATMENT" and upcase(DS.DSCAT) = "DISPOSITION EVENT" and upcase(DS.DSDECOD) ^= "COMPLETED", or
  - b upcase(DS.EPOCH) = "TREATMENT" and upcase(DS.DSDECOD) ^= "COMPLETED", or
  - c upcase(DS.DSCAT) = "DISPOSITION EVENT" and upcase(DS.DSDECOD) ^= "COMPLETED"

- Randomized subjects who have neither completed nor discontinued the trial are considered ONGOING.

- Depending on the available information, subjects are considered TREATED if
  - a Date/Time of First Study Treatment (DM.RFXSTDTC) is non-missing, or
  - b if records are available for the subject in the EX domain, or
  - c upcase(DM.ACTARM) not in ("SCREEN FAILURE","NOT TREATED","NOT ASSIGNED"), or
  - d upcase(DM.ARM) not in ("SCREEN FAILURE","NOT TREATED","NOT ASSIGNED"), or
  - e subject is randomized based on (1).

- An adverse event will be considered serious (an SAE) if upcase(AE.AESER) in ("Y","YES").

- An AE will be considered fatal if upcase(AE.AEOUT) in ("FATAL","DEATH") or upcase(AESDTH) in ("Y","YES").

- A subject will be considered to have signed informed consent if Date/Time of Informed Consent (DM.RFICDTC) is non-missing.

- A subject will be considered to have died if
  - a Date/Time of Death (DM.DTHDTC) is non-missing, or
  - b upcase(DM.DTHFL) in ("Y", "YES"), or
  - c the subject experienced a fatal AE (as defined in 8), or
  - d the subject discontinued the trial with upcase(DS.DSDECOD) in ("DEATH","DIED","DEAD").

- Subject discontinuations or withdrawals are separated into various reasons for discontinuation:
  - a If upcase(DS.DSDECOD) in ("DEATH","DIED","DEAD"), then the subject is considered to have Discontinued Due to Death, or
  - b If upcase(DS.DSDECOD) in ("LOST TO FOLLOW-UP","LOST TO FOLLOWUP","LOST TO FOLLOW UP","LT FU"), then the subject is considered to be Lost to Followup, or
  - c If upcase(DS.DSDECOD) in ("ADVERSE EVENT","AE"), then the subject is considered to have Discontinued Due to Adverse Event, or
  - d If upcase(DS.DSDECOD) in ("WITHDRAWAL BY SUBJECT","SUBJECT WITHDRAWAL","WITHDRAW CONSENT","SUBJECT WITHDREW CONSENT"), then the Patient Withdrawn from Study, or
  - e The subject will be considered to have Discontinued Other.

## Risk-Based Monitoring: Customizing the Review Experience

- 3.1 Introduction .................................................... 79
- 3.2 Defining Alternate Risk Thresholds and Actions ............ 80
- 3.2.1 Thresholds for Individual and Overall Risk Indicators .... 80
- 3.2.2 Thresholds for User-Added Risk Indicators ................ 87
- 3.2.3 Weights for Overall Risk Indicators ........................ 89
- 3.2.4 Defining Actions for Elevated Risk ......................... 93
- 3.3 Performing Additional Statistical and Graphical Analyses ... 95
- 3.3.1 Statistical Analyses ........................................... 95
- 3.3.2 Graphing ........................................................ 103
- 3.4 Creating JMP Scripts and Add-Ins ............................. 108
- 3.4.1 New Discontinuation Variables and Risk Thresholds ...... 108
- 3.4.2 New Adverse Event Variables and Figures ................ 114
- 3.4.3 Analyses at the Monitor Level ............................. 120
- 3.5 Final Thoughts .................................................... 124
- References ............................................................ 124

### 3.1 Introduction

In Chapter 2, I introduced the basic RBM analysis and review functionality of JMP Clinical, making use of the Default Risk Threshold data set. Further, I described how JMP Clinical makes use of available data in the study database in order to define risk indicators for RBM, and summarized how users can supplement this data with other information available from DBMS, programs, or spreadsheets. In this chapter, I describe some more advanced topics. In “3.2 Defining Alternate Risk Thresholds and Actions” on page 80, we spend some time understanding how the default risk thresholds described in Table 2.5 are done for use by the analysis programs within the **Default Risk Threshold** data set. Next, we examine how the overall risk indicators are combined from the individual risk indicators. In either case, the examples provided should give you the ability to modify and define new risk thresholds to tailor the analysis in a way most appropriate for your clinical trials. In Sections “3.3 Performing Additional Statistical and Graphical Analyses” on page 95 and “3.4 Creating JMP Scripts and Add-Ins” on page 108, I illustrate how the analyst can easily customize their review experience to generate additional statistical and graphical analyses, and by using JMP scripts and Add-Ins to define new risk indicators from the RBM site- or country-level data tables, respectively.

### 3.2 Defining Alternate Risk Thresholds and Actions

#### 3.2.1 Thresholds for Individual and Overall Risk Indicators

JMP Clinical is shipped with a predefined set of risk thresholds contained within the **Default Risk Threshold** data set. This set of thresholds can be applied or selected by choosing **Default Risk Threshold** in either the **Risk-Based Monitoring** or **Define Risk Threshold Data Set** reports. Default thresholds were based partially on suggestions from Section 8.1.4 in the TransCelerate BioPharma Position Paper, and are intended to illustrate some of the flexibility in threshold definitions that are available to the user [1]. The **Default Risk Threshold** data set serves two purposes. First, it gives users the opportunity to start analyzing their data quickly. Second, it assists users in developing their own risk threshold data sets by serving as an initial template, and by providing guidance for how to develop risk thresholds by comparing the data set to the examples described in Section 2.2.3. While the **Default Risk Threshold** data set is certainly useful for getting started, it is not expected to be appropriate across all situations. For example, based on the trial population, certain studies (e.g., those in pediatrics) may require more stringent risk thresholds to alert the sponsor to any important differences in safety across the study sites. Further, trials with one or more adaptations may have more exacting criteria for certain quality measures to ensure that data used for study modifications are as close to error-free as possible. Even over the course of the same trial, risks for certain variables may change based on the comfort level of important procedures among the clinical sites, or the discovery that certain parts of the protocol may have been misinterpreted, necessitating additional training.

Define Risk Threshold Data Set allows the user to select a risk threshold data set to be used as a starting template for creating a new set of thresholds for the RBM analysis and review. The report opens the selected risk threshold data set, permitting the user to change thresholds for moderate or severe risk (yellow or red, respectively) as well as the weights used to combine individual variables into the overall risk indicator (Figure 3.1 on page 81). The same set of risk thresholds are applied to the values of the site- and country-level risk indicator data tables. Risk
