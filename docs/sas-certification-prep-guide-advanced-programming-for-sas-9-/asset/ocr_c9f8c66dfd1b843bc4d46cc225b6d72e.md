Note: If the macro definition includes both a set of parameters and the PARMBUFF option, the macro invocation causes the parameters to receive values and the entire invocation list of values to be assigned to SYSPBUFF.

# Understanding Symbol Tables

# The Global Symbol Table

You are already somewhat familiar with the *global symbol table*. Remember that automatic macro variables are stored in the global symbol table. User-defined macro variables that you create with a %LET statement in open code (code that is outside of a macro definition) are also stored in the global symbol table.

| Global Symbol Table |
|---|
| SYSDATE | 04APR11 |
| SYSDAY | Monday |
| SYSVER | 9.2 |
| uservar1 | value1 |
| uservar2 | value2 |

The global symbol table is created during the initialization of a SAS session and is deleted at the end of the session. Macro variables in the global symbol table

+   - are available anytime during the session
+   - can be created by a user
+   - have values that can be changed during the session (except for some automatic macro variables).

You can create a global macro variable with

+   - a %LET statement (used outside a macro definition)
+   - a DATA step that contains a SYMPUT routine
+   - a DATA step that contains a SYMPUTX routine
+   - a SELECT statement that contains an INTO clause in PROC SQL.
+   - a %GLOBAL statement.

You should already be familiar with the %LET statement, the SYMPUT routine, and the INTO clause. We will now examine the %GLOBAL statement.

# The %GLOBAL Statement

The %GLOBAL statement

+   - creates one or more macro variables in the global symbol table and assigns null values to them