```
```sas
proc sort
    data = adam.adsl
    (keep = studyid usubjid siteid country age agegrl agegrln sex race
    randdt trt01p trt01pn iftfl trtedt)
    out = adtte
    by usubjid;
```
```

```
```sas
proc sort
    data = adam.adef
    (keep = usubjid paramcd chg adt visitnum xpseq)
    out = adef;
    where paramcd='XPPAIN' and visitnum>0 and (chg<0 or chg>0);
    by usubjid adt;
```
```

```
```sas
data adef;
    set adef;
    by usubjid adt;

    drop paramcd visitnum;
    if first.usubjid; ①
```
```

```
```sas
run;
proc sort
    data = adam.adae
    (keep = usubjid CQ01NAM astdt trtemfl aeseq)
    out = aadae;
    where CQ01NAM ne '' and trtemfl='Y';
    by usubjid astdt;
run;
```
```

```
```sas
** keep only the first occurence of a pain event;
data aade;
    set aade;
    by usubjid aesdt;

    if first.usubjid; ②
```
```

```
```sas
run;
data adtte;
    merge adtte (in = indatte rename=(randdt=startdt()))
        adef   (in = inadef)
        aadae  (in = inadae)
        ;
    by subjid ;

    retain param "Time to First Pain Relief (Days)" paramcd
        "TTPNRFLF";
        rename trt01p  = trtp
            trt01pn  = trtpn
        ;
```
```