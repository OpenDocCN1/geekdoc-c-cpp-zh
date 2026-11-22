
The operators +=, -=, *=, /=, and %= are all valid; the operators ++ and -- are not. The assignment operators appear second in a compound assignment operator.

Similarly, C++ provides the **subtract and assign operator (-=)** for subtracting one value from another, the **multiply and assign operator (*=)** for multiplying one value by another, the **divide and assign operator (/=)** for dividing one value by another, and the **modulus and assign operator (%=)** for finding the modulus of a value. As with the ++ operator, you must not insert a space within the subtraction, multiplication, division, or modulus shortcut operators.

Be careful when using more complicated expressions to the right of compound assignment operators. The expression on the right is evaluated before the compound assignment operator executes. For example, a *= b + c is equivalent to a = a * (b + c), not a = a * b + c.

## INCREMENT AND DECREMENT OPERATORS

Another common programming task is to add 1 to a variable—for example, when keeping count of how many times an event has occurred. C++ provides four ways to add 1 to a variable, shown in the short program in Figure 2-5.

Each of the options shown in Figure 2-5 means “replace the current value of count with the value that is 1 more than count,” or simply **increment count**. The expression count = count + 1 uses no shortcuts. The expression count += 1 uses the add and assign operator. The expressions ++count and count++ use the **prefix increment operator** and the **postfix increment operator**, respectively. As you might expect, you can use two minus signs (--) before or after a variable to **decrement** it, or reduce it by 1.

```
#include<iostream>
using namespace std;
int main()
{
    int count = 0;
    count = count + 1; // count becomes 1
    count += 1; // count becomes 2
    ++count; // count becomes 3
    // This ++ is called a prefix increment operator
    count++; // count becomes 4
    // This ++ is called a postfix increment operator
    return 0;
}
```

Figure 2-5 Some sample selection statements within a C++ program

The prefix and postfix increment and decrement operators are examples of unary operators. **Unary operators** (as opposed to binary operators) are those that require only one operand; that is, they perform an operation on only one side of the operator.

Although the prefix and postfix increment operators each add 1 to a variable, there is a difference in how expressions that use them are evaluated. When an expression includes a prefix operator (as in ++count), the mathematical operation takes place before the expression is evaluated and used. For example, the following code segment gives count the value 7, which is then assigned to result, so result is also 7.

```
int count = 6;
int result = ++count;
cout << result; // result is 7
cout << count; // count is 7
```

When an expression includes a postfix operator (as in count++), the mathematical operation takes place after the expression is evaluated. For example, the following code segment gives the result variable the value 6. The value of the variable count is not increased until after it is evaluated, so count is evaluated as 6, is assigned to result, and then count increases to 7.

```
int count = 6;
int result = count++;
cout << result; // result is 6 because the assignment
// was made before count was incremented
cout << count; // count is 7 because count was incremented
// before the output took place
```

The difference between the results produced by the prefix and postfix operators can be subtle, but the outcome of a program can vary greatly depending on which increment operator you use in an expression. If you use either the prefix or postfix increment in a standalone statement that simply adds 1 to or subtracts 1 from a value, then it does not matter which one you use. However, if the incremented variable is used as part of another expression, then it matters whether the increment is prefix or postfix.

### TWO TRUTHS AND A LIE: SHORTCUT ARITHMETIC OPERATORS

- 1. If the value of x is 2, then the value of the expression x += 5 is 7.
- 2. If the value of y is 4, then the value of the expression y -= 14.
- 3. If the value of z is 6, then the value of the expression z += 6.

## OTHER UNARY OPERATORS

Besides the unary prefix and postfix increment and decrement operators, C++ supports several other unary operators, including +, -, and &.

