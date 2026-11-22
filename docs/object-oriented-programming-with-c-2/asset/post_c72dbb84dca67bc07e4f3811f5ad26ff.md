
The hierarchy of data types in the increasing order is:

- char - the lowest data type
- short
- int
- unsigned
- long
- float
- double
- long double - the highest data type

## EXAMPLE

```
int a = 10;
float f = 3.4;
```

Let us consider the expression a + f. The variable a is of int type and f is of float type. Since float is the dominating type. The value of a gets converted into float type first and then the summation proceeds. The sum also turns out to be of float type.

```
a + f
= 10 + 3.4
= 10.0 + 3.4 10 gets converted into 10.0
= 13.4
```

Now, consider the assignment statement a1 = a + f; where a1 is a variable of int type. The right-hand side of the assignment statement gets evaluated to 13.4. But the variable a1 on the left-hand side collects only 13 since it is a variable of int type.

```
a1 = a + f
a1 = 13.4
a1 = 13
```

If the collecting variable a1 were of float type, it would have collected the exact result.

Under some circumstances, automatic type conversion does not work out for us. For instance, consider the arithmetic expression 5/2. In C++, the value of this expression would be 2. Since both 5 and 2 are integers, the result of the expression would also be of int type. This is according to the rules of automatic type conversion. But the exact result of this expression is 2.5. How do we get it? Type casting or forcible conversion is the answer to this.

## Forcible conversion or type casting:

```
(type-name) Expression
```

The type-name is any data type supported by C++ or any user-defined type and expression may be a single variable, constant or an expression itself. By using the type-name, we are forcibly converting the type of the expression to type-name specified.

## EXAMPLE

```
(float) 5/2 will now evaluate to 2.5 as follows:
= 5.0 / 2 The operator float forcibly converts 5 to 5.0
= 5.0/2.0 Now, automatic conversion takes over. The denominator 2 also gets converted to 2.0
= 2.5 The result of the expression 5.0/2.0 would then be a float value 2.5.
```

## Program 4.12 To Illustrate Automatic Conversion and Forcible Conversion

```
#include <iostream.h>
int main(void)
{
    int i = 10, j;
    float f = 8.5, g;
    j = f;
    cout << "j = " << j << endl;
    g = i;
    cout << "g = " << g << endl;
    j = 5 / 2;
    cout << "j = 5 / 2 = " << j << endl;
    j = 5.0 / 2;
    cout << "j = 5.0 / 2 = " << j << endl;
    g = 5 / 2;
    cout << "g = 5 / 2 = " << g << endl;
    g = 5.0 / 2;
    cout << "g = 5.0 / 2 = " << g << endl;
    g = (float) 5/2;
    cout << "(float)5 / 2 = " << g << endl;
    return 0;
}
```

Input-Output:
j = 8
g = 10
j = 5 / 2 = 2
j = 5.0 / 2 = 2
g = 5 / 2 = 2
g = 5.0 / 2 = 2.5
(float)5 / 2 = 2.5

## Explanation

In the assignment statement j = f; the source variable f is of type float and the target variable j is of int type so, the variable j would collect only the integral part of f.
In the assignment statement g = i; the source variable i is of int type and the target variable g is of float type so, the variable g would collect the value of i with fractions.
Upon execution of the statement j = 5 / 2;, the variable j would collect only 2 since both 5 and 2, and operands to / operator are integers. Upon execution of the statement j = 5.0/2, even though the RHS of the statement produces exact result of division 2.5, the variable j being of integer type could collect only 2. As a result of the execution of the statement g = 5 / 2;, the variable g is assigned 2.0. But upon execution of the statements g = 5.0/2 and g = (float) 5/2, the variable g could collect the exact result of division of 5 by 2.

In general, the following rules apply in sequence during the automatic conversion: Operands of type char or short int type are by default converted into int type. In an expression having two data items of different types

- If one of the operands is of long double type, the other will also be converted to long double. The result of the expression is of type long double.
- Otherwise, if one of the operands is of double type, the other will also be converted to double. The result of the expression is of type double.
- Otherwise, if one of the operands is of float type, the other will also be converted to float. The result of the expression is of type float.
- Otherwise, if one of the operands is of unsigned long int type, the other will also be converted to unsigned long int. The result of the expression is of type unsigned long int.
- Otherwise, if one of the operands is of unsigned int type and the other is of type long int then, there are two cases: (a) If unsigned can be converted into long int, the unsigned int is converted into long int and the result will also be of long int type. (b) Otherwise, both will be converted into unsigned long int and the result will also be of unsigned long int.
- Otherwise, if one of the operands is of long int type, the other will also be converted to long int. The result of the expression is of type long int.
- Otherwise, if one of the operands is of unsigned int type, the other will also be converted to unsigned int. The result of the expression is of type unsigned int.

## 4.14 Precedence Levels and Associativity among All the Operators

| Precedence | Operators | Associativity |
| :--- | :--- | :--- |
| 1. | :: | Left to right |
| 2. | -> . () [] postfix ++ postfix -- | Left to right |
| 3. | Prefix ++ prefix -- ! unary + unary - Unary * unary & (type) sizeof new delete ->* * | Right to left |
| 4. | * / % | Left to right |
| 5. | + - | Left to right |
| 6. | << >> | Left to right |
| 7. | < <= > >= | Left to right |
| 8. | == != | Left to right |
| 9. | & | Left to right |
| 10. | ^ | Left to right |
| 11. | \| | Left to right |
| 12. | && | Left to right |
| 13. | || | Left to right |
| 14. | ?: | Left to right |
| 15. | = += -= /= %= >>= <<= &= ^= \|= | Right to left |
| 16. | , comma | Left to right |
| 17. | , comma | Left to right |

## SUMMARY

- C++ provides a rich set of operators. They are categorized into different types depending on the operations they perform.
- The arithmetic operators include +, –, *, /, %, unary + and unary – and they perform arithmetic operations addition, subtraction, multiplication division, etc. over the operands.
- The relational operators include <, <=, >, >=, == and != and they are used to construct conditional expressions which, in turn, are used to change the flow of control of program execution.
- The logical operators include &&, || and ! and they are used to construct compound conditional expressions. && and || operate on two conditional expressions, whereas logical ! operates on a single conditional expression in their simplest forms.
- The increment (++) and decrement (––) operators are used to increment and decrement the values of variables by one respectively.
- The shorthand arithmetic assignment operators +=, –=, *=, /=, %= perform both arithmetic and assignment operations.
- The conditional operator ?: is the unusual operator available in C++ which operates on three operand expressions. It is normally used to achieve two-way decision-making.
- The bit-wise operators operate on only integers and they operate at bit level.

## REVIEW QUESTIONS

- 4.1 What is an operator?
- 4.2 C++ is rich in operators. Justify.
- 4.3 What is an arithmetic expression? Mention different types of arithmetic expressions.
- 4.4 What do you mean by the terms precedence and associativity?
- 4.5 Give an account of precedence and associativity of arithmetic operators.
- 4.6 Why do we use relational operators? List out them in C++.
- 4.7 What is a relational expression? Give an example.
- 4.8 Give an account of precedence and associativity of relational operators.
- 4.9 What is the significance of logical operators? List out logical operators in C++.
- 4.10 Explain the working of logical && operator.
- 4.11 Explain the working of logical || operator.
- 4.12 What is the use of logical ! operator?
- 4.13 Give an account of precedence and associativity of logical operators.
- 4.14 Differentiate between prefixing and suffixing ++ to a variable.
- 4.15 Give an account of shorthand arithmetic assignment operators.
- 4.16 Why do we use conditional operator? Why is it called a ternary operator?
