The local symbol table contains macro variables that can be

+   - created and initialized at macro invocation (that is, by parameters)
+   - created or updated during macro execution
+   - referenced anywhere within the macro.

You can create local macro variables with

+   - parameters in a macro definition
+   - a %LET statement within a macro definition
+   - a DATA step that contains a SYMPUT routine within a macro definition
+   - a DATA step that contains a SYMPUTX routine within a macro definition
+   - a SELECT statement that contains an INTO clause in PROC SQL within a macro definition
+   - a %LOCAL statement.

Note: The SYMPUT routine can create a local macro variable if a local symbol table already exists. If no local symbol table exists when the SYMPUT routine executes, it will create a global macro variable.

You have already learned about using parameters in macro definitions. You should also already be familiar with the %LET statement, the SYMPUT routine, and the INTO clause. We will examine the %LOCAL statement.

# The %LOCAL Statement

The %LOCAL statement

+   - can appear only inside a macro definition
+   - creates one or more macro variables in the local symbol table and assigns null values to them
+   - has no effect on variables that are already in the local symbol table.

A local symbol table is not created until a request is made to create a local variable. Macros that do not create local variables do not have a local table. Remember, the SYMPUT routine can create local variables only if the local table already exists.

Since local symbol tables exist separately from the global symbol table, it is possible to have a local macro variable and a global macro variable that have the same name and different values.

# Example

In this example, the first %LET statement creates a global macro variable named dan and assigns a value of sasuser.courses to it.

The %LOCAL statement within the macro definition creates a local macro variable named dan, and the %LET statement within the macro definition assigns a value of sasuser.register to the local variable dan.

The %PUT statement within the macro definition will write the value of the local variable dan to the SAS log, whereas the %PUT statement that follows the macro definition will write the value of the global variable dan to the SAS log: