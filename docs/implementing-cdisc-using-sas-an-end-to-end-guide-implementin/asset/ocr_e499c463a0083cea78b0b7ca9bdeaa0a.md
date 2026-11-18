```
idvar = idvarval;
   if last.idvarval;

run;

proc sort
   data = supp&domain;
   by usubjid &idvar;

proc sort
   data = &sourcelib..&domain
   out = _tmp;
   by usubjid &idvar;

data &outlib..&domain;
   merge _tmp supp&domain ; ⑤
   by usubjid &idvar;

run;

%mend domainx;
```

```
/*-----------------------------------*/
/**
 * if DOMAINS parameter specified, then loop through those
 * domains;
 * otherwise, dynamically identify the SUPPxx data sets and
 * go through them all;
*/
/*-----------------------------------*/
```

```
%let wrd=1;
%if &DOMAINS= %then %do ⑥
   %do %while(%scan(&domains,&wrd) ^= );
      %let domain = %scan(&domains,&wrd);
      %domainx(domain=&domain,suppqual=0);
      %let wrd = %eval(&wrd+1);
   %end;
%else
%do;
   ** find all of the SUPPxx datasets and loop through each one;
   ods output members=members;
   proc contents
      data = &sourcelib.._all_memtype=data nods ;
   run;

   data members;
      set members;

      if upcase(name)=: 'SUPP' and upcase(name) ^= 'SUPPQUAL' then
         do;
            rdomain = substr(name,5,2);
            put name= rdomain= ;
         end;
```