earliest, most severe (New) event for the report. To consider all events, change Include the following adverse events back to All. A similar effect to subset to New events could be obtained by writing aerflg = "New" in the Filter to Include Adverse Events. As another example presented in Figure 6.30 on page 237, type aerflg ne "New" (where ne means "not equal") or aerflg in ("Stable","Modified") to limit the analysis to AEs that were previously available.

# Figure 6.29 Using the Record-Level Flag to Subset to New Events

![](bbox=[0.13, 0.23, 0.83, 0.34])

# Figure 6.30 Using the Where Statement to Subset to Previous Events

![](bbox=[0.13, 0.39, 0.83, 0.5])

# 6.6 Final Thoughts

In this section, I summarized the snapshot comparison feature which can accelerate clinical reviews from one snapshot to the next. This feature is also useful for biostatisticians as they are preparing to lock the study database. Too frequently in every database lock, outstanding queries occur that must be tracked in the DBMS and confirmed within the study database. The snapshot comparison feature makes it straightforward for the study statistician to substantiate that the necessary changes have been implemented correctly, while at the same time provides reassurance that no other unexpected changes have occurred to the database.

Currently, record-level snapshot comparison features are surfaced in most Findings, AE, Event, and Intervention reports as well as DM Distribution, either by providing record-level review flags in the report Data Filters, or by having a Include the following... option on the Filter tab of report dialogs to easily subset analyses to New records. These record-level features are not available for Risk-Based Monitoring or Fraud Detection menus. However, as was done in "6.3.2 Patient-Level" on page 214, users can create subject-level filters "6.3.2 Patient-Level" on page 214/to subset Fraud Detection analyses to those patients with New or Modified data.

As I mentioned in the introduction, the current implementation of the snapshot comparison feature does not consider data from the Trial Design domains or Relationship datasets (i.e. SUPP