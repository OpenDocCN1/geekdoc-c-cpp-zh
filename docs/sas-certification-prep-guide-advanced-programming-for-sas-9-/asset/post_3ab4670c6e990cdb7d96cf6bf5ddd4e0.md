
%MACRO macro-name(keyword-1=<value-1>
<...,keyword-n=<value-n>>);
text
%MEND <macro-name>;
%MACRO macro-name(parameter-1=...,parameter-n=>,
keyword-1=<value-1><...,keyword-n=<value-n>>);
text
%MEND <macro-name>;
%GLOBAL macro-variable-1 <...,macro-variable-n>;
%LOCAL macro-variable-1 <...,macro-variable-n>;
%IF expression %THEN text;
%ELSE %IF text;
%IF expression %THEN %DO;
text and/or macro language statements
%END;
%ELSE %DO;
text and/or macro language statements
%END;
%DO index-variable=start %TO stop %BY increment;
text
%END;
%EVAL(arithmetic or logical expression)
%SYSEVALF(expression<, conversion-type>)

## Sample Programs

## Defining a Basic Macro

```
%macro prtlst;
    proc print data=&syslast (obs=5);
    title "Listing of &syslast data set";
    run;
%mend;
```

## Defining a Macro with Positional Parameters

```
%macro printdsn (dsn,var);
    proc print data=&dsn
    var &var;
    title "Listing of &upcase (&dsn) data set";
    run;
%mend;
```

## Defining a Macro with Keyword Parameters

```
%macro printdsn (dsn=sasuser.course,
    vars=course_code
    course_title days);
    proc print data=&dsn;
    var &vars;
    title "Listing of &upcase (&dsn) data set";
run;
%mend;
```

## Defining a Macro with Mixed Parameters

```
%macro printdsn(dsn, vars=course_title course_code days);
proc print data=&dsn;
   var &vars;
   title "Listing of %upcase(&dsn) data set";
run;
%mend;
```

## Using the %IF-%THEN Statement

```
%macro choice(status);
data fees;
   set sasuser.all;
   if &status=PAID then do;
      where paid='Y';
      keep student_name course_code begin_date totalfee;
   end;
   else do;
      where paid='N';
      keep student_name course_code
         begin_date totalfee latechg;
      latechg=fee*1.10;
   end;
   /* add local surcharge */
   if location='Boston' then totalfee=fee*1.06;
   else if location='Seattle' then totalfee=fee*1.025;
   else if location='Dallas' then totalfee=fee*1.05;
run;
%mend choice;
```

## Using the Iterative %DO Statement

```
%macro hex(start=1,stop=10,incr=1);
%local i;
   data _null_;
   %do i=&start %to &stop %by &incr;
      value=&i;
      put "Hexadecimal form of &i is " value hex6.;
   end;
run;
%mend;
options mprint mlogic symbolgen;
%hex(start=20,stop=30,incr=2)
```

## Points to Remember

- Macro programs are defined by using a %MACRO statement and a %MEND statement.
- Macros are executed and called by typing a % before the name of the macro.
- The MPRINT, MLOGIC, and SYMBOLGEN system options can be useful for developing and debugging macro programs.
- Parameters can make your macro programs more flexible by creating local macro variables whose values can be updated by the macro call.
- You can use the %IF-%THEN statement to conditionally process whole SAS steps, SAS statements, or parts of statements.
- You can use the iterative %DO statement to create macro loops that can process repetitive tasks.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

1. Which of the following is false?

- a. A %MACRO statement must always be paired with a %MEND statement.
- b. A macro definition can include macro variable references, but it cannot include SAS language statements.
- c. Only macro language statements are checked for syntax errors when the macro is compiled.
- d. Compiled macros are stored in a temporary SAS catalog by default.

2. Which of the following examples correctly defines a macro named Print that implements parameters named vars and total?

- a. %macro print(vars, total);
   proc print data=classes;
      var vars;
      sum total;
   run;
   %mend print;
- b. %macro print('vars', 'total');
   proc print data=classes;
      var &vars;
      sum &total;
   run;
   %mend print;
- c. %macro print(vars, total);
   proc print data=classes;
      var &vars;
      sum &total;
   run;
   %mend print;
