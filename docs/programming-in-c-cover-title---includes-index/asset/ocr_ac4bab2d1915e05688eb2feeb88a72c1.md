| Line | Code | Explanation |
|---|---|---|
| 5 | { | • There should be a white-space character between the macro name and the replacement list in the definition of an object-like macro instead of the character '=' |
| 6 | printf("The value of constant PI is %f",PI); | • What to do? |
| 7 | } | • Rectify the macro definition as #define PI 3.1428 |

Program 8-3 | A program that illustrates the significance of a white-space character between the macro name and its replacement list

2. There should be no white-space character between the macro name and the left parenthesis of parameter list in the definition of a function-like macro. The piece of code in Program 8-4 illustrates the effect of the violation of the above-mentioned rule.

| Line | Prog 8-4.c | Output window |
|---|---|---|
| 1 | //Magical white-space character | Compilation error "Undefined symbol x in function main" |
| 2 | #include<stdio.h> | Remarks: |
| 3 | #define CUBE (x) x**x | • Due to a white-space character between the macro name CUBE and the left parenthesis of the parameter list in the macro definition, CUBE will be treated as an object-like macro and not as a function-like macro |
| 4 | main() | • After the macro expansion, the expression CUBE(5) will become (x) x**(x)(5) |
| 5 | { | • The preprocessed code on compilation gives the specified error |
| 6 | printf("Cube of 5 is %d",CUBE(5)); | What to do? |
| 7 | } | • Remove the white-space character between the macro name and the left parenthesis in the macro definition. Re-execute the code and check the result. |

Program 8-4 | A program illustrating that there should be no white-space character between the macro name and the left parenthesis of the parameter list

# 8.3.4.1.2.2 Operator Precedence Problems

+   1. In the definition of a macro, the replacement list must always be parenthesized to protect any lower precedence operator in it from a higher precedence operator in the surrounding expression. The piece of code in Program 8-5 illustrates the effect of the violation of the above-mentioned rule.

| Line | Prog 8-5.c | Output window |
|---|---|---|
| 1 | //Operator precedence problem-1 | Enter the value of x 3 |
| 2 | #include<stdio.h> | Value of result is 8 |
| 3 | #define DOUBLE(x) x**x | Expected result: |
| 4 | main() | Value of result is 30 |
| 5 | { | Remarks: |
| 6 | int result, x; | • Macro expansion is purely textual |
| 7 | printf("Enter the value of x"); | • Macros are expanded during the preprocessing stage before the compilation stage |
| 8 | scanf("%d",&x); | |