General form, %MACRO statement and %MEND statement:

```
%MACRO macro-name;
text
%MEND <macro-name>;
```

where

macro-name
names the macro. The value of macro-name can be any valid SAS name that is not a reserved word in the SAS macro facility.

text
can be

+   constant text, possibly including SAS data set names, SAS variable names, or SAS statements

+   macro variables, macro functions, or macro program statements

+   any combination of the above.

You might want to include macro-name in the %MEND statement in order to make your program more readable. However, the inclusion of macro-name in the %MEND statement is entirely optional.

# Example

This program creates a macro named Prtlast that will print the most recently created data set. (Remember that the automatic macro variable SYSLAST stores the name of the most recently created data set.)

```
%macro prtlast;
proc print data=&syslast (obs=5);
title "Listing of &syslast data set";
run;
%mend;
```

# Compiling a Macro

In order to use this macro later in your SAS programs, you must first compile it by submitting the macro definition, as follows:

```
%macro prtlast;
proc print data=&syslast (obs=5);
title "Listing of &syslast data set";
run;
%mend;
```

When you submit this code, the word scanner divides the macro into tokens and sends the tokens to the macro processor for compilation. The macro processor

+   checks all macro language statements for syntax errors (non-macro language statements are not checked until the macro is executed).

+   writes error messages to the SAS log and creates a dummy (non-executable) macro if any syntax errors are found in the macro language statements.

+   stores all compiled macro language statements and constant text in a SAS catalog entry if no syntax errors are found in the macro language statements. By default, a