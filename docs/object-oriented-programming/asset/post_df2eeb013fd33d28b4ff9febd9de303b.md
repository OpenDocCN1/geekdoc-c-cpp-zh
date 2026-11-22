
The value of pi is 3.14159

In Listing 25, you first declare a pointer variable of the double datatype and then allocate memory to the variable by using the new operator. Next, the if statement checks if the pi variable is null. If it is, then the program is terminated. Otherwise, the pi variable is initialized with the 3.14159 value and the value is displayed. Finally, the delete operator is used to release the memory allocated to the pi variable.

After discussing various types of operators in C++, let's now discuss about operator precedence in the next subsection.

## Operator Precedence in C++

The precedence of operators represents the sequence in which a compiler will execute the operators. Listing 26 demonstrates the concept of operator precedence in the OperatorPreEx.cpp file (you can find the OperatorPreEx.cpp file on the CD in the code/chapter 2 folder):

- Listing 26: Showing the Operator Precedence

```
#include <iostream.h>
int main()
{
    double value;
    value= 12 + 24 / 6;
    cout << "The value= " << value << endl;
    return 0;
}
```

Output:
The value = 16

In Listing 26, two numbers 12 and 24 are added and then the sum is divided by 6 to get 36 / 6 = 6. However, the output of the Listing 26 is not as per our expectation. In fact, C++ sets up a very clear precedence of operators, which means that if it finds two operators at the same level in statement (that is, not enclosed in parentheses or braces), it will execute the operator with the higher precedence first. In Listing 26, the / operator has higher precedence than the + operator, so first, 24 is divided by 6; next, the result 4 is added to 12, which gives the value as 16. To get the desired result, you have to indicate the compiler about the order in which the operators have to be evaluated. For this purpose, you can use parentheses to group the operations you want to execute first.

Listing 27 shows the use of parenthesis, to produce the desired output, in the ParenthesesEx.cpp file (you can find the ParenthesesEx.cpp file on the CD in the code/chapter 2 folder):

- Listing 27: Using Parentheses

```
#include <iostream.h>
int main()
{
    double value;
    value = (12 + 24) / 6;
    cout << "The value = " << value << endl;
    return 0;
}
```

Output:
The value = 6

In Listing 27, the parenthesis around 12 + 24 ensures that the addition operation is performed first and thereafter, their sum is divided by 6.

Table 13 explains the C++ operator precedence in groups from the highest to the lowest (the operators in each group have the same precedence):

| Operator | Meaning |
| :--- | :--- |
| :: | Scope Resolution |
| . | Member selection (object) |
| -> | Member selection (pointer) |
| ++ | Postfix increment |
| -- | Postfix decrement |
| [] | Array subscript |
| () | Function call |
| () | Conversion |
| typeid() | type name |
| const_cast | Type cast ( conversion) |
| dynamic_cast | Type cast ( conversion) |
| reinterpret_cast | Type cast ( conversion) |
| static_cast | Type cast ( conversion) |
| sizeof | Size of object |
| sizeof | Size of type |
| ++ | Prefix increment |
| -- | Prefix decrement |
| (type) | Type cast ( conversion) |
| new | Allocate object |
| new [] | Allocate array |
| delete | Deallocate object |
| delete[] | Deallocate array |
| * | Dereference |
| & | Address-of |
| + | Unary plus |
| - | Arithmetic negation (unary) |
| ! | Logical Not |
| ~ | Bitwise complement |
| .* | Apply pointer to class member (objects) |
| ->* | Dereference pointer to class member |
| * | Multiplication |
| / | Division |
| % | Remainder (modulus) |
| + | Addition |
| - | Subtraction |
| << | Left shift |
| >> | Right shift |
| < | Less than |
| > | Greater than |
| <= | Less than equal to |
| >= | Greater than equal to |
| == | Equality |
| != | Inequality |
| & | Bitwise AND |
| ^ | Bitwise exclusive OR |
| | | Bitwise OR |
| && | Logical AND |
| || | Logical OR |
| e1?e2:e3 | Ternary operator |
| = | Assignment |
| *= | Multiplication assignment |
| /= | Division assignment |
| %= | Modulus assignment |
| += | Addition assignment |
| -= | Subtraction assignment |
| <<= | Left shift assignment |
| >>= | Right shift assignment |
| &= | Bitwise AND assignment |
| |= | Bitwise inclusive OR assignment |
| ^= | Bitwise exclusive OR assignment |
| throw | Throw an exception |
| , | Comma |