When you use the + operator with two operands, it performs addition. When used alone in front of an operand, it becomes the **positive value operator**, indicating a positive value—one that is greater than zero. When you use the - operator with two operands, it performs subtraction. When used alone in front of an operand, it becomes the **negative value operator**, indicating reversing the sign, for example, turning a positive value to a negative value. The multiple meanings of + and – should not be surprising to you—they have the same multiple meanings in standard arithmetic. You understand which meaning of + or – is appropriate at any time based on the context. For example, you understand 14 – 8 to mean perform subtraction, and –12 to mean a negative number. The diverse meanings of + and – provide an example of polymorphism. In Chapter 1, you learned that object-oriented programs use polymorphism to carry out operations in a customized manner; the operators + and – carry out different processes depending on whether they are used with one or two operands. As you continue reading the book and learning about C++, you will create many polymorphic examples. For now, understand that polymorphism is not a complicated or difficult concept; in fact, you have been using + and – polymorphically since grammar school.

> The * operator is also polymorphic, although not in as obvious a manner as + and –. In C++, the * can be used with two operands for multiplication, but also can be used with a single operand to indicate a value stored in a variable that holds a memory address. You will learn about this use of * in Chapter 5.

Unlike + and –, which are used in the same ways in virtually every programming language, the address operator (&) is an interesting C++ unary operator that is not available for use in most other programming languages. When you use a variable name in a program, you refer to the contents stored in the memory address with that name. When you use & in front of a variable name, you refer to the memory address of that variable, rather than the contents of the variable. For example, although a variable named x might hold a value of 50, the memory address of x is essentially unpredictable—it is whatever memory address the compiler has assigned to x.

For example. Figure 2-6 shows a program in which two integer variables are declared and assigned values. The first cout statement displays their values as expected. The second cout statement uses the address operator with each variable to display their memory addresses. Figure 2-7 shows the output.

```
#include<iostream>
using namespace std;
int main()
{
    int x = 5;
    int y = 775;
    cout << "The value of x is " << x << endl;
    cout << "The value of y is " << y << endl;
    cout << "The address of x is " << &x << endl;
    cout << "The address of y is " << &y << endl;
    return 0;
}
```

Figure 2-6 Displaying the values and addresses of two variables

![](img/931ae0131a3043a96531f0f62c6ccd8c_86_0.png)

Figure 2-7 Output of program in Figure 2-6

The addresses in Figure 2-7 are displayed in hexadecimal format. The hexadecimal numbering system is a numbering system based on powers of 16. It uses 16 different digits—0 through 9 and A through F—so you use some letters mixed with the digits in the second line of output in Figure 2-7. By convention, programmers use the hexadecimal system to express computer memory address no matter what programming language they are using.

In the first output line in Figure 2-7, you can see the values of x and y. Even though you may not understand the numbering system that is used to display the memory addresses in the second output line in the figure, you can see that the two variables are stored at addresses that are close to each other in value—only the last character of the addresses differs. At this point in your study of C++, viewing the memory address of a variable is just a curiosity. You cannot alter the locations where the variables are declared, and although a program’s users are frequently interested in variables’ values, they very rarely are interested in the locations of those variables in memory. As you continue to study C++, you will find uses for the address operator, particularly when you study arrays and pointers in Chapter 5 and function parameter passing in Chapter 6.

In Chapter 1 you learned that any location where a value can be stored is an lvalue—that is, it is a value that can appear on the left in an assignment statement. The address of a variable is not an lvalue—that is, you cannot assign a value there. In other words, a statement such as &x = 123; is illegal.

Although the address of a single variable is unpredictable, when you discover the address of a field in a structure or class, you can predict the addresses of the other fields. Similarly, when you study array in Chapter 5 you will learn that once you know the address of one part of an array, you can predict the addresses of other parts of the same array.

![](img/931ae0131a3043a96531f0f62c6ccd8c_86_1.png)

### TWO TRUTHS AND A LIE: OTHER UNARY OPERATORS

- 1. Because + and – have different meaning based on context, they demonstrate polymorphism.
- 2. The address operator (&) is a C++ unary operator that is not available for use in most other programming languages.
- 3. You can assign a new value to the address of a variable when you want to change its memory location.

The false statement is #3. The memory address of a variable is surprisingly unchangeable—it is never reassigned when you want to change its memory location.

## EVALUATING BOOLEAN EXPRESSIONS

Determining the value of an arithmetic expression such as 2 + 3 * 4 is straightforward. However, C++ also evaluates many other expressions that have nothing to do with arithmetic, yet provide a numeric answer.
