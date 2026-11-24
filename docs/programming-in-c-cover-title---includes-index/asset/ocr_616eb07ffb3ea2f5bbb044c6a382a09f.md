The important points about the undef directive are as follows:

+   1. If the identifier specified with the undef directive is not currently defined as a macro name, it is ignored.
+   2. The identifier specified with the undef directive cannot be the name of a predefined macro.
+   3. A macro can be redefined anywhere in the program. The most recent definition of the macro is considered while expanding the macro. If the redefinition of the macro is not identical (i.e. the redefined macro definition is not exactly same as the first definition of the macro), the compiler will issue a warning message 'Redefinition of 'macroname' is not identical'. It is not compulsory to undefine a macro before redefining it. The code snippet in Program 8-24 illustrates the above-mentioned facts.

| Line | Prog 8-24.c | Output window |
| :--- | :--- | :--- |
| 1 | // Redefining a macro | Double of 2 is 4 |
| 2 | #include<stdio.h> | Warning: |
| 3 | #define DOUBLE 2 | Redefinition of 'DOUBLE' is not identical |
| 4 | #define DOUBLE(x) (2*x) | Remarks: |
| 5 | main() | • The macro DOUBLE is redefined without undefining it |
| 6 | { | • It is not mandatory to undefine a macro before redefining it |
| 7 | printf("Double of 2 is %d", DOUBLE(2)); | • After the redefinition of DOUBLE as a function-like macro, it is not possible to use it as an object-like macro, i.e. as a symbolic constant |
| 8 | } | • Usage of DOUBLE as a symbolic constant instead of a function-like macro leads to a compilation error |
| | | • The macro definitions will not be considered identical if: |
| | | o one of the macro is an object-like macro and the other is a function-like macro |
| | | o both are object-like macros but they have different replacement lists |
| | | o both are function-like macros but they have different parameter lists or replacement lists |

Program 8-24 | A program that illustrates the redefinition of a macro

# 8.3.4.1.7 Scope of Macro Definitions

The identifier defined as a macro can be used from the point of its definition till a corresponding #undef directive is encountered or (if it is not encountered) till the end of the translation unit (i.e. file). Unlike the scope of other identifiers (i.e. variables, labels, etc.), the scope of a macro name is independent of the block structure. The piece of code in Program 8-25 illustrates this fact.