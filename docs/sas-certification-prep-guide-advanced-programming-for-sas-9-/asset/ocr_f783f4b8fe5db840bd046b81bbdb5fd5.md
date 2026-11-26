+   - a maximum of 32,767 characters can be assigned to the receiving macro variable.
+   - any leading or trailing blanks that are part of the DATA step variable's value are stored in the macro variable.
+   - values of numeric variables are automatically converted to character values, using the BEST12. format.

**CAUTION:**
If you enclose the DATA step variable name in quotation marks, SAS interprets the name as a literal value rather than a variable name, and the DATA step variable's value is not resolved.

# Example

Once again, suppose you want to create a report about students who are enrolled in a particular course. This time, suppose you want to add a title that contains the course title and the course number, and you want to include a footnote that summarizes how many students have paid their fees.

In this example, a DATA step variable named paidup records the number of students that have paid, and a DATA step variable named total records the total number of students who are registered for the class. Macro variables are created to record the values of paidup, the value of total, and the value of Course_title. These macro variables are referenced later in the program.

```
%let crsnum=3;
data revenue;
  set sasuser.all end=final;
  where course_number=&crsnum;
  total+1;
  if paid='Y' then paidup+1;
  if final then do;
    call symput('numpaid',paidup);
    call symput('numstu',total);
    call symput('crsname',course_title);
  end;
run;
proc print data=revenue noobs;
  var student_name student_company paid;
  title "Fee Status for &crsnum (&crsnum)";
  footnote "Note: &numpaid Paid out of &numstu Students";
run;
```

This time the footnote shows the correct information for how many students have paid.