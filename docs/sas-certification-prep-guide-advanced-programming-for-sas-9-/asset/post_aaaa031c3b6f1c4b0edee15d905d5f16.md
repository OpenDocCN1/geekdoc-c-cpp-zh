
value of a macro variable during the execution of a DATA step or a PROC SQL step.
The SYMGET function can also be used to obtain the value of a macro variable during the execution of an SCL program.

### 7. Which of the following correctly creates a macro variable in a PROC SQL step?
- a. call symput(daily_fee, put(fee,days, dollar8.));
- b. %let daily_fee=put(fee/days, dollar8.);
- c. select fee/days format=dollar8.
  into :daily_fee from sasuser.all;
- d. select fee/days format=dollar8.
  into daily_fee from sasuser.all;

Correct answer: c
To create a macro variable during the execution of a PROC SQL step, use the INTO clause of the SELECT statement. In the INTO clause, you precede the name of the macro variable with a colon.

### 8. According to the global symbol table shown here, what value will a reference to &&teach&crs resolve to?

| Global Symbol Table | |
|---|---|
| TEACH1 | Hollis, Dr. George |
| TEACH2 | Wickam, Dr. Alice |
| TEACH3 | Forest, Mr. Peter |
| CRS | 3 |

- a. &TEACH3
- b. TEACH3
- c. Forest, Mr. Peter
- d. none of the above

Correct answer: c
You can use multiple ampersands to delay the resolution of a macro variable reference. You can also combine macro variable references in order to create new tokens. In this example, the reference &&teach&crs resolves to &teach3 on the first scan. On the next scan, &teach3 resolves to Forest, Mr. Peter.

### 9. Which of the following statements correctly creates a DATA step variable named Price and assigns to it the value of the macro variable daily_fee during DATA step execution?
- a. price=daily_fee;
- b. price=symget(daily_fee);
- c. price=symget('daily_fee');
- d. price=symget("daily_fee");

Correct answer: d
You can use the SYMGET function in an assignment statement to obtain the current value of a macro variable and to assign that value to a DATA step variable. The SYMGET function enables you to obtain the value of a macro variable during execution of a DATA step, a PROC SQL step, or an SCL program.

### 10. Which of the following is false?
- a. The SYMPUT routine can be used to create a macro variable during execution of the DATA step or during execution of an SCL program.
- b. In the DATA step, the SYMPUT routine automatically converts to a character value any numeric value that you attempt to assign as the value of a macro variable.
- c. PROC SQL automatically converts to a numeric value any macro variable value that you attempt to compare to a numeric value.
- d. In an SCL program, the SYMPUTN routine can be used to assign a numeric value to a macro variable.

Correct answer: c
The SYMPUT routine can be used in either the DATA step or in an SCL program. In the DATA step, the SYMPUT routine will perform automatic conversion on numeric values that you attempt to assign as values for macro variables, using the BEST12. format. In an SCL program, you should use the SYMPUTN routine if you want to assign a numeric value as a value for a macro variable. In a PROC SQL step, you need to use the INPUT function in order to convert macro variable values to numeric before you compare them to other numeric values.

## Chapter 11: Creating and Using Macro Programs

### 1. Which of the following is false?
- a. A %MACRO statement must always be paired with a %MEND statement.
- b. A macro definition can include macro variable references, but it cannot include SAS language statements.
- c. Only macro language statements are checked for syntax errors when the macro is compiled.
- d. Compiled macros are stored in a temporary SAS catalog by default.

Correct answer: b
A macro definition must begin with a %MACRO statement and must end with a %MEND statement. The macro definition can include macro language statements as well as SAS language statements. When the macro is compiled, macro language statements are checked for syntax errors. The compiled macro is stored in a temporary SAS catalog by default.

### 2. Which of the following examples correctly defines a macro named Print that includes parameters named vars and total?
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

Correct answer: c
To include positional parameters in a macro definition, you list the parameters in parentheses and separate them with commas. When the macro is executed, macro variables will be created in the local symbol table and will have the same names as the parameters. You can then use these macro variables within the macro.

### 3. Which of the following correctly references the macro named Printdsn as shown here:

```
%macro printdsn(ds,vars);
   if &vars=* then &ds;
   proc print data=&ds;
   title "Full Listing of %upcase(&ds) data set";
   run;
%end;
else &ds;
   proc print data=&ds;
   var &vars;
   title "Listing of %upcase(&ds) data set";
   run;
%end;
%mend;
```

- a. %printdsn(sasuser.courses, course_title days);
- b. %printdsn(sas=sasuser.courses, vars=course_title days)
- c. %printdsn(sasuser.courses, course_title days)
- d. %printdsn(sasuser.courses, course_title, days)

Correct answer: c
To call a macro that includes positional parameters, you precede the macro name with a percent sign. You list the values for the macro variables that are defined by the parameters in parentheses. List values in the same order in which the parameters are listed, and separate them with commas. Remember that a macro call is not a SAS language statement and does not require a semicolon.

### 4. If you use a mixed parameter list in your macro program definition, which of the following is false?
- a. You must list positional parameters before any keyword parameters.
- b. Values for both positional and keyword parameters are stored in a local symbol table.
- c. Default values for keyword parameters are the values that are assigned in the macro definition, whereas positional parameters have a default value of null.
- d. You can assign a null value to a keyword parameter in a call to the macro by omitting the parameter from the call.

Correct answer: d
In a mixed parameter list, positional parameters must be listed before any keyword parameters. Both positional and keyword parameters create macro variables in the local symbol table. To assign a null value to a keyword parameter, you list the parameter without a value in the macro call.

### 5. Which of the following is false?
- a. A macro program is compiled when you submit the macro definition.
- b. A macro program is executed when you call it (%macro-name).
- c. A macro program is stored in a SAS catalog entry only after it is executed.
- d. A macro program is available for execution throughout the SAS session in which it is compiled.

Correct answer: c
When you submit a macro definition, the macro is compiled and is stored in a SAS catalog. Then when you call the macro, the macro is executed. The macro is available for execution anytime throughout the current SAS session.

### 6. When you use an %IF-%THEN statement in your macro program,
- a. you must place %DO and %END statements around code that describes the conditional action, if that code contains multiple statements.
- b. the %ELSE statement is optional.
- c. you cannot refer to DATA step variables in the logical expression of the %IF statement.
- d. all of the above.

Correct answer: d
You can use %IF-%THEN statements to conditionally process code. Within a %IF-%THEN statement, you must use %DO and %END statements to enclose multiple statements. %IF-%THEN statements are similar to IF THEN statements in the DATA step, but they are part of the macro language.
