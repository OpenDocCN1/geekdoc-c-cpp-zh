
| Excel Column | Description |
| :--- | :--- |
| CLASS | Set to the general SDTM class. You can find these defined for the standard domains in the CDISC SDTM documentation. |
| ARCHIVELOCATIONID | This is the file reference to where the actual domain dataset lives. If you assume that the SDTM domains will be located in the same folder as the define.xml file, you can just set this to /domainname where domainname is your domain name. For example, /.AE. |

To see the Table of Contents metadata that we use for this chapter, refer to “Appendix B.1 – Table of Contents Metadata.” When the Table of Contents metadata is put in the define.xml and rendered in Internet Explorer, it looks like this:

| Dataset | Description | Structure | Purpose | Keys | Location |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AE | Adverse Events | Events - Events - One record per event per subject | Tabulation | STUDYID, USUBJID, AEDECOD, AEISTDTC | ... |
| DM | Demographics | Special Purpose - Special Purpose - One record per event per subject | Tabulation | STUDYID, USUBJID | ... |
| EX | Exposure | Interventions - One record per constant dosing interval per subject | Tabulation | STUDYID, USUBJID, EXTRT, EXSTDTC | ... |
| LB | Laboratory Tests | Findings - Findings - One record per lab test per subject | Tabulation | STUDYID, USUBJID, LBCAT, LBTESTCD, VISITNUM | ... |
| SUPPQM | DM - Supplemental Qualifiers | Supplemental Qualifier - Supplemental Qualifier - One record per qualifier | Tabulation | STUDYID, RDOMAIN, USUBJID, IDVAR, IDVARVAL, QNAM | ... |
| TA | Trial Arms | Trial Design - One record per planned Element per subject | Tabulation | STUDYID, ARMCD, TAETORD | ... |
| TE | Trial Elements | Trial Design - One record per planned Element | Tabulation | STUDYID, ETCD | ... |
| TI | Trial Inclusion/Exclusion Criteria | Trial Design - One record per IE criterion | Tabulation | STUDYID, IETESTCD | ... |
| TS | Trial Summary | Trial Design - One record per trial summary parameter value | Tabulation | STUDYID, TSSEQ | ... |
| TV | Trial Visits | Trial Design - One record per planned Visit per Arm | Tabulation | STUDYID, VISITNUM, ARMCD | ... |
| XP | Patient Scores | Findings - One record per subject per visit | Tabulation | STUDYID, USUBJID, XPTESTCD, VISITNUM | ... |

## Variable-Level Metadata

Domain-level or dataset-level metadata is descriptive information about the SDTM domain itself. This metadata is used for the domain variable content or the ItemRef component of the define.xml file. It is also used for the variable definitions section of ItemDef of the define.xml file. This metadata is the workhorse of building the SDTM domains in Base SAS because it holds the definitional framework of each SDTM domain and variable. This metadata contains definitions such as your SAS label, SAS variable type, SAS variable length, any codelist name, and other associated metadata. Each row in this metadata represents a variable in an SDTM domain dataset.

The variable-level metadata is described in the following table.

### Table 2.2: Variable-Level Metadata

