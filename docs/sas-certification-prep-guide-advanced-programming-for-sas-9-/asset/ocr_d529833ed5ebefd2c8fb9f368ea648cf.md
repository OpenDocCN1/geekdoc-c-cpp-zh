# Using SYMPUT with a Literal

In the SYMPUT routine, you use a literal string for

+   - the first argument to specify an exact name for the name of the macro variable
+   - the second argument to specify the exact character value to assign to the macro variable.

To use a literal with the SYMPUT routine, you enclose the literal string in quotation marks.

```
CALL SYMPUT('macro-variable', 'text');
```

# Example

Remember the previous example, in which you wanted to conditionally assign a value to the macro variable foot based on values that are generated during DATA step execution. You can use the SYMPUT routine with literal strings as both arguments in order to accomplish this.

```
options symbolgen pagesize=30;
%let crsnum=3;
data revenue;
 set sasuser.all end=final;
 where course_number=&crsnum;
 total+1;
 if paid='Y' then paidup+1;
 if final then do;
 if paidup=total then do;
 call symput('foot','Some Fees Are Unpaid');
 end;
 else do;
 call symput('foot','All Students Have Paid');
 end;
 end;
 run;

proc print data=revenue;
 var student_name student_company paid;
 title "Payment Status for Course &crsnum";
 footnote "&foot";
 run;
```

This time, the value assigned to foot is either Some Fees Are Unpaid or All Students Have Paid, depending on the value of the DATA step variable Paidup, because the value is assigned during the execution of the DATA step. When you submit this code, you get the following output.