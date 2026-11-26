General form, SYMGETN function:

```
SCL-variable = SYMGETN(macro-variable);
```

where

SCL-variable is the name of a numeric SCL variable to which the value of macro-variable is assigned.

macro-variable is the name of a global macro variable enclosed in single quotation marks with no ampersand. Alternatively, it is the name of an SCL variable (not enclosed in quotation marks) whose value is the name of a global macro variable.

# Example

Suppose the SCL variable unitvar has a value of unit, the macro variable unit has a value of 200, and the macro variable unitvar has a value of 500. The first statement below creates an SCL variable named unitnum and assigns to it a value of 200. The second statement creates an SCL variable named unit and assigns it a value of 500.

```
unitnum=symgetn('unitvar');
unit=symgetn('unitvar');
```

Note: For more information about using macro variables in SCL, see the SAS documentation for the macro language.

# Summary

# Contents

This section contains the following topics.

+   - “Text Summary” on page 381
+   - “Syntax” on page 382
+   - “Sample Programs” on page 383
+   - “Points to Remember” on page 384

# Text Summary

# Creating a Macro Variable during DATA Step Execution

When you create or update a macro variable with the %LET statement, all macro processing takes place before the execution of the DATA step. The SYMPUT routine enables you to create or update macro variables during DATA step execution. Depending on how the arguments are coded, you can create either a single macro variable or multiple macro variables. You can use the SYMPUT routine with literal strings to create a macro variable and to assign either an exact name or an exact text value to it. You can use the SYMPUT routine with a DATA step variable to assign the value of that DATA step variable to a macro variable.