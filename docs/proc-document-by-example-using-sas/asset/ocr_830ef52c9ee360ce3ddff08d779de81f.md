# The OBPAGE Statement

The outermost element of the context diagram that you can control with the DOCUMENT procedure is the location of page breaks. This can be very important, particularly for PDF files if you don't want to have a separate page for each table, especially if the tables are small. Program 7.5 demonstrates deleting page breaks, but before that must come the definition of OBPAGE statement syntax.

Every output object can have two page breaks associated with it, a beforepagebreak and an afterpagebreak. You can see the locations of the page breaks without doing a replay. The LIST statement includes this information if you use the DETAILS option, as noted after Program 7.1. You can also delete page breaks with the OBPAGE statement.

# Syntax of the OBPAGE Statement

```
OBPAGE output-object </AFTER> <DELETE>;
```

The AFTER option directs the OBPAGE statement to use the page break after the object, and DELETE deletes the page breaks. The LIST statement with the DETAILS option can show you all of the page breaks in a document. The DELETE option deletes either the before-page break or the after-page break, but not both.

As promised, Program 7.5 demonstrates how to remove the page breaks. The statements from the TABULATE procedure do not necessarily represent the best way to present this data; they are there to demonstrate managing page breaks. In the next chapter, you will see how to take these three tables and combine them into a single table.

# Program 7.5: Removing Page Breaks

```
ods document name=mylib.tabulate_test(write);
proc tabulate data=sashelp.class;
var weight height age;
table weight*mean,
      height*mean,
      age*mean;
run;
ods document close;
ods pdf file="program7_5.pdf";
proc document name=mylib.tabulate_test;
dir tabulate/report;
list / details; ①
obpag table//2 / delete; ②
obpag table//3 / delete;
setlabel table1 'Height Mean'; ③
setlabel table2 'Age Mean';
setlabel table3 'Weight Mean';
replay;
run;
quit;
ods pdf close;
```

The far right column in the LIST statement ① output shows that each table has page breaks before them, as seen in Output 7.5a. The OBPAGE statements ② delete the page breaks. Output 7.5b shows that the small tables are all on the same page. As an added measure, ③ the labels were changed to make them more descriptive.