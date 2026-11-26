# Example

Suppose you want to print a report on all courses that have been taught since the start of the current month. You can use the %SUBSTR function and the SYSDATE9 macro variable to determine the month and year. To start, we need to create an updated class schedule based on the data in sasuser.schedule, which is too old for this example:

```
* Update the class schedule based on previous ;
data update_schedule;
  set sasuser.schedule;
  begin_date + 3652;
run;
```

Next, we select observations from the updated schedule that are within the current month:

```
* Print a list of courses that started this month;
proc print data=update_schedule;
  where begin_date between
    "%Qsubstr(%sysdate9,3)"d and
    "sysdate9"d;
  title "All Courses Held So Far This Month";
  title2 "(as of &sysdate9)";
run;
```

| Obs | Course_Number | Course_Code | Location | Begin_Date | Teacher |
|---|---|---|---|---|---|
| 6 | 6 | C006 | Boston | 02APR2011 | Berthan, Ms. Judy |

# The %QSUBSTR Function

If the argument contains a special character, a mnemonic operator, or a macro trigger, you will need to use the %QSUBSTR function. %QSUBSTR has the same syntax as the %SUBSTR function, and it works the same as %SUBSTR except that it also masks mnemonic operators and special characters (including macro triggers) in the function result.

# Example

These statements show the results produced by %SUBSTR and %QSUBSTR:

```
%let a=one;
%let b=two;
%let c=%nrstr(&a &b);

%put C: &c;
%put With SUBSTR: %substr(&c,1,2) ;
%put With QSUBSTR: %qsubstr(&c,1,2) ;
```