After discussing operator precedence in C++, let's now focus on the associativity of operators which is important to completely understand the evaluation of operators in a statement.

## Operator Associativity

Operators are associated in an expression either on the left or right of the expression; in C++, this is called associativity. When several operators of the same level are used in an expression, then the C++ compiler executes the operators on the basis of their associativity. For example, as multiplication and division operators, having same precedence, associate from left to right, therefore in the expression 12 / 6 * 4, the C++ compiler will apply the left hand operator first which is /. Table 14 discusses the associativity of all the operators in the C++ language:

| Operator | Meaning | Associativity |
|---|---|---|
| :: | Scope Resolution | None |
| .* | Member selection (object) | Left to right |
| -> | Member selection (pointer) | Left to right |
| ++ | Postfix increment | None |
| -- | Postfix decrement | None |
| [] | Array subscript | Left to right |
| () | Function call | Left to right |
| ( ) | Conversion | None |
| typeid() | type name | None |
| const_cast | Type cast ( conversion) | None |
| dynamic_cast | Type cast ( conversion) | None |
| reinterpret_cast | Type cast ( conversion) | None |
| static_cast | Type cast ( conversion) | None |
| sizeof | Size of object | None |
| sizeof | Size of type | None |
| ++ | Prefix increment | None |
| -- | Prefix decrement | None |
| (type) | Type cast ( conversion) | Right to left |
| new | Allocate object | None |
| new [] | Allocate array | None |
| delete | Deallocate object | None |
| delete[] | Deallocate array | None |
| * | Dereference | None |
| & | Address-of | None |
| + | Unary plus | None |
| - | Arithmetic negation (unary) | None |
| ! | Logical Not | None |
| ~ | Bitwise complement | None |
| .* | Apply pointer to class member (objects) | Left to right |
| ->* | Dereference pointer to class member | Left to right |
| * | Multiplication | Left to right |
| / | Division | Left to right |
| % | Remainder (modulus) | Left to right |
| + | Addition | Left to right |
| - | Subtraction | Left to right |
| << | Left shift | Left to right |
| >> | Right shift | Left to right |
| < | Less than | Left to right |
| > | Greater than | Left to right |
| <= | Less than equal to | Left to right |
| >= | Greater than equal to | Left to right |
| == | Equality | Left to right |
| != | Inequality | Left to right |
| & | Bitwise AND | Left to right |
| ^ | Bitwise exclusive OR | Left to right |
| | | Bitwise OR | Left to right |
| && | Logical AND | Left to right |
| || | Logical OR | Left to right |
| e1?e2:e3 | Ternary operator | Right to left |
| = | Assignment | Right to left |
| *= | Multiplication assignment | Right to left |
| /= | Division assignment | Right to left |
| %= | Modulus assignment | Right to left |
| += | Addition assignment | Right to left |
| -= | Subtraction assignment | Right to left |
| <<= | Left shift assignment | Right to left |
| >>= | Right shift assignment | Right to left |
| &= | Bitwise AND assignment | Right to left |
| |= | Bitwise inclusive OR assignment | Right to left |
| ^= | Bitwise exclusive OR assignment | Right to left |
| throw | Throw an exception | None |
| , | Comma | Left to right |

Let's take an example to explain you the concept of operator associativity. Consider the following code snippet:

```
double value;
value = 6*2 / 6;
cout << "The value = " << value << endl;
```

On execution of the code provided in the preceding code snippet, the result produced is 2 as the C++ compiler first multiplies 6 with 2 and then divides the resultant value by 6 that works from left to right.

After learning the concepts of operators in depth, let's learn about operator overloading in C++ in the next section.

## Operator Overloading

The concept of overloading a function or a constructor can be applied to operators as well. Operator overloading refers to provide additional meaning or functionalities to normal operators when they are applied to user-defined data types, such as structures and classes. The compiler identifies an overloaded operator itself when it (the compiler) finds the data type of the operand is a user-defined data type. If the data type of the operand is a built-in data type, then the compiler performs the normal operations. For example, consider the following code snippet:

```
z = x + y;
```

In the preceding code snippet, the operation of addition (+) is valid if x, y, and z are instances of built-in data types. However, you can use the objects of a class in place of these built-in data types. This means that the + operator with the objects of a class is also valid. Operator overloading is one of the nicest features of C++, as it enables you to make the standard operators, such as +, -, >, <, ++ to work with objects of your own classes.

An operator can be overloaded by defining a function for it. The function for the operator is declared by using the `operator` keyword. The syntax to overload an operator is as follows:
