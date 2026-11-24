
## 5.3.1.1.3 Function Invocation/Call/Use

The call to a function can be well described along with the discussion on the classification of functions. Depending upon their inputs (i.e. parameters) and outputs, functions are classified as:

- 1. Functions with no input-output
- 2. Functions with inputs and no output
- 3. Function with inputs and one output
- 4. Function with inputs and outputs

### 5.3.1.1.3.1 Function with No Input-Output

A function with no input-output does not accept any input and does not return any result. Since no input is to be given to the function, the parameter list of such functions is empty. Even if the parameter list is empty, the function header must have the empty set of parentheses or with the keyword void. These functions have limited functionality and are not flexible (i.e. they cannot be used in a variety of circumstances. Due to their limited functionality they have limited utility too. Consider the snippet in Program 5-2.

| Line | Program 5-2.c | Trace | Output window |
|---|---|---|---|
| 1 | //Function with no input-output | main { | Sum of 2 and 3 is 5 |
| 2 | #include<stdio.h> | { | Warnings (2): |
| 3 | //Function declaration | printsum(); | • Function should return a value in function main |
| 4 | printsum(); | } | • Function should return a value in function printsum |
| 5 | //main function, the master function | | Remarks: |
| 6 | main() | Control is transferred to printsum | • Ignore the warnings for the time being |
| 7 | { | Control returned back to main | • printsum is a function with no input-output |
| 8 | printsum(); | printsum() { | • The order of execution of the statements is depicted in the trace column (i.e. column 2) |
| 9 | } | { ------- } | |
| 10 | //Definition of function printsum | } | |
| 11 | printsum() | | |
| 12 | { | | |
| 13 | printf("Sum of 2 and 3 is %d\n", 2+3); | | |
| 14 | } | | |

Program 5-2 | A program that uses a function with no input-output

The important points about functions with no input-output are as follows:

- 1. In Program 5-2, the function printsum has no input and does not return any result.
- 2. The function printsum has been invoked, i.e. called in line number 8. A function with no inputs can be called by writing a function designator (i.e. name of the function) followed by a function call operator, i.e. (). The function designator followed by the function call operator is known as a function call.
- 3. The function that calls a function (i.e. which contains a function call) is known as a calling function, and the function that has been called is known as a called function. In the given code, main() is the calling function and printsum is the called function.
- 4. A function call terminated with a semicolon is known as a function call statement.
- 5. After the execution of the function call statement, the program control is transferred to the called function. The execution of the calling function is suspended and the called function starts execution. For example, in Program 5-2, after the execution of the function call statement in line number 8, the program control transfers to line number 11. The order of execution of statements in a program can be checked by tracing the program. The program trace is depicted in column 2. Note the position of trace arrows 2 and 3 in Program 5-2.
- 6. After the execution of the called function (with no output) is complete, the program control returns to the calling function, and the calling function resumes its execution. In Program 5-2, this is depicted by trace steps 5 and 6 in column 2.
- 1. The execution of C program always begins with the function main. Function main need not be explicitly called.
- 2. Tracing is a debugging technique in which the statements of a program are executed one by one. Non-executable statements are not executed. Hence, during the tracing, the program control does not stop at non-executable statements. Thus, for non-executable statements trace arrows are not shown. The shortcut key for tracing in Borland TC 3.0 and 4.5 is F7. The shortcut key for tracing in MS-Visual C++ 6.0 is F11. Keep on pressing these keys to trace the program.

### 5.3.1.1.3.1.1 void Functions

Program 5-2 on compilation gives a warning message ‘Function should return a value.’ We have been ignoring this warning since Chapter 1 but now it is the time to know the reason behind this warning and how to remove it.

Every function in C language is supposed to return an integer value. If the return type of a function is not specified, it is assumed to be int default. Thus, in Program 5-2, the return type of the functions main and printsum is assumed to be int. As no return statement is used within the body of these functions to return the expected integer value, the compiler gives the warning message ‘Function should return a value.’

### Removal of warning message

If a function does not return any value, then the return type of the function should be specified as void (means nothing). Functions whose return type is void are known as void functions. Reconsider the code snippet mentioned in Program 5-2 with void mentioned as the return type of the functions main and printsum. The modified form of the code listed in Program 5-2 is mentioned in Program 5-3.

| Line | Program 5-3.c | Output window |
|---|---|---|
| 1 | //Function with no input-output | Sum of 2 and 3 is 5 |
| 2 | #include<stdio.h> | Remarks: |
| 3 | //Function declaration | • As the functions printsum and main do not return any value, void is specified as their return type |
| 4 | void printsum(); | • The program now on compilation does not give any warning message |
| 5 | //main function, the master function | • Some compilers (e.g. Borland TC 4.5) do not allow void to be specified as return type of the function main. They enforce the return type of the function main to be int |
| 6 | void main() | What to do? |
| 7 | { | • If Borland TC 4.5 is used, either leave the return type of function main unspecified or specify it as int and place return 0; as the last statement of function main. 0 is an arbitrary value. Any integer value can be used instead of 0 |
| 8 | printsum(); | |
| 9 | } | |
| 10 | //Function definition | |
| 11 | void printsum() | |
| 12 | { | |
| 13 | printf("Sum of 2 and 3 is %d", 2+3); | |
| 14 | } | |

Program 5-3 | A program that uses a void function

The important points about void functions are as follows:

- 1. A void function does not return any value. Either no return statement should be present inside the body of a void function or if it is present, it should be of the form `return;`. The return statement of the form return expression; cannot be used inside the body of a void function. When a return statement of the form return; is placed inside the body of a void function, its execution terminates the execution of the void function and returns the program control back to the calling function. The code snippet in Program 5-4 illustrates this fact.

| Line | Trace | Program 5-4.c | Output window |
|---|---|---|---|
| 1 | | //Return statement inside void function | This is a void function |
| 2 | | #include<stdio.h> | This is a statement before return statement |
| 3 | | //Function declaration | Remarks: |
| 4 | | void printsum(); | • After the function call in line number 8 gets executed, the program control transfers to line number 10 |
| 5 | | //Function definitions | • This is depicted by trace arrows 2 and 3 |
| 6 | | void main() | • Execution of the function main is suspended and the printsum function starts execution |
| 7 | | { | • After the execution of the return statement in line number 14, the program control returns back to the main function |
| 8 | -> | printsum(); | |
| 9 | -> | } | |
| 10 | -> | void printsum() | |
| 11 | -> | { | |
| 12 | <- | printf("This is a void function\n"); | |
| 13 | <- | printf("This is a statement before return statement\n"); | |
| 14 | <- | return; | |