| Excel Column | Description |
|---|---|
| DOMAIN | This is the name of the SDTM domain and should match the NAME in the Table of Contents metadata file. |
| VARNUM | The order of the variable as it is to appear in the SDTM domain, as well as the order in which it appears in define.xml. You can get the general order of SDTM variables from the SDTM metadata spreadsheet sdmv1_2sdmiv3_1_2_2009_03_27_final.xls. However, if you add variables to domains as the SDTM allows, then you need to insert those variables as best you can. |
| VARIABLE | The name of the SDTM variable dictated by CDISC. |
| TYPE | This should be text, integer, float, datetime, date or time, as appropriate. Note that SAS datasets have types of only numeric or character, so you need to add this lower level of variable type specificity. |
| LENGTH | The length of the SDTM variable for TYPES of integer, float, or text only. For SAS numeric variables, you can generally just set this to 8. For character variables, you need to define what this length is. Note that CDISC does not dictate variable lengths. You should stop and deliberate about what your standard lengths should be. Also note that the FDA addressed the issue of having needlessly long text variables in the “CDER Common Data Standards Issues Document.” |
| LABEL | The label of the SDTM variable as dictated by CDISC. |
| SIGNIFICANTDIGITS | If type=float, then this should be populated with the integer representing the number of decimal places for the variable. |
| ORIGIN | This text should describe from where the variable comes. For example, “CRF page 5,” “Central laboratory data,” or even “derived” for a SDTM variable like AGE. |
| COMMENT | This is a free text field where you can put any comment about the variable. Note that if you have a computational method defined, then the standard CDISC-supplied style sheet places that text in the “Comment” column in the define.xml file. |
| DISPLAYFORMAT | This is the display format for numeric values. |
| COMPUTATIONMETHODOID | If the variable has a computational method, then this variable points to that computational method unique identifier (for example AGE CALCULATION). |
| CODELISTNAME | If the variable has controlled terminology, whether CDISC-supplied or not, this variable points to the unique identifier of that codelist. This CODELISTNAME value is also used to populate the CODELIST OID. |
| MANDATORY | This specifies whether an observation for the variable is mandatory to be present and not null. It can be populated with Yes or No. The authors suggest that SDTM variables that have a core definition of Required be set to Yes. Otherwise, this is set to No. |
| ROLE | In general, this is the role of the SDTM variable, as dictated by CDISC. |
| ROLECODELIST | Here we set this to ROLECODE everywhere as the unique identifier that points to the ROLECODE codelist for ROLE. |
| VALUELISTOID | If the variable has value-level metadata, this variable points to the unique identifier of the value-level metadata. For example, in the SDTM LB domain for lab data later in this chapter, LBTESTCD has value-level metadata associated with the value-level unique ID LBTESTCDVALUE. |

To see the variable-level metadata that we use in this chapter, refer to “Appendix B.2 – Variable-Level Metadata.” When the variable level metadata is put in the define.xml and rendered in Internet Explorer, the section for the AE domain looks like this:

| Variable | Label | Type | Controlled Terms or Format | Origin | Role | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| STUDYID | Study Identifier | text | | Derived | Identifier | |
| DOMAIN | Domain Abbreviation | text | | Derived | Identifier | |
| USUBJID | Unique Subject Identifier | text | | Derived | Identifier | |
| AESEQ | Sequence Number | integer | | Derived | Identifier | |
| AETERM | Reported Term for the Adverse Event | text | | CRF page 6 | Topic | |
| AEDECOD | Dictionary-Derived Term | text | CodeList AEDECOD | Derived | Synonym Qualifier | |
| AEBODSYS | Body System or Organ Class | text | CodeList AEBODSYS | Derived | Record Qualifier | |
| AESEV | Severity Intensity | text | CodeList AESEV | CRF page 6 | Record Qualifier | |
| AESER | Serious Event | text | CodeList NY | CRF page 6 | Record Qualifier | |
| AEACN | Action Taken with Study Treatment | text | CodeList ACN | CRF page 6 | Record Qualifier | |
| AEREL | Causality | text | CodeList AEREL | CRF page 6 | Record Qualifier | |
| AESTARTTC | Start Date/Time of Adverse Event | date | | CRF page 6 | Timing | |
| AEENDTC | End Date/Time of Adverse Event | date | | CRF page 6 | Timing | |
| AESTARTY | Study Day of Start of Adverse Event | integer | | Derived | Timing | |
| AEENDY | Study Day of End of Adverse Event | integer | | Derived | Timing | |

## Codelist Metadata

Codelists are the controlled terminology applied to your SDTM variables. An example of this controlled terminology is attached to the SEX variable in the DM domain. The SEX variable has the CDISC-defined controlled terminology set called "SEX," which includes M=Male, F=Female, and other codes. You will probably need to get your codelist data from multiple places. You can get the CDISC standard SDTM codelists by going to the CDISC web site at http://www.cdisc.org/terminology, which points you to the NCI Enterprise Vocabulary Services (EVS). EVS has the codelists available to you in Microsoft Excel format. You will also have other codelists that your data might use. These can be local to your company or to the trial. Finally, you might need to point to external codelists such as ones used for various medical dictionaries.