- d. %macro print(vars, total);
   proc print data=classes;
      var &vars;
      sum &total;
   run;
   %mend print;

3. Which of the following correctly references the macro named Printdm as shown here:

```
%macro printdm(dsn,vars);
if &vars= then %do;
proc print data=&dsn;
title "Full Listing of %upcase(&dsn) data set";
run;
%end;
else %do;
proc print data=&dsn;
var &vars;
title "Listing of %upcase(&dsn) data set";
run;
%end;
%mend;
```

- a. %printdm(sasuser.courses, course_title days);
- b. %printdm(dsn=sasuser.courses, vars=course_title days)
- c. %printdm(sasuser.courses, course_title days)
- d. %printdm(sasuser.courses, course_title, days)

4. If you use a mixed parameter list in your macro program definition, which of the following is false?

- a. You must list positional parameters before any keyword parameters.
- b. Values for both positional and keyword parameters are stored in a local symbol table.
- c. Default values for keyword parameters are the values that are assigned in the macro definition, whereas positional parameters have a default value of null.
- d. You can assign a null value to a keyword parameter in a call to the macro by omitting the parameter from the call.

5. Which of the following is false?

- a. A macro program is compiled when you submit the macro definition.
- b. A macro program is executed when you call it (%macro-name).
- c. A macro program is stored in a SAS catalog entry only after it is executed.
- d. A macro program is available for execution throughout the SAS session in which it is compiled.

6. When you use an %IF-%THEN statement in your macro program,

- a. you must place %DO and %END statements around code that describes the conditional action, if that code contains multiple statements.
- b. the %ELSE statement is optional.
- c. you cannot refer to DATA step variables in the logical expression of the %IF statement.
- d. all of the above.

7. Which of the following can be placed onto the input stack?

- a. only whole steps.
- b. only whole steps or whole statements.
- c. only whole statements or pieces of text within a statement.
- d. whole steps, whole statements, or pieces of text within statements.

8. Which of the following will create a macro variable named class in a local symbol table?

```
a. data _null_;
set sasuser.courses;
let class=course_title;
run;
```

```
b. data _null_;
set sasuser.courses;
call symput('class', course_title);
run;
```

```
c. %macro sample(dsn);
%local class;
let class=course_title;
data _null_;
set dsn;
run;
%mend;
```

```
d. %global class;
%macro sample(dsn);
let class=course_title;
data _null_;
set dsn;
set &dsn;
run;
%mend;
```

9. Which of the following examples correctly defines the macro program Hex?

```
a. %macro hex(start=1, stop=10, incr=1);
local i;
data _null_;
do i=&start to &stop by &incr;
value=i;
put "Hexadecimal form of &i is " value hex6.;
end;
run;
%mend hex;
```

```
b. %macro hex(start=1, stop=10, incr=1);
local i;
data _null_;
do i=&start to &stop by &incr;
value=i;
put "Hexadecimal form of &i is " value hex6.;
end;
run;
%mend hex;
```

```
c. %macro hex(start=1, stop=10, incr=1);
local i;
data _null_;
do i=&start to &stop by &incr;
value=i;
put "Hexadecimal form of &i is " value hex6.;
run;
%mend hex;
```

```
d. %macro hex(start=1, stop=10, incr=1);
%local i;
data _null_;
%do i=&start to &stop by &incr;
value=i;
put "Hexadecimal form of &i is " value hex6.;
%end;
run;
%mend hex;
```

10. When you submit a call to a compiled macro, what happens?

- a. First, the macro processor checks all macro programming statements in the macro for syntax errors.
  Then the macro processor executes all statements in the macro.

- b. The macro processor executes compiled macro programming statements.
  Then any SAS programming language statements are executed by the macro processor.

- c. First, all compiled macro programming statements are executed by the macro processor.
  After all macro statements have been processed, any SAS language statements are passed back to the input stack in order to be passed to the compiler and then executed.

- d. The macro processor executes compiled macro statements.
  If any SAS language statements are encountered, they are passed back to the input stack.
  The macro processor pauses while those statements are passed to the compiler and then executed.
  Then the macro processor continues to repeat these steps until it reaches the
  %MEND statement.
