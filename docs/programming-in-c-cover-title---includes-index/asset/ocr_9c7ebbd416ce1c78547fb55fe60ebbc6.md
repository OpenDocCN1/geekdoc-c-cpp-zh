The meaning of the above-mentioned points is illustrated in Program 3-23.

| Line | Prog 3-23.c | Flow chart depicting the flow of control in program | Output window |
|---|---|---|---|
| 1 | //Use of break statement | [Flowchart: Start -> i=1 -> is (i<11)?] | 1234 |
| 2 | #include<stdio.h> | | Premature Termination |
| 3 | main() | | Remark: |
| 4 | { | No -> is (i<11)? -> Yes | • break statement is used |
| 5 | int i; | | to prematurely terminate |
| 6 | for(;i<=10;i++) | Yes -> is (i==5)? | the loop |
| 7 | { | No -> Print i | |
| 8 | if(i==5) | break | |
| 9 | break; | | |
| 10 | printf("%d ",i); | | |
| 11 | } | | |
| 12 | if(i<11) | | |
| 13 | printf("\nPremature Termination"); | Yes -> Premature Termination | |
| 14 | } | Stop | |

Program 3-23 | A program to illustrate the use of break statement

Program 3-24 illustrates a break statement, which terminates the nearest enclosing loop.

| Line | Prog 3-24.c | Values of a|ic and i|c | Output window |
|---|---|---|---|
| 1 | //Use of break statement in nested loops | a|c=1 | 11 |
| 2 | #include<stdio.h> | i|c=1 //<--prints 11 | 12 |
| 3 | main() | i|c=2 //<--prints 12 | 21 |
| 4 | { | i|c=3 //<--break executes & terminates the inner loop | 22 |
| 5 | int a|ic, i|c; | | 31 |
| 6 | for(a|ic=1;a|ic<3;a|ic++) | a|c=2 | 32 |
| 7 | for(i|c=1;i|c<4;i|c++) | i|c=2 //<--prints 21 | Remarks: |
| 8 | { | i|c=2 //<--prints 22 | • break statement terminates only the inner loop |
| 9 | if(i|c==3) | i|c=3 //<--break executes | |
| 10 | break; | a|c=3 | • The control still remains inside the outer loop |
| 11 | printf("%d %d\n",a|ic,i|c); | i|c=1 //<--prints 31 | |
| 12 | } | i|c=2 //<--prints 32 | |
| 13 | } | i|c=3 //<--break executes | |

Program 3-24 | A program to illustrate that break statement terminates the nearest enclosing loop

The use of a break statement in checking whether a number is prime or not is illustrated in Program 3-25.