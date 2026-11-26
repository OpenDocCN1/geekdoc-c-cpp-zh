
You have already learned how to use the SYMPUT routine and the SYMGET function in a DATA step. Both the SYMPUT routine and the SYMGET function can be used in SCL programs. The syntax for each is exactly the same as it is in the DATA step.

Additionally, both the SYMPUT routine and the SYMGET function have numeric equivalents for use in SCL programs.

## The SYMPUTN Routine

The SYMPUTN routine enables you to create a macro variable during execution of an SCL program and to assign a numeric value to it.

General form, SYMPUTN routine:
CALL SYMPUTN('macro-variable', value);

where
macro-variable
is the name of a global macro variable enclosed in single quotation marks with no ampersand. Alternatively, it is the name of an SCL variable (not enclosed in quotation marks) whose value is the name of a global macro variable.

value
is the numeric value that is assigned to macro-variable, which can be a number or the name of a numeric SCL variable.

### Example

Suppose the SCL variable unitvar has a value of unit and the SCL variable unitnum has a numeric value of 200. To create a macro variable whose name is the value of unitvar (in this case, unit) and assign a value equal to the value of the SCL variable unitnum (in this case, 200) you submit the following statement within a SUBMIT block:

```
call symputn(unitvar, unitnum);
```

Similarly, to create a macro variable named unitvar and assign a numeric value of 500 to it, you submit the following statement within a SUBMIT block.

```
call symputn('unitvar', 500);
```

## The SYMGETN Function

The SYMGETN function enables you to obtain the numeric value of a macro variable during execution of an SCL program.

General form, SYMGETN function:

```
SCL-variable = SYMGETN(macro-variable);
```

where

SCL-variable is the name of a numeric SCL variable to which the value of macro-variable is assigned.

macro-variable is the name of a global macro variable enclosed in single quotation marks with no ampersand. Alternatively, it is the name of an SCL variable (not enclosed in quotation marks) whose value is the name of a global macro variable.

### Example

Suppose the SCL variable unitvar has a value of unit, the macro variable unit has a value of 200, and the macro variable unitvar has a value of 500. The first statement below creates an SCL variable named unitnum and assigns to it a value of 200. The second statement creates an SCL variable named unit and assigns it a value of 500.

```
unitnum=symgetn(unitvar);
unit=symgetn('unitvar');
```

Note: For more information about using macro variables in SCL, see the SAS documentation for the macro language.

## Summary

## Contents

This section contains the following topics.

- “Text Summary” on page 381
- “Syntax” on page 382
- “Sample Programs” on page 383
- “Points to Remember” on page 384

## Text Summary

### Creating a Macro Variable during DATA Step Execution

When you create or update a macro variable with the %LET statement, all macro processing takes place before the execution of the DATA step. The SYMPUT routine enables you to create or update macro variables during DATA step execution. Depending on how the arguments are coded, you can create either a single macro variable or multiple macro variables. You can use the SYMPUT routine with literal strings to create a macro variable and to assign either an exact name or an exact text value to it. You can use the SYMPUT routine with a DATA step variable to assign the value of that DATA step variable to a macro variable.

You can use the SYMPUTX routine to create or update a macro variable during DATA step execution, and to automatically strip leading and trailing blanks from the macro variable name and value. You can also use a DATA step expression as an argument to the SYMPUT routine in order to apply DATA step functions to a value before you assign that value to a macro variable. The PUT function is often useful in conjunction with the SYMPUT and SYMPUTX routines.

### Creating Multiple Macro Variables during DATA Step Execution

You can use the SYMPUT or SYMPUTX routine with two DATA step expressions to create a series of related macro variables within one DATA step.

### Referencing Macro Variables Indirectly

Sometimes, it is useful to use indirect references to macro variables. For example, you might want to use a macro variable to construct the name of another macro variable. You can reference a macro variable indirectly by preceding the macro variable name with two or more ampersands.

### Obtaining Macro Variable Values during DATA Step Execution

The SYMGET function is used by both the DATA step and the SQL procedure to obtain the value of a macro variable during execution. You can use the SYMGET function to assign a macro variable value to a DATA step variable.

