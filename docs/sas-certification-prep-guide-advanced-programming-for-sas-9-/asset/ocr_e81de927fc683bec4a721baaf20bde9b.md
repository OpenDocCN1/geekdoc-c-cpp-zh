| ALLOCOMB | LEXCOMB |
| --- | --- |
| ALLPERM | LEXCOMBi |
| DIF | LEXPERK |
| DIM | LEXPERM |
| HBOUND | MISSING |
| INPUT | PUT |
| IORCMSG | RESOLVE |
| LAG | SYMGET |
| LBOUND | Variable information functions |

Note: Variable information functions include functions such as VNAME and VLABEL. For a complete list of variable information functions, see “Functions and CALL Routines by Category” in SAS Functions and CALL Routines: Reference.

Note: You can use the INPUTC or INPUTN function in place of the INPUT function. Similarly, you can use the PUTOC or PUTN function in place of the PUT function with %SYSFUNC.

# Example

Suppose the following code was submitted on Friday, June 7, 2007:

```
title "%sysfunc(today(),weekdate.) - SALES REPORT";
```

The title on the next report would be Friday, June 7, 2007 - SALES REPORT.

# Quoting with %QSYSFUNC

As with macro character functions, if the argument for a %SYSFUNC function contains special characters or mnemonic operators, you must use the quoting version of the function. The %QSYSFUNC function has the same syntax as the %SYSFUNC function. %QSYSFUNC works the same as %SYSFUNC except that it also masks mnemonic operators and special characters in the function result.

# Example

Suppose you want to create a report title that includes the current date in WORDDATE. format. You could use this statement:

```
title "Report Produced on %sysfunc(today(),worddate.)";
```

However, that would result in the following title:

+   * Report Produced on June 7, 2007

The extra blanks are from the default length of the WORDDATE. format. You need to left justify the resulting formatted date. You cannot nest functions within %SYSFUNC, but you can use a %SYSFUNC for each function that you need, as shown in this example:

```
title "Report Produced on
%sysfunc(left(%sysfunc(today(),worddate.)))";
```

However, this statement results in the following error message.