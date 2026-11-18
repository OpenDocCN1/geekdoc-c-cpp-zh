The standard column for all other rows/domains is changed to XYZ std CDISC-SDTM to point at the newly revised standard.

Now that the study and domain-level information has been defined, you need to edit the domain variable-level metadata. That dataset can be found at C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\metadata\reference_columns.sas7bdat. Here again you need to add the data for the new XP and SUPPPD domains. The order, length, displayformat, xmlcodelist, origin, term, and algorithm columns were edited as needed. The AE domain was edited to get rid of SDTM terminologies that were optional. The other domains were left as they were. Lengths on studyid, domain, and usubjid were updated for consistency across domains, even though a majority of the domains are not used in this exercise.

Note that editing the reference_columns dataset can be quite time consuming as this is the step where you have to enter the majority of your standard metadata. CDISC does not specify standard lengths of variables for the SDTM, so you need to make that effort here in the length variable. Order needs to be set so that you have the variables appear in your dataset in the proper order. The codelist needs to be set to point to the proper controlled terminology. Origin is set to tell the reviewer where the variable can be found on the CRF. The algorithm column defines your computational method if you have one. Here is a snapshot of the edits made to the DM rows of the reference_columns dataset:

| # | SASref | table | columns | label | order | type | length | displayformat | xmlcodelist | origin | role | term | algorithm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 114 | REFDATA | DM | STUDYID | Study Identifier | 1 | C | 20 | | Text | Derived | Identifier | |
| 115 | REFDATA | DM | DOMAIN | Domain Abbreviation | 2 | C | 2 | | Text | Derived | Identifier | DM |
| 116 | REFDATA | DM | USUBJID | Unique Subject Identifier | 2 | C | 20 | | Text | Derived | Identifier | |
| 117 | REFDATA | DM | SUBJID | Subject Identifier | 6 | C | 10 | | Text | Derived | Identifier | |
| 118 | REFDATA | DM | RFSTDTC | Subject Reference Start | 6 | C | 16 | | ISO8601 | RecordQualifier | ISO8601 |
| 119 | REFDATA | DM | RFENDTC | Subject Reference End | 7 | C | 16 | | ISO8601 | RecordQualifier | ISO8601 |
| 120 | REFDATA | DM | SITEID | Study Site Id | 8 | C | 10 | | CRF Page | RecordQualifier | |
| 121 | REFDATA | DM | BRTHDTC | Date/Time of Birth | 8 | C | 10 | | ISO8601 | RecordQualifier | ISO8601 |
| 122 | REFDATA | DM | DTHDTC | Date/Time of Death | 8 | C | 10 | | ISO8601 | RecordQualifier | ISO8601 | AGE CALCULATION |
| 123 | REFDATA | DM | AGE | Age | 10 | C | 3 | | AGE | Derived | VariableQualifier | |
| 124 | REFDATA | DM | SEX | Sex | 11 | C | 1 | | SEX | Derived | VariableQualifier | |
| 125 | REFDATA | DM | RACE | Race | 12 | C | 40 | | RACE | Protocol Qualifier | RACE |
| 126 | REFDATA | DM | ETHNIC | Ethnicity | 13 | C | 40 | | ETHNIC | Protocol Qualifier | ETHNIC |
| 127 | REFDATA | DM | ARM | Description of Planned Arm | 14 | C | 40 | | ARMFA | RecordQualifier | |
| 128 | REFDATA | DM | COUNTRY | Country | 15 | C | 7 | | COUNTRY | Derived | RecordQualifier | COUNTRY100110 T18 |

# Edit the XYZ123 SAS Clinical Standards Toolkit Control Files

Now that the XYZ123 metadata has been standardized in the SAS Clinical Standards Toolkit to meet your needs, you need to make a couple edits to a few control files so that you can register the XYZ123 standard into the toolkit. First, you need to copy the initialization files initialize.properties and validation.properties from the base SDTM standard at C:\sas\toolkit_global_library\standards\cdisc-sdtm-3.1.2-1.3\programs to the XYZ custom standard at C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\programs. Next, you need to edit the standardsreferences dataset for the registration program to run. The standardsreferences dataset is a controlling metadata dataset that tells the SAS Clinical Standards Toolkit where it can find the objects that it needs for the various tasks that it performs.

The standardsreferences dataset for standard XYZ123 can be found at C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\control\standardsreferences.sas7bdat. Change the standard variable to XYZ std CDISC-SDTM and remove the sasmacro entry as it is not needed. All sasref entries are changed to start with the letters “xyz”