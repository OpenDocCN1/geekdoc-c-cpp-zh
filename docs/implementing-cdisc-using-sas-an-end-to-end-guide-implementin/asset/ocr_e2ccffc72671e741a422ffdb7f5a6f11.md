Fortunately, for implementers of ADaM, the BDS structure is similar to SDTM domains of the Findings class (although the BDS structure is by no means limited to findings). The conversion to ADaM in this simplified example therefore involves little more than keeping, dropping, renaming, and adding a few fields. No complicated transformations are needed. This is demonstrated in the following code. The primary fields being added are the BASE and CHG variables, which are needed for the efficacy analysis.

```
*---------------------------------------------------------------*;
* ADEF.sas creates the ADaM BDS-structured data set             *;
* for efficacy data (ADEF), saved to the ADaM libref.           *;
*---------------------------------------------------------------*;

***** CREATE EMPTY ADSL DATASET CALLED EMPTY_ADSL;
%let metadatafile=%path(data&adammetadata.xls);
%make_empty_dataset(metadatafile=&metadatafile,dataset=ADEF)

** derive AVAL, BASE, CHG, and PCHG;
%cfb(indata=sdtn.xp, outdata=adef, dayvar=xpdy, avalvar= xpstrsn); ①

proc sort
   data = adam.adsl
   (keep = usubjid siteid country age agegrl agegrln sex race randdt trt01p
   trt01pn itttfl)
   out = asl;
   by usubjid;

data adef;
   merge adef (in = inadef) asl (in = inasl);
   by usubjid ;

   if not (inasl and inadef) then
      put 'PROB' 'LEM: Missing subject?-- ' usubjid= inadef= inasl= ;

   rename trt01p   = trtp  ②
          trt01pn  = trtpn
          xptest   = param
          xptestcd = paramcd
          visit    = avisit
          visitnum = avisitn
          xporres  = avalc
   ;
   if inasl and inadef;
   %dtc2dt(xpdtc, refdt=randdt); ③

   retain crit1 "Pain improvement from baseline of at least 2
points";
   crit1fl = put((.z <= chg <= -2), _0nly.); ④

run;
```