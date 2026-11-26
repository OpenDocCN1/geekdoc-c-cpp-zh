```
title "Contents of the Data Set &syslast";
contents data=&dsname;
run;
quit;
```

| Data Set Name | WORK.THISYEAR | Observations | 0 |
| Member Type | DATA | Variables | 5 |
| Engine | V9 | Indexes | 0 |
| Created | Wednesday, April 20, 2011 11:32:11 AM | Observation Length | 48 |
| Last Modified | Wednesday, April 20, 2011 11:32:11 AM | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | NO |
| Label | | | |
| Data Representation | WINDOWS_32 | | |
| Encoding | wlatin1 Western (Windows) | | |

# The %QSCAN Function

If the argument contains a special character, a mnemonic operator, or a macro trigger, you will need to use the %QSCAN function. %QSCAN has the same syntax as the %SCAN function, and it works the same as %SCAN except that it also masks mnemonic operators and special characters (including macro triggers) in the function result.

# Example

These statements show the results produced by %SCAN and %QSCAN:

```
%let a=one;
%let b=two;
%let c=%nrstr(&a*b);
```

```
*put C: &c;
%put With SCAN: %scan(&c,1,*);
%put With QSCAN: %qscan(&c,1,*);
```

Executing these statements produces the following messages in the SAS log.