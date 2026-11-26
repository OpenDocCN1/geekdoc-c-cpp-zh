
| Functions by Category |
| :--- |
| Arithmetic | Descriptive Statistics* | Numeric* | State and ZIP code* |
| Array | Distance | Probability | Trigonometric |
| Bitwise Logical Operations | External Files | Quantile | Truncation* |
| CAS | External Routines | Random Number | Variable Control |
| Character* | Financial | SAS File I/O | Variable Information |
| Character String Matching | Hyperbolic | Search | Web Services |
| Combinatorial | Macro | Sort | Web Tools |
| Date and Time | Mathematical* | Special* | |

* Denotes the functions that are covered in this chapter.

## SAS Functions Syntax

## Arguments and Variable Lists

To use a SAS function, specify the function name followed by the function arguments, which are enclosed in parentheses.

```
Syntax, SAS function:
function-name(argument-1 <,argument-n>);
```

Each of the following are arguments:

- variables: mean(x,y,z)
- constants: mean(456,502,612,498)
- expressions: mean(37*2,192.5),mean(22,34,56)

Note: Even if the function does not require arguments, the function name must still be followed by parentheses (for example, function-name()).

When a function contains more than one argument, the arguments are usually separated by commas.

```
function-name (argument-1 , argument-2 , argument-n) ;
```

### Example: Multiple Arguments

Here is an example of a function that contains multiple arguments. Notice that the arguments are separated by commas.

```
mean(x1,x2,x3)
```

The arguments for this function can also be written as a variable list.

```
mean(of x1-x3)
```

## Target Variables

A target variable is the variable to which the result of a function is assigned. For example, in the statement below, the variable AvgScore is the target variable.

```
AvgScore=mean(exam1,exam2,exam3);
```

Unless the length of the target variable has been previously defined, a default length is assigned. The default length depends on the function; the default for character functions can be as long as 200.

TIP Default lengths can cause character variables to use more space than necessary in your data set. So, when using SAS functions, consider the appropriate length for any character target variables. If necessary, add a LENGTH statement to specify a length for the character target variable before the statement that creates the values of that variable.

## Converting Data with Functions

### A Word about Converting Data

The following code automatically converts the variable PayRate from character to numeric.

```
data work.newtemp;
   set cert.temp;
   Salary=payrate*hours;
run;
```

You can also use the INPUT function before performing a calculation. The INPUT function converts character data values to numeric values.

You can use the PUT function to convert numeric data values to character values.

### Potential Problems of Omitting INPUT or PUT

If you skip INPUT or PUT function when converting data, SAS detects the mismatched variables and tries an automatic character-to-numeric or numeric-to-character conversion. However, this action is not always successful. Suppose each value of PayRate begins with a dollar sign ($). When SAS tries to automatically convert the values of PayRate to numeric values, the dollar sign blocks the process. The values cannot be converted to numeric values. Similar problems can occur with automatic numeric-to-character conversion.

Therefore, it is a recommended best practice to include INPUT and PUT functions in your programs to avoid data type mismatches and automatic conversion.

### Automatic Character-to-Numeric Conversion

By default, if you reference a character variable in a numeric context such as an arithmetic operation, SAS tries to convert the variable values to numeric. For example, in the DATA step below, the character variable PayRate appears in a numeric context. It is multiplied by the numeric variable Hours to create a new variable named Salary.

```
data work.newtemp;
   set cert.temp;
   Salary=payrate*hours;
run;
```

When this step executes, SAS automatically attempts to convert the character values of PayRate to numeric values so that the calculation can occur. This conversion is completed by creating a temporary numeric value for each character value of PayRate. This temporary value is used in the calculation. The character values of PayRate are not replaced by numeric values.

Whenever data is automatically converted, a message is written to the SAS log stating that the conversion has occurred.

### Log 14.1 SAS Log

```
9246  data work.newtemp;
9247  set cert.temp;
9248  salary=payrate*hours;
9249  run;

NOTE: Character values have been converted to numeric values at the places given
by: (Line):(Column) .
9248:8
NOTE: There were 10 observations read from the data set CERT.TEMP.
NOTE: The data set WORK.TEMP has 10 observations and 16 variables.
NOTE: DATA statement used (Total process time:
       real time           0.00 seconds
       cpu time            0.00 seconds
```

### When Automatic Conversion Occurs

Automatic character-to-numeric conversion occurs in the following circumstances:

- A character value is assigned to a previously defined numeric variable, such as the numeric variable Rate.
  Rate=payrate;

- A character value is used in an arithmetic operation.
  Salary=payrate*hours;

- A character value is compared to a numeric value, using a comparison operator.
  if payrate>=rate;

- A character value is specified in a function that requires numeric arguments.
  NewRate=sum(payrate,raise);

The following statements are true about automatic conversion.

- It uses the w. informat, where w is the width of the character value that is being converted.

- It produces a numeric missing value from any character value that does not conform to standard numeric notation (digits with an optional decimal point, leading sign, or scientific notation).

### Table 14.2 Automatic Conversion of Character Variables

| Character Value | Automatic Conversion | Numeric Value |
|---|---|---|
| 12.47 | → | 12.47 |
| -8.96 | → | -8.96 |
| 1.243E1 | → | 12.43 |
| 1,742.64 | → | . |

### Restriction for WHERE Expressions

The WHERE statement does not perform automatic conversions in comparisons. The simple program below demonstrates what happens when a WHERE expression encounters the wrong data type. The variable Number contains a numeric value, and the variable Character contains a character value, but the two WHERE statements specify the wrong data type.

```
data work.convtest;
   Number=4;
   Character='4';
   run;
   proc print data=work.convtest;
   where character=4;
   run;
   proc print data=work.convtest;
   where number='4';
   run;
```

This mismatch of character and numeric variables and values prevents the program from processing the WHERE statements. Automatic conversion is not performed. Instead, the program stops, and error messages are written to the SAS log.

### Log 14.2 SAS Log

```
9254 data work.convtest;
9255 Number=4;
9256 Character='4';
9257 run;

NOTE: The data set WORK.CONVTEST has 1 observations and 2 variables.
NOTE: DATA statement used (Total process time):
      real time           0.01 seconds
      cpu time            0.01 seconds

9258 proc print data=work.convtest;
9259 where character=4;
ERROR: WHERE clause operator requires compatible variables.
9260 run;

NOTE: The SAS System stopped processing this step because of errors.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.00 seconds
      cpu time            0.00 seconds

9261 proc print data=work.convtest;
9262 where number='4';
ERROR: WHERE clause operator requires compatible variables.
9263 run;

NOTE: The SAS System stopped processing this step because of errors.
```

## Explicit Character-to-Numeric Conversion

### Using the INPUT Function

Use the INPUT function to convert character data values to numeric values. You can explicitly convert the character values of PayRate to numeric values by using the INPUT function.

```
Syntax, INPUT function:
INPUT(source, informat)
```

- source indicates the character variable, constant, or expression to be converted to a numeric value.
- a numeric informat must also be specified, as in this example:

```
input (payrate,2.)
```

When choosing the informat, be sure to select a numeric informat that can read the form of the values.

### Table 14.3 Character Values and Associated Informats

| Character Value | Informat |
|---|---|
| 2115233 | 7. |
| 2,115,233 | COMMA9. |
