This also allows you to begin table programming without needing to know the actual treatment results.

+   As was done with the SDTM conversion programs, the %MAKE_SORT_ORDER macro is used to properly sort the data. The &ADSLKEEPSTRNG macro variable, which was created by the %MAKE_EMPTY_DATASET macro, is used to keep only those variables in the metadata.

The following code shows the %CFB macro. As stated, this macro is also used for the efficacy analysis dataset and is discussed more in the next section. Its primary purpose is to calculate changes from baseline (variable CHG). By doing so, it also creates common analysis variables AVAL and PCHG (percent change from baseline), the baseline value (BASE), and a flag for the baseline record (ABLFL). For ADSL, the CHG variable is needed to derive the responder flag (RESPFL). In the next section, we will see it used for an analysis dataset with a different ADaM structure.

```
* Change From Baseline ;
* Macro for deriving ABLFL, BASE, CHG, and PCHG for a BDS
* formatted ADaM data set;
* Assumes baseline is the last non-missing value on or before
* study day 1 and that the INDDTM is an SDTM data set with
* variables USUBJID and VISITNUM
*
%macro cfb(indata= ,outdata= ,avalvar= ,dayvar= ,keepvars= );

proc sort
data = &indata
out = &outdata (rename = (&avalvar = aval));
by usubjid visitnum;
run;

* Baseline is defined as the last non-missing value prior to study
* day 1 first dose;
* (note: values on Day 1 are assumed to occur before the first dose);
data basel (keep = usubjid visitnum base2 (keep = usubjid base));
set &outdata;
where &dayvar<=1 and aval > .z;
by usubjid visitnum;

rename aval = base;
if last.usubjid;

run;

* Do one merge to identify the baseline record;
data &outdata;
merge &outdata basel (in = inbase);
by usubjid visitnum;
```