### Creating Macro Variables during PROC SQL Step Execution

You can access the macro facility in a PROC SQL step by using the INTO clause in the SELECT statement. Various forms of the INTO clause enable you to create a series of macro variables, a varying number of macro variables, or a single macro variable that records a value that is created by concatenating the unique values of an SQL variable. You can use the NOPRINT option to prevent a PROC SQL step from creating output.

### Working with PROC SQL Views

When you submit a PROC SQL step, the PROC SQL program code is placed into the input stack, and word scanning is performed for macro triggers in the same process as in other SAS programs.

### Using Macro Variables in SCL Programs

SAS Component Language (SCL) also has routines and functions that assign values to macro variables and that obtain values from a macro symbol table. The SYMPUT routine and the SYMGET function can be used in an SCL program in the same way that they can be used in a DATA step program. Also, the SYMPUTN routine can be used to create macro variables and to assign numeric values to those variables during the execution of an SCL program. The SYMGETN function can be used to obtain the numeric value of a macro variable during the execution of an SCL program.

### Syntax

```
CALL SYMPUT(macro-variable,text);
PUT(source,format.)
CALL SYMPUT(expression1,expression2);
CALL SYMPUTN('macro-variable',value);
CALL SYMPUTX(macro-variable,text);
SYMGET(macro-variable)
SYMGETN(macro-variable)
PROC SQL NOPRINT;
SELECT column1<,column2,...>
INTO :macro-variable-1<,:macro-variable-2,...>
FROM table-1 | view-1
<WHEREexpression>
<other clauses>;
QUIT;

PROC SQL NOPRINT;
SELECT column1
INTO :macro-variable-1 - :macro-variable-n
FROM table-1 | view-1
<WHEREexpression>
<other clauses>;
QUIT;

PROC SQL NOPRINT;
SELECT column1
INTO :macro-variable-1
SEPARATED BY 'delimiter1'
FROM table-1 | view-1<WHEREexpression>
<other clauses>;
QUIT;
```

## Sample Programs

### Using CALL SYMPUT to Create Macro Variables

```
options symbolgen pagesize=30;
%let crsnum=3;
data revenue;
set sasuser.all end=final;
where course_number=&crsnum;
total+i;
if paid='Y' then paidup+1;
if paid then do;
if paidup=total then do;
call symput('footy','Some Fees Are Unpaid');
end;
else do;
call symput('footy','All Students Have Paid');
end;
end;
run;
proc print data=revenue;
var student_name student_company paid;
title "Payment Status for Course &crsnum";
footnote "&foot";
run;
```

### Referencing Macro Variables Indirectly

```
options symbolgen;
data _null_;
set sasuser.courses;
call symput(course_code, trim(course_title));
run;
```

```
*let crsid=005;
proc print data=sasuser.schedule noobs label;
where course_code="&crsid";
var location begin_date teacher;
title "Schedule for date teacher";
run;
```

```
*let crsid=002;
proc print data=sasuser.schedule noobs label;
where course_code="&crsid";
var location begin_date teacher;
title "Schedule for &crsid";
run;
```

### Using SYMGET to Obtain Macro Variable Values

```
data teachers;
set sasuser.register;
length teacher $ 20;
teacher=symget("'teacher'||left(course_number)");
run;
```

```
proc print data=teachers;
var student_name course_number teacher;
title "Teacher for Bach Registered Student";
run;
```

### Creating Macro Variables with the INTO Clause

```
proc sql noprint;
select course_code, location, begin_date format=mmddyy10.
into :crsid1-:crsid3,
:place1-:place3,
:date1-:date3
from sasuser.schedule
where year(begin_date)=2002
order by begin_date;
quit;
```

## Points to Remember

- The SYMPUT routine can be used to create or update macro variables during DATA step execution.

- The values of macro variables are always character values. In the DATA step, SYMPUT performs automatic numeric to character conversion on any numeric value that you attempt to assign to a macro variable.

- The SYMGET function can be used to obtain the value of a macro variable during the execution of a DATA step, a PROC SQL step, or an SCL program.
