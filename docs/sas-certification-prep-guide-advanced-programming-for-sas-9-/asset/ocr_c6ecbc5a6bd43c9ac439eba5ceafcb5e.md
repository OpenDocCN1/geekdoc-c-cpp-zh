+   - can be used either inside or outside a macro definition

+   - has no effect on variables that are already in the global symbol table.

General form, %GLOBAL statement:

```
%GLOBAL macro-variable-1 <..., macro-variable-n>;
```

where

macro-variable

is either the name of a macro variable or a text expression that generates a macro variable name.

# Example

To create a global macro variable inside a macro definition, you can use the %GLOBAL statement. The %GLOBAL statement in the following example creates two global macro variables, dsn and vars. The %LET statements assign values to the new global macro variables, as follows:

```
%macro printdsn;
%global dsn vars;
%let dsn=sasuser.courses;
%let var=course-titlecourse_code days;
proc print data=&dsn
var &vars;
title "Listing of &dsn data set";
run;
%mend;
%printdsn
```

Note: You use the %SYMDEL statement to delete a macro variable from the global symbol table during a SAS session. To remove the macro variable dsn from the global symbol table, you submit the following statement:

```
%symdel dsn;
```

# The Local Symbol Table

A local symbol table is created when a macro that includes a parameter list is called or when a request is made to create a local variable during macro execution. The local symbol table is deleted when the macro finishes execution. That is, the local symbol table exists only while the macro executes.

| Local Symbol Table |
|---|
| parameter1 value1 |
| parameter2 value2 |
| uservar1 value1 |
| uservar2 value2 |