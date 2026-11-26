# General form, SYMPUTX routine:

```
CALL SYMPUTX(macro-variable, expression);
```

where

# macro-variable

is assigned the character value of expression, and any leading or trailing blanks are removed from both macro-variable and expression.

# macro-variable and expression

+   can each be specified as
+   * a literal, enclosed in quotation marks
+   * a DATA step variable
+   * a DATA step expression.

Note: If macro-variable already exists, the value of expression replaces the former value.

# Example

Remember the example where you created a report about students who are enrolled in a particular course. This time, suppose you want the title to contain the course name and the course number, as well as the date on which the course was held. Also, you want the footnote to list the current amount of unpaid fees for the course.

In this example, three macro variables are created. The macro variable crsname records the value of the DATA step variable Course_title. The macro variable date records the value of the DATA step variable Begin_date in MMDDYY10. format. Finally, the macro variable due uses the values of the DATA step variables paidup, total, and fee to record the current amount of unpaid fees in DOLLAR8. format. These macro variables are referenced later in the program in the title and footnote statements.

```
%let crsnum=3;
data revenue;
  set sasuser.all end=final;
  where course_number=crsnum;
  total+1;
  if paid='Y' then paidup+1;
  if final then do;
    call symputx('crsname', course_title);
    call symputx('date', put(begin_date,mmddyy10.));
    call symputx('due', put(fee*(total-paidup), dollar8.));
  end;
run;
proc print data=revenue;
  var student_name student_company paid;
  title "Fee Status for &crsname (&crsnum) Held &date";
  footnote "Note: &due in Unpaid Fees";
run;
```