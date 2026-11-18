# Building the Special-Purpose DM and SUPPPDM Domains

The following SAS code builds the DM and SUPPPDM datasets from our source clinical trial data found in “Appendix A - Source Data Programs.” The following program assumes that the source datasets can be found under the libref source and that the permanent SAS formats can be found under the libref library.

```
*---------------------------------------------------------------*;
* DM.sas creates the SDTM DM and SUPPPDM datasets and saves them   *;
* as permanent SAS datasets to the target libref.                  *;
*-----------------------------------------------------------------*;
*******************************************************************;
***** CREATE EMPTY DM AND SUPPPDM DATASETS;                      1;
***** initialize the toolkit framework;
%cst_setStandardProperties(
  _cstStandard=CST-FRAMEWORK,
  _cstSubType=initialize);
* define _ctsGroot macro variable;
%cstutil_setctsgroot;
%cst_createTablesForDataStandard(
  _cstStandard=XYZ std CDISC-SDTM,
  _cstStandardVersion=3.1.2,
  _cstOutputLibrary=work
  );
*******************************************************************;
***** GET FIRST AND LAST DOSE DATE FOR RFSTDTC AND RFENDTC;      2;
proc sort
  data=source.dosing(keep=subject startdt enddt)
  out=dosing;
  by subject startdt;
run;
*******************************************************************;
***** FIRSTDOSE=FIRST DOSING AND LASTDOSE=LAST DOSING;
data dosing;
  set dosing;
  by subject;
  retain firstdose lastdose;
  if first.subject then
    do;
      firstdose = .;
      lastdose = .;
    end;
  firstdose = min(firstdose,startdt,enddt);
  lastdose = max(lastdose,startdt,enddt);
  if last.subject;
run;
```