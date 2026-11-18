| Variable | Label | Type | Controlled Terms or Format | Origin | Role | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| STUDYID | Study Identifier | text | | Derived | Identifier | |
| DOMAIN | Domain Abbreviation | text | | Derived | Identifier | |
| USUBJID | Unique Subject Identifier | text | | Derived | Identifier | |
| AESEQ | Sequence Number | integer | | Derived | Identifier | |
| AETERM | Reported Term for the Adverse Event | text | | CRF page 6 | Topic | |
| AEDECOD | Dictionary-Derived Term | text | CodeList AEDECOD | Derived | Synonym Qualifier | |
| AEBO DSYS | Body System or Organ Class | text | CodeList AEBO DSYS | Derived | Record Qualifier | |
| AESEV | Severity Intensity | text | CodeList AESEV | CRF page 6 | Record Qualifier | |
| AESER | Serious Event | text | CodeList NY | CRF page 6 | Record Qualifier | |
| AEACN | Action Taken with Study Treatment | text | CodeList ACN | CRF page 6 | Record Qualifier | |
| AEACN | Causality | text | CodeList AEREL | CRF page 6 | Record Qualifier | |
| AEENDTC | Start Date/Time of Adverse Event | date | | CRF page 6 | Timing | |
| AEENDTC | End Date/Time of Adverse Event | date | | CRF page 6 | Timing | |
| AEENDY | Study Day of Start of Adverse Event | integer | | Derived | Timing | |
| AEENDY | Study Day of End of Adverse Event | integer | | Derived | Timing | |

# Codelsit Metadata

Codelsits are the controlled terminology applied to your SDTM variables. An example of this controlled terminology is attached to the SEX variable in the DM domain. The SEX variable has the CDISC-defined controlled terminology set called "SEX," which includes M=Male, F=Female, and other codes. You will probably need to get your codelist data from multiple places. You can get the CDISC standard SDTM codelists by going to the CDISC web site at http://www.cdisc.org/terminology, which points you to the NCI Enterprise Vocabulary Services (EVS). EVS has the codelists available to you in Microsoft Excel format. You will also have other codelists that your data might use. These can be local to your company or to the trial. Finally, you might need to point to external codelists such as ones used for various medical dictionaries.