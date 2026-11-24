| Name | Type | Value | Address |
| :--- | :--- | :--- | :--- |
| a | int | 20 | 2000 |
| b | int | 10 | 2002 |
| sum | int | G | 2004 |
| diff | int | G | 2006 |

| Name | Type | Value | Address |
| :--- | :--- | :--- | :--- |
| a | int | 20 | 4000 |
| b | int | 10 | 4002 |
| sum | int* | 2004 | 4004 |
| diff | int* | 2006 | 4006 |

G (in the above figure) means garbage.

The variables in the statement "sum=a+b;" refer to the local variables of the function sum_diff. This statement places the result of addition of a and b, i.e. 30 at the memory location 2004, i.e. in the memory variable of the function main. Similarly, "diff=a-b;" places the difference of a and b, i.e. 10 at the memory location 2006, i.e. in the diff variable of the function main. In this way, the function sum_diff has indirectly returned two values to the calling function, i.e. main. Thus, reference to the variables sum and diff in the function main after the execution of the function sum_diff gives 30 and 10, respectively; instead of garbage values.

Forward Reference: Local variables and global variables (Chapter 7).

57. Control is in Function2 Control is in Function1 24 24
Explanation:
The comma operator guarantees left-to-right evaluation, but the commas separating the arguments in a function call are not comma operators. If the commas separating the arguments in a function call are considered as comma operators, then no function could have more than one argument. Hence, arguments are not guaranteed to be evaluated from left to right. The order of evaluation of arguments in a function call is unspecified and is compiler dependent. In Borland TC 3.0 and TC 4.5, the evaluation takes place from right to left.

58. Control is in Function1 Control is in Function2 48
Explanation:
The expression fun1()+fun2() gets evaluated first and the result of its evaluation is printed. The operands of + operator are evaluated from left to right. Hence, the function fun1 is called first and then the function fun2 is called.

59. The value of factorial of 4 is 24
Explanation:

Backward Reference: Refer Section 5.3.1.1.7.3.1.1 for the answer.