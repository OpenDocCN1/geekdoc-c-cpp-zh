Table 11.16 SAS Log

19  %attend(start=01jul2001);
MPRINT(ATTEND):   options print;
MPRINT(ATTEND):   proc freq data=sasuser.all;
MPRINT(ATTEND):   where begin_date between '01JUL2001'd and '31DEC2001'd;
MPRINT(ATTEND):   table location / nocol;
MPRINT(ATTEND):   title "Enrollment from 01JUL2001 to 31DEC2001";
MPRINT(ATTEND):   title2 "for all Courses";
MPRINT(ATTEND):   run;

NOTE: There were 6 observations read from the data set SASUSER.SCHEDULE.
      WHERE Course Code in ('C001', 'C002', 'C003', 'C004', 'C005', 'C006') and
      (BeginDate>'01JUL2001'D and BeginDate<='31DEC2001'D);

NOTE: There were 207 observations read from the data set SASUSER.STUDENTS.
NOTE: There were 414 observations read from the data set SASUSER.REGISTER.
NOTE: There were 6 observations read from the data set SASUSER.COURSES.
NOTE: There were 162 observations read from the data set SASUSER.ALL.
      WHERE (begin_date>='01JUL2001'D and begin_date<='31DEC2001'D);

# Conditional Processing of Parts of Statements

The text that is processed as the result of conditional logic can be a small part of a SAS statement. This makes it possible to conditionally insert text into the middle of a statement.

# Example

Suppose you want to print a table of frequency counts from a SAS data set. You can generate either a one-way table or a two-way table, based on the value of a macro parameter. This example creates a one-way table if only the cols parameter is specified in the call. It creates a two-way table if the rows parameter is also specified.

```
%macro counts(cols=all,rows=dsn=dsyslast);
  title "Frequency Counts for %upcase(&dsn) data set";
  proc freq data=&dsn;
    tables
      %if rows ne  %then %rows *;
      &cols;
  run;
%mend counts;
```

Suppose you submit the following call, which specifies both cols and rows:

```
%counts(dsn=sasuser.all, col=paid, rows=course_number)
```

Part of the resulting output from this call is shown below. Notice that the macro has created a two-way table.