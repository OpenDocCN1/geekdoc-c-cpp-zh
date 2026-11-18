```
proc sort
data=xp(keep = &XPKEEPSTRING)
out=target.xp;
by &XPSORTSTRING;
run;
```

When the XP.sas program has been run, the XP SDTM domain dataset is saved to the target libref.

+   1. The first step in this program creates the empty SDTM XP dataset called EMPTY_XP based on the domain metadata spreadsheet. That is then set with the source pain dataset and variable population begins.
+   2. Because there is only one measurement of Pain Score in this data, XPTTEST and XPTTESTCD can have simple assignment statements here.
+   3. This section of the DATA step transposes the data so that there is one record output per visit.
+   4. At this point, the XP file is mostly built. Now we want to create the XPDY variable. To create XPDY, we must compare the variables RFSTDTC and XPDTC. The DM and draft XP datasets are merged, and the %make_sdm_dy macro is called to define XPDY.
+   5. XPSEQ is created at this point.
+   6. The XP program ends with getting the prescribed sort order from the %make_sort_order macro and saving the final XP dataset. The final dataset is sorted and contains only the SDTM variables that we want.

# Building the AE Events Domain

The following SAS code builds the AE adverse events domain dataset from our source clinical trial data found in "Appendix A - Source Data Programs." The following program assumes that the source datasets can be found under the libref source and that the permanent SAS formats can be found under the libref library.

```
*---------------------------------------------------------------*;
* AE.sas creates the SDTM AE dataset and saves it               *;
* as permanent SAS datasets to the target libref.               *;
*---------------------------------------------------------------*;

**** CREATE EMPTY DM DATASET CALLED EMPTY_AE;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=AE)

**** DERIVE THE MAJORITY OF SDTM AE VARIABLES;
options missing = ' ';
data ae;
  set EMPTY_AE;
  source.adverse (rename=(aerel =_aerel aesev =_aesev));

  studyid = 'XYZ123';
  domain = 'AE';
  usubjid = left(uniqueid);
```