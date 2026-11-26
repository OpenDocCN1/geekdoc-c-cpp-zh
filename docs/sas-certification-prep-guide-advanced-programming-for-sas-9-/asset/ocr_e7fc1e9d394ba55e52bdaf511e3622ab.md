Correct answer: c

To call a macro that includes positional parameters, you precede the macro name with a percent sign. You list the values for the macro variables that are defined by the parameters in parentheses. List values in the same order in which the parameters are listed, and separate them with commas. Remember that a macro call is not a SAS language statement and does not require a semicolon.

+   4. If you use a mixed parameter list in your macro program definition, which of the following is false?
+   a. You must list positional parameters before any keyword parameters.
+   b. Values for both positional and keyword parameters are stored in a local symbol table.
+   c. Default values for keyword parameters are the values that are assigned in the macro definition, whereas positional parameters have a default value of null.
+   d. You can assign a null value to a keyword parameter in a call to the macro by omitting the parameter from the call.

Correct answer: d

In a mixed parameter list, positional parameters must be listed before any keyword parameters. Both positional and keyword parameters create macro variables in the local symbol table. To assign a null value to a keyword parameter, you list the parameter without a value in the macro call.

+   5. Which of the following is false?
+   a. A macro program is compiled when you submit the macro definition.
+   b. A macro program is executed when you call it (%macro-name).
+   c. A macro program is stored in a SAS catalog entry only after it is executed.
+   d. A macro program is available for execution throughout the SAS session in which it is compiled.

Correct answer: c

When you submit a macro definition, the macro is compiled and is stored in a SAS catalog. Then when you call the macro, the macro is executed. The macro is available for execution anytime throughout the current SAS session.

+   6. When you use an %IF-%THEN statement in your macro program,
+   a. you must place %DO and %END statements around code that describes the conditional action, if that code contains multiple statements.
+   b. the %ELSE statement is optional.
+   c. you cannot refer to DATA step variables in the logical expression of the %IF statement.
+   d. all of the above.

Correct answer: d

You can use %IF-%THEN statements to conditionally process code. Within a %IF-%THEN statement, you must use %DO and %END statements to enclose multiple statements. %IF-%THEN statements are similar to IF THEN statements in the DATA step, but they are part of the macro language.