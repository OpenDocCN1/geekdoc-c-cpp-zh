
```
proc sort
data=xp(keep = &XPKEEPSTRING)
out=target.xp;
by &XPSORTSTRING;
run;
```

When the XP.sas program has been run, the XP SDTM domain dataset is saved to the target libref.

- 1. The first step in this program creates the empty SDTM XP dataset called EMPTY_XP based on the domain metadata spreadsheet. That is then set with the source pain dataset and variable population begins.
- 2. Because there is only one measurement of Pain Score in this data, XPTTEST and XPTTESTCD can have simple assignment statements here.
- 3. This section of the DATA step transposes the data so that there is one record output per visit.
- 4. At this point, the XP file is mostly built. Now we want to create the XPDY variable. To create XPDY, we must compare the variables RFSTDTC and XPDTC. The DM and draft XP datasets are merged, and the %make_sdm_dy macro is called to define XPDY.
- 5. XPSEQ is created at this point.
- 6. The XP program ends with getting the prescribed sort order from the %make_sort_order macro and saving the final XP dataset. The final dataset is sorted and contains only the SDTM variables that we want.

## Building the AE Events Domain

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
  asetrm = left(asetxt);
  aedcod = left(prefarm);
  aebodsys = left(bodsys);
  aesev = put(aesev,asev_adverse_asev.);
  aeser = put(aescn,aescn_adverse_aeser.);
  aerel = put(aerel,aerel_adverse_aerel.);
  aeser = put(serious,$ny_yesno_serious.);
  aestdtc = put(aestart,yymmdd10.);
  aeendtc = put(aend,yymmdd10.);
run;
```

```
proc sort
data=ae;
by usubjid;
run;
```

```
**** CREATE SDTM STUDYDAY VARIABLES;
data ae;
merge ae (in=inae) target.dm(keep=usubjid rfstdtc)
by usubjid;
if inae;
%make_sdtm_dy(date=aestdtc);
%make_sdtm_dy(date=aeendtc);
run;
```

```
**** CREATE SEQ VARIABLE;
proc sort
data=ae;
by studyid usubjid aedcod aestdtc aeendtc;
run;
```

```
data ae;
retain aseq &keepstring;
set ae(drop=aseq);
by studyid usubjid aedcod aestdtc aeendtc;
if not (first.aedcod and last.aeendtc) then
put "WARN" "ING: key variables do not define a unique"
" record." usubjid=;
retain aseq;
if first.usubjid then
aseq = 1;
else
aseq = aseq + 1;
label aseq = "Sequence Number";
run;
```

```
**** SORT AE ACCORDING TO METADATA AND SAVE PERMANENT DATASET; 
%make_sort_order (metadatafile=TOC_METADATA.xlsx, dataset=AE)
proc sort
   data=ae(keep = &AEKEEPSTRING)
   out=target.ae;
   by &AESORTSTRING;
run;
```

When the AE.sas program has been run, the AE SDTM domain dataset is saved to the target libref.

- The first step in this program creates the empty SDTM AE dataset called EMPTY_AE based on the domain metadata spreadsheet.
- Note here that these are SAS formats that are created by the make_codelist_formats.sas program and that hold the controlled terminology for AESEV, AEACN, AEREL, and AESER. Because AESEV and AEREL were variables that existed already in the source adverse dataset, they had to be renamed in the SET statement.
- The %make_sdtm_dy macro is called twice here to create AESTDY and AEENDY.
- The sequence variable AAESEQ is created in a fashion similar to what was done for previous domains.
- The program calls %make_sort_order here and saves the permanent domain dataset as was done before.

## Building the EX Exposure Interventions Domain

The following SAS code builds the EX exposure domain dataset from our source clinical trial data found in “Appendix A – Source Data Programs.” The following program assumes that the source datasets can be found under the libref source and that the permanent SAS formats can be found under the libref library.

```
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *;
* EX.sas creates the SDTM EX dataset and saves it
* as a permanent SAS datasets to the target libref.
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *;

**** CREATE EMPTY EX DATASET CALLED EMPTY_EX;
%make_empty_dataset (metadatafile=VARIABLE_METADATA.xlsx, dataset=EX)

**** DERIVE THE MAJORITY OF SDTM EX VARIABLES;
options missing = ' ';
data ex;
   set EMPTY_EX
       source.dosing;
   studyid = 'XYZ123';
   domain = 'EX';
   usubjid = left(uniqueid);
   exdose = dailydose;
   exstdos = dailydose;
   exdosu = "mg";
   exdosef = "TABLET, COATED";
   *make_dtc_date(date=exstdtc, year=startyy, month=startmm,
   day=startdd)
   *make_dtc_date(date=exendtc, year=endyy, month=endmm,
   day=enddd)
run;
```

```
proc sort
data=ex;
by usubjid;
run;
```

```
**** CREATE SDTM STUDYDAY VARIABLES AND INSERT EXTRT;
data ex;
merge ex(in=inex) target.dm(keep=usubjid rfstdtc arm);
by usubjid;
if inex;
*make_sdtm_dy(date=exstdtc);
*make_sdtm_dy(date=exendtc);
**** in this simplistic case all subjects received the
**** treatment they were randomized to;
extrt = arm;
run;
```

```
**** CREATE SEQ VARIABLE;
proc sort
data=ex;
by studyid usubjid extrt exstdtc;
run;
data ex;
retain exseq &EXKEEPSTRING;
set ex(drop=exseq);
by studyid usubjid extrt exstdtc;
if not (first.exstdtc and last.exstdtc) then
put "WARN" "ING: key variables do not define an unique"
" record. " usubjid=;
retain exseq;
if first.usubjid then
exseq = 1;
else
exseq = exseq + 1;
label exseq = "Sequence Number";
run;
```

```
**** SORT EX ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=EX)
proc sort
data=ex(keep = &EXKEEPSTRING)
out=target.ex;
by &EXSORTSTRING;
run;
```

When the EX.sas program has been run, the EX SDTM domain dataset is saved to the target libref. Similar methods that were seen in previous domains were used here to create the EX domain.

- 1. To keep things a bit simple and clean, our data sources have been complete dates so far. At this point, we use the %make_dtc_date SAS macro that creates EXSTDTC and EXENDTC from partial dates. If you look at the patient where USUBJID="UNI712" for their first record, the patient has only a start year, so EXSTDTC="2010" and EXSTDY is missing. For their second record, the patient has both a year and month present for the dosing stop date, so EXENDTC="2010-12" and EXENDY is missing.
- 2. The way that EXTRT is derived here is perhaps overly simplistic. EXTRT should contain the name of the actual treatment that the subject received. Here we assume that the subject received what they were randomized to, which is present in the DM ARM variable.

## Building Trial Design Model (TDM) Domains

The following SAS code builds the TA, TE, TI, TS, and TV datasets. These TDM domains consist entirely of trial metadata and contain no actual patient data. Because this is the case, you will not typically find this data in your underlying clinical data management systems. For this chapter, this metadata was entered manually into an Excel file called trialdesign.xlsx. Until clinical trial data systems mature significantly, you might find that you have to create this study metadata manually as well. See Chapter 12 for a discussion of the related Protocol Representation Model. There are two other TDM datasets that are based on the subject clinical data called SE and SV, but those are not presented here.

> * TDM.sas creates the SDTM TA, TE, TI, TS, and TV datasets and
> * saves them as a permanent SAS datasets to the target libref...

```
**** CREATE EMPTY TA DATASET CALLED EMPTY_TA;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=TA)
```
