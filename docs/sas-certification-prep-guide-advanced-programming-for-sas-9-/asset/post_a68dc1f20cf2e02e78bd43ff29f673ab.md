
SELECT statement. The Dictionary table, Dictionary.Columns, is specified in the FROM clause. The library name, Sasuser, and the column name, EmpID, are specified in the WHERE clause.

```
proc sql;
   select memname
   from dictionary.columns
   where libname='SASUSER'
     and name='EmpID';
```

Partial output is shown below.

| Member Name |
|---|
| ALLEMPS |
| CONTRIB |
| ECONTRIB |
| EMPDATA |
| EMPDATU |
| EMPDATU2 |
| FLIGHTATTENDANTS |
| FLIGHTSCHEDULE |
| MECHANICSLEVEL1 |
| MECHANICSLEVEL2 |

Remember that you can also access a Dictionary table by referring to the PROC SQL view of the table that is stored in the Sashelp library. In the following PROC PRINT step, the Sashelp view VColumn is specified in the DATA= option. The results of the PROC PRINT step are identical to the preceding output.

```
proc print data=sashelp.vcolumn;
   var memname;
   where libname='SASUSER' and name='EmpID';
run;
```

### CAUTION:

Note that column names in the WHERE clause must be specified in the same case that is used in the Dictionary table and must be enclosed in quotation marks.

### Note:

You can use Sashelp views in any SAS procedure or DATA step. However, Dictionary tables can only be read by using the SQL procedure.

## Additional Features

### Restricting the Number of Loops

The LOOPS= option restricts the number of iterations of the inner loop in PROC SQL. By setting a limit, you can prevent queries from consuming excessive resources.

For example, joining three large tables without meeting the join-matching conditions could create a huge internal table that would be inefficient to process. Use the LOOPS= option to prevent this from happening.

You can use the PROMPT | NOPROMPT option to modify the effect of the LOOPS= option so that you are prompted to stop or continue processing when the limit set by the LOOPS= option is reached.

Note: You can use the number of iterations that are reported in the SQLOOPS macro variable (after each PROC SQL statement is executed) to gauge an appropriate value for the LOOPS= option. For more information about the SQLOOPS macro variable, see the SAS documentation for the SQL procedure.

### Stopping Execution in PROC SQL after an Error

You already know that you can use the EXEC | NOEXEC option to specify whether a statement should be executed after its syntax is checked for accuracy. If the EXEC option is in effect, SAS checks the PROC SQL syntax for accuracy and, if no error is found, executes the SQL statement.

The ERRORSTOP | NOERRORSTOP option specifies whether PROC SQL stops executing if it encounters an error. This option is useful only when the EXEC option is in effect. The default is ERRORSTOP in batch or in a noninteractive session and NOERRORSTOP in an interactive SAS session.

ERRORSTOP instructs PROC SQL to stop executing the statements but to continue checking the syntax after it has encountered an error. ERRORSTOP has an effect only when SAS is running in batch or in noninteractive error mode.

NOERRORSTOP instructs PROC SQL to execute the statements and to continue checking the syntax after an error occurs. NOERRORSTOP is useful if you want a batch job to continue executing SQL procedure statements after an error is encountered.

### Summary

### Contents

This section contains the following topics.

- "Text Summary" on page 294
- "Syntax" on page 295
- "Sample Programs" on page 295
- "Points to Remember" on page 296

## Text Summary

### Specifying SQL Options

The SQL procedure offers a variety of options that affect processing. Some options control execution. For example, you can limit the number of rows read or written during a query or limit the number of internal loops PROC SQL performs. Other options control output. For example, you can flow character columns, number your rows, or double-space output. Options are also available for testing and evaluating performance. Options are specified in the PROC SQL statement.

### Restricting Row Processing

The OUTOBS= option restricts the number of rows that PROC SQL displays or writes to a table. The INOBS= option restricts the number of rows that PROC SQL takes as input from any single source. The INOBS= option is similar to the SAS system option OBS= and is useful for debugging queries on large tables.

### Controlling Output

The NUMBER | NONUMBER option specifies whether the SELECT statement should include a column named ROW, which is the row number of the data as it is retrieved. NONUMBER is the default. The option is similar to the NOOBS option in the PRINT procedure.

In some cases, double-spacing your output can make it easier to read. The DOUBLE | NODOUBLE option specifies whether PROC SQL output is double-spaced in the listing output. The default is NODOUBLE.

