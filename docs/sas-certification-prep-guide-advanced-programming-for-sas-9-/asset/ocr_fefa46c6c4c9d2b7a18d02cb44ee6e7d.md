```
proc sort data=sasuser.payrollmaster
   (keep=empid jobcode)
   out=payroll;
   by empid;
run;

proc sort data=sasuser.staffmaster
   (keep=empid state firstname lastname)
   out=staff;
   by empid;
run;

data st_cat (keep=state jobcategory);
   merge crew (in=c)
         staff
         payroll;
   by empid;
   if c;
   jobcategory=substr(jobcode,1,2);
run;

/* Find the supervisor IDs. */

proc sort
   data=st_cat;
   by jobcategory state;
run;

proc sort data=sasuser.supervisors
   out=superv;
   by jobcategory state;
run;

data super (keep=empid);
   merge st_cat (in=s)
         superv;
   by jobcategory state;
   if s;
run;

/* Find the names of the supervisors. */

proc sort data=super;
   by empid;
run;

data names(drop=empid);
   merge super (in=super)
         staff (keep=empid firstname lastname);
   by empid;
   if super;
run;

proc print data=names noobs uniform;
run;
```