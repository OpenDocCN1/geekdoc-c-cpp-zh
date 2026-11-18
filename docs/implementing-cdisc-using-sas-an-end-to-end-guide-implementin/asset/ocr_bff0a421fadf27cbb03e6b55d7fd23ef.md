```
** assign variable order and labels;
data adef;
   retain &ADEFKEEPSTRING;
   set EMPTY_ADEF adef;
run;
```

```
**** SORT ADEF ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADEF)
proc sort
   data=adef (keep = &ADEFKEEPSTRING)
   out=adam.adef;
   by &ADEFSORTSTRING;
run;
```

+   Here the %CFB macro used in ADSL is again used for the creation of ADEF. The difference now is that all visits from the resulting WORK.ADEF dataset are kept, as will the variables AVAL, BASE, CHG, and ABLFL (via the metadata, the %make_empty_dataset macro, and the &ADEFKEEPSTRING macro variable).

+   As mentioned, when converting an SDTM findings domain to the BDS, the structure is essentially the same, but many variable names change, and the crucial analysis variables such as AVAL and CHG derived by the %CFB macro have been added. Although using the RENAME statement can potentially apply incorrect labels and lengths to the new variables, the consequences are small because the next DATA step uses the EMPTY_ADEF dataset to assign proper labels and lengths.

+   Here the %DTC2DT macro is used to create both ADT and, by virtue of specifying a REFDt, the relative day.

+   The code here to define responders is similar to that used in ADSL. The primary difference is that here we are defining responders at the visit level, whereas in ADSL, we were defining study-wide responders (those who met the criteria at the primary timepoint or visit). The variable name, CRIT1FIL, is different as well, in order to make use of BDS naming conventions (we also could have used AVALCAT).

As shown in the previous section, the %CFB macro assigns pain scores from the SDTM data to AVAL and calculates parameter-invariant fields BASE and CHG (PCHG is also created but not used for this dataset). Parameter invariant means that the derivation does not change from one parameter to the next. In this simplified example, there is only one PARAM in ADEF. Generally speaking, it would be best to derive all parameter-invariant columns added to a BDS dataset, such as BASE or CHG, in one DATA step for all parameters at once. The advantage of doing this is that it ensures that the same algorithm was applied for all parameters and that the code for that algorithm is not repeated.