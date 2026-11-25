
## Output 6.1 Output for PROC CONTENTS of DM Domain

| The CONTENTS Procedure | | | |
|---|---|---|---|
| Data Set Name | PERM.DM | Observations | 906 |
| Member Type | DATA | Variables | 19 |
| Engine | V9 | Indexes | 0 |
| Created | 11/30/2012 15:00:05 | Observation Length | 288 |
| Last Modified | 11/30/2012 15:00:05 | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | YES |

### Alphabetic List of Variables and Attributes

| # | Variable | Type | Len | Label |
|---|---|---|---|---|
| 11 | AGE | Num | 8 | Age |
| 12 | AGEGU | Char | 10 | Age Units |
| 16 | ARM | Char | 20 | Description of Planned Arm |
| 15 | ARMCD | Char | 20 | Planned Arm Code |
| 16 | BRTHDTC | Char | 20 | Date/Time of Birth |
| 17 | COUNTRY | Char | 3 | Country |
| 18 | DMDTC | Char | 20 | Date/Time of Collection |
| 19 | DMIDY | Num | 8 | Study Day of Collection |
| 2 | DOMAIN | Char | 2 | Domain Abbreviation |
| 8 | INVIND | Char | 10 | Investigator Identifier |
| 9 | INVNAM | Char | 10 | Investigator Name |
| 14 | RACE | Char | 50 | Race |
| 6 | RFENDTC | Char | 20 | Subject Reference End Date/Time |
| 5 | RFSTDTC | Char | 20 | Subject Reference Start Date/Time |
| 13 | SEX | Char | 1 | Sex |
| 7 | SITEID | Char | 10 | Study Site Identifier |
| 1 | STUDYID | Char | 7 | Study Identifier |
| 4 | SUBJID | Char | 40 | Subject Identifier for the Study |
| 3 | USUBJID | Char | 6 | Unique Subject Identifier |

| Sort Information | |
|---|---|
| Sorted by | STUDYID USUBJID |
| Validated | YES |
| Character Set | ANSI |

To save sorting metadata to a SAS-formatted data set, the programming team can apply either of the following approaches:

```
PROC SORT data = DM out = library.DM;
   by STUDYID USUBJID;
run;
```

or

```
data library.DM(sortedby = STUDYID USUBJID);
   set DM;
run;
```

If study domains do not have the SORTEDBY metadata defined, JMP Clinical attempts to derive the keys based upon the presence of variables suggested in the SDTM Implementation Guide. Note that keys derived in this fashion may not represent the optimal set of variables for a given domain. This raises an important point: what happens if the supplied keys do not define the records uniquely within each domain? When the study is first added to JMP Clinical, the **Duplicates and Keys Report** details the records that cannot be uniquely determined based on the provided or derived keys. These records, like all records when first registering a study, will initially be labeled as New (“6.3.1 Record-Level” on page 212) in JMP Clinical. However, any record-level notes that are system- or user-generated for a particular set of key values where duplicates are present would naturally be associated with two or more records. This may be acceptable if there are few duplicates with which to contend, but any duplicates should be reviewed as potential data errors (data that was mistakenly entered twice) or deficiencies with the supplied keys. When the study data is updated and redundancies remain, JMP Clinical will be unable to match these records between the snapshots. These records are referred to as Non-Unique, since JMP Clinical cannot assess whether any changes occurred between the snapshots. Again, if there are few duplicates, these Non-Unique records can be reviewed at every snapshot for correctness. For **Nicardipine Early Snapshot**, you will notice that several duplicates exist within the concomitant medications (CM) domain (Figure 6.3 on page 206). This is intentional for illustration.

## Figure 6.3 Duplicates for CM Domain

### CM: Keys with Duplicates (no comparisons were made with previous data if CMRF|g = Non-Unique)

