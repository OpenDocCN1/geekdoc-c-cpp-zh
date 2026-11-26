There are some similarities between the RESOLVE and SYMGET functions. SYMGET gets the current value of a macro variable during execution. If the value of the macro variable is modified during execution with SYMPUT, and then SYMGET is called, the new value is retrieved.

Both functions are dynamic in nature in that they both interact with the macro during execution of a DATA step.

This is a complicated topic that is beyond the scope of this book. If you want to learn more about the differences between SYMGET and RESOLVE, see the SAS 9.2 Macro Language: Reference in the Knowledge Base, available at http://support.sas.com/documentation.

**Purpose:** To return a value from a text expression to a DATA step variable during DATA step execution.

**Syntax:** `RESOLVE(character-value)`

`character-value` is a character literal in single quotation marks, the name of a SAS character variable, or a character expression that the DATA step resolves to a macro text expression or a SAS statement.

**Examples**

For these examples, CHAR = '&MAC' and X=3. Note the use of single quotation marks here so that the macro processor does not resolve the argument. The value of &MAC is "Hello", and the value of &&MAC3 is "Goodbye".

| Function | Returns |
|---|---|
| RESOLVE (CHAR) | "Hello" |
| RESOLVE ("&MAC" || LEFT (PUT (X,3.))) | "Goodbye" |

# **Program 13.3: Using RESOLVE to pass DATA step values to macro variables during the execution of the DATA step**

```
***Primary function: RESOLVE;
%let x1 = 10;
%let x2 = 100;
%let x3 = 1000;
data test;
input n @@;
```