The FLOW | NOFLOW | FLOW=n | FLOW=n m option controls the appearance of wide character columns in the listing output. The FLOW option causes text to be flowed in its column instead of wrapping the entire row. Specifying n sets the width of the flowed column. Specifying n and m floats the width of the column between limits to achieve a balanced layout.

### Testing and Evaluating Performance

The STIMER | NOSTIMER option specifies whether PROC SQL writes timing information for each statement to the SAS log, in addition to writing a cumulative value for the entire procedure. NOSTIMER is the default. In order to use the STIMER option in PROC SQL, the SAS system option STIMER (the default) must also be in effect.

### Resetting Options

After you specify an option, it remains in effect until you change it or you re-invoke PROC SQL. You can use the RESET statement to add, drop, or change PROC SQL options without re-invoking the SQL procedure.

### Using Dictionary Tables

SAS session metadata is stored in Dictionary tables, which are special, read-only SAS tables that contain information about SAS libraries, SAS macros, and external files that are available in the current SAS session. A Dictionary table also contains the settings for SAS system options and SAS titles and footnotes that are currently in effect.

Accessing a Dictionary table causes PROC SQL to determine the current state of the SAS session and return the information that you want. Dictionary tables can be accessed by running a PROC SQL query against the table, using the Dictionary libref. You can also access a Dictionary table by referring to the PROC SQL view of the table that is stored in the Sashelp library.

To see how each Dictionary table is defined, submit a DESCRIBE TABLE statement. After you know how a table is defined, you can use its column names in a subsetting WHERE clause in order to retrieve specific information. To display information about the files in a specific library, specify the column names in a SELECT statement and the dictionary table name in the FROM clause. You can also use Dictionary tables to determine more specific information such as which tables in a SAS library contain a specific column.

### Additional Features

The LOOPS= option restricts the number of iterations of the inner loop in PROC SQL. By setting a limit, you can prevent queries from consuming excessive resources.

The ERRORSTOP | NOERRORSTOP option specifies whether PROC SQL stops executing if it encounters an error.

### Syntax

```
PROC SQL <option(s)>;
DESCRIBE TABLE table-name <, ...table-name>;
SELECT column-name | <..., column-n>
FROM table-j | view-j <, ...table-n | view-n>
<WHERE expression>;
RESET <option(s)>;
QUIT;
```

### Sample Programs

### Querying a Table Using PROC SQL Options

```
proc sql outobs=5;
select flightnumber, destination
from sasuser.internationalflights;
reset number;
select flightnumber, destination
from sasuser.internationalflights
where boarded gt 200;
quit;
```

### Describing and Querying a Dictionary Table

```
proc sql;
describe table dictionary.columns;
select memname
from dictionary.columns
where libname='SASUSER'
and name='EmpID';
quit;
```

## Points to Remember

- After you specify an option, it remains in effect until you change it or you re-invoke PROC SQL.
- The DOUBLE | NODOUBLE and the FLOW | NOFLOW | FLOW=n | FLOW=n m options do not affect the appearance of HTML, PDF, or RTF output that is created with the Output Delivery System.
- If you query a Dictionary table about the files in a specific library, the library name used in the WHERE clause must be specified in uppercase letters because that is how it is stored in SAS. Column names used in the WHERE clause must be specified in the same case as they appear in the Dictionary table.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

- 1. PROC SQL options are specified in
  - a. the PROC SQL statement.
  - b. an OPTIONS statement.
  - c. a SELECT statement.
  - d. the OPTIONS procedure.

- 2. Which of the following SQL options restricts the number of rows that PROC SQL takes as input from any single source?
  - a. OUTOBS=
  - b. INOBS=
  - c. OBS=
  - d. none of the above

- 3. Which PROC SQL step creates the output shown below?

| EmpID | JobCode | LastName | FirstName |
|---|---|---|---|
| 1124 | FA1 | FIELDS | DIANA |
| 1422 | FA1 | FLETCHER | MARIE |
| 1094 | FA1 | GOMEZ | ALAN |
| 1113 | FA1 | JONES | LESLIE |
| 1103 | FA1 | MCDANIEL | RONDA |
| 1970 | FA1 | PARKER | ANNE |
| 1132 | FA1 | PEARCE | CAROL |
| 1116 | FA1 | RICHARDS | CASEY |
| 1414 | FA1 | SANDERSON | NATHAN |
| 1425 | FA1 | UNDERWOOD | JENNY |
| 1130 | FA1 | WOOD | DEBORAH |