| Study Identifier | Unique Subject Identifier | Reported Name of Drug, Med, or Therapy | Start Date/Time of Medication | CM Review Flag | New Snapshot Frequency |
|---|---|---|---|---|---|
| NICSAH1 | 11008 | INSULINS | 1988-01-13 1719.00:00 | New | 2 |
| NICSAH1 | 121003 | PHENOBARBITAL | 1986-12-22 7121.00:00 | New | 2 |
| NICSAH1 | 122002 | PHENOBARBITAL | 1986-08-17 722.00:00 | New | 2 |
| NICSAH1 | 141063 | INSULINS | 1989-01-01 1003.30:00 | New | 2 |
| NICSAH1 | 141071 | MAGNESIUM HYDROXIDE | 1989-03-17 7118.30:00 | New | 2 |
| NICSAH1 | 142003 | GENTAMICIN | 1989-04-26 174.00:00 | New | 2 |
| NICSAH1 | 161001 | DEXAMETHASONE | 1986-04-21 7105.00:00 | New | 2 |
| NICSAH1 | 171006 | BENZODIAZEPINE | 1988-04-05 7113.30:00 | New | 2 |
| NICSAH1 | 171006 | HYDRALAZINE | 1986-04-09 7116.00:00 | New | 2 |
| NICSAH1 | 172001 | AMINODIPROPIC ACID | 1988-01-28 718.30:00 | New | 2 |
| NICSAH1 | 172001 | DEXAMETHASONE | 1986-02-08 7112.45:00 | New | 2 |
| NICSAH1 | 172003 | PHENOBARBITAL | 1988-07-20 703.00:00 | New | 2 |
| NICSAH1 | 191002 | MORPHINE | 1986-05-06 709.00:00 | New | 2 |
| NICSAH1 | 181004 | MEPERIDINE | 1988-06-09 7116.55:00 | New | 2 |
| NICSAH1 | 181004 | MEPERIDINE | 1986-06-09 723.40:00 | New | 2 |
| NICSAH1 | 181004 | MEPERIDINE | 1986-06-10 706.00:00 | New | 2 |
| NICSAH1 | 181004 | PHENOBARBITAL | 1988-06-09 7112.00:00 | New | 2 |
| NICSAH1 | 181004 | PHENOBARBITAL | 1986-06-09 7113.00:00 | New | 2 |
| NICSAH1 | 181004 | PHENOBARBITAL | 1988-06-09 7114.00:00 | New | 2 |
| NICSAH1 | 181005 | FUROSEMIDE | 1986-06-14 7115.00:00 | New | 2 |
| NICSAH1 | 181007 | CODEINE COMPOUND 1/2 | 1988-07-29 708.30:00 | New | 2 |
| NICSAH1 | 181009 | RANITIDINE | 1986-08-13 706.00:00 | New | 2 |
| NICSAH1 | 181009 | RANITIDINE | 1986-08-19 706.00:00 | New | 2 |
| NICSAH1 | 181012 | DEXAMETHASONE | 1986-08-29 706.00:00 | New | 2 |
| NICSAH1 | 181012 | DOPAMINE | 1988-08-26 7114.00:00 | New | 2 |
| NICSAH1 | 181012 | PHENOBARBITAL | 1988-08-29 708.00:00 | New | 2 |
| NICSAH1 | 181014 | DEXAMETHASONE | 1986-09-03 706.00:00 | New | 2 |
| NICSAH1 | 181014 | MULTIVITAMINS | 1988-09-09 7110.00:00 | New | 2 |
| NICSAH1 | 191015 | DEXAMETHASONE | 1986-10-23 706.00:00 | New | 2 |
| NICSAH1 | 181015 | MULTIVITAMINS | 1988-10-23 7109.00:00 | New | 2 |
| NICSAH1 | 181015 | MULTIVITAMINS | 1986-10-26 7109.00:00 | New | 2 |
| NICSAH1 | 181015 | PHENOBARBITAL | 1986-10-23 7112.00:00 | New | 2 |
| NICSAH1 | 181015 | PHENOBARBITAL | 1988-10-26 7110.00:00 | New | 2 |
| NICSAH1 | 191001 | PHENOBARBITAL | 1986-05-23 708.00:00 | New | 2 |
| NICSAH1 | 191001 | PHENOBARBITAL | 1986-05-23 708.00:00 | New | 2 |
| NICSAH1 | 191006 | LABETALOL HCL | 1989-05-17 7110.00:00 | New | 2 |

Below are some important points to consider in order to effectively use the snapshot comparison feature of JMP Clinical.

- 1 When the study is first registered within JMP Clinical using one of the Add Study reports, be sure to examine the Duplicates and Keys Report. Identify the keys for each domain and make sure any duplicates are kept to a minimum. Ideally, duplicates will not be present. Otherwise, the snapshot comparisons functionality will not be as useful as it ultimately could be. For example, if the vital signs (VS) domain was sorted only by xx.STUDYID and xx.USUBJID using the PROC SORT code above, all records for each subject would be considered duplications. These duplications would include the multiple tests present (such as heart rate, systolic, and diastolic blood pressures) as well as records belonging to different visits. This is hardly useful for our purposes.

- 2 Plan your keys considering the whole study. For example, if there are only two records in the VS domain, one each for two different subjects, xx.USUBJID alone would be sufficient to distinguish these two records. However, once additional data are collected, xx.USUBJID will likely become insufficient to serve as a key alone. Let the study design dictate appropriate choices for keys, and use the SDTM Implementation Guide for suggestions.

- 3 If there are numerous duplications after registering the study as described above, use Studies > Manage Studies > Remove Study to unregister the study from JMP Clinical. Re-register the study once more appropriate keys have been defined for the data sets by the programming team. If it takes a long time to register the study in JMP Clinical, this may be an indication that numerous duplications among records exist.

- 4 Choose the smallest number of variables possible to define the keys, and choose variables that are not likely to change values. If changes do occur for one or more variables that comprise the keys, there is currently no way to match these record(s) to previous versions of the record(s) to observe changes over time or any notes that were defined for these records. However, since all data set records have Unique Subject Identifier (xx.USUBJID) available as part of the keys, it is possible to view all notes at the subject level. More details for notes can be found in Section 6.4. Use the SDTM Implementation Guide for recommendations for keys.

- 5 Given item 4, I would suggest not using terms that rely on medical coding as keys (e.g., AE.AEDECOD based on MedDRA or CM.CMDECOD based on WHODRUG). There are two reasons for this. First, medical coding may not be immediately available. This provides an opportunity for a missing value of AE.AEDECOD to change to a non-missing coded term later on. Second, sometimes over the course of a study, coded terms may change based on new insights of the clinical team. I would recommend using verbatim terms such as AE.AETERM or CM.CMTRT. However, if the team is diligent in coding terms as they are added to the study, using coded variables xx.xxDECOD is probably okay in practice.

- 6 The xx.xxSEQ variable or the xx.STUDYID, xx.USUBJID and xx.xxSEQ set may be good keys to use since these values are unlikely to change. However, the xx.xxSEQ variable must be carefully maintained so that the number never changes for a particular record. For example, suppose a CM data set contains two records (Table 6.2 on page 208), and is updated through query with a new med that actually falls between the first two based on date (Table 6.3 on page 208). It is important that any new records are tacked at the end (and to continue the sequence of CM.CMSEQ). Alternatively, if a record is deleted as in Table 6.4 on page 208,
