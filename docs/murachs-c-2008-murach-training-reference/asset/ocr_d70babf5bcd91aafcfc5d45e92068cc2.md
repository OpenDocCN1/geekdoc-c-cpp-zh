# How to work with casting

As you develop C++ programs, you'll frequently need to convert data from one data type to another. To do that, you can sometimes use a technique called casting. Figure 4-6 illustrates how casting works. As you can see, C++ provides for two types of casting.

Implicit casts are performed automatically and typically are used to convert data with a less precise type to a more precise type. This is called a widening conversion because the resulting value is always wider than the original value, which means that all the original information is preserved. The first statement in this figure, for example, causes an int value to be converted to a double value. Similarly, the second statement causes a char value to be converted to an int value.

C++ will also perform an implicit cast on the values in an arithmetic expression if some of the values have more precise data types than other values. This is illustrated by the next three statements in this figure. Here, the variables a, b, and c are used in an arithmetic expression. Notice that a is declared with the double data type, while b and c are declared with the int data type. Because of that, both b and c will be converted to double values when this expression is evaluated.

A narrowing conversion is one that casts data from a more precise type to a less precise type. With this type of conversion, the less precise data type may not be wide enough to hold the original value. In that case, some of the information may be lost.

Like widening conversions, C++ can also perform narrowing conversions automatically. In most cases, though, you'll want to use an explicit cast to indicate the possibility of losing precision. To perform an explicit cast, you code the data type in parentheses before the variable that you want to convert. This is illustrated by the first example in this figure that performs an explicit cast. Here, a double value of 93.75 is cast to an int value of 93. Notice here that the double value is truncated rather than rounded.

When you use explicit casting in an arithmetic expression, the casting is done before the arithmetic operations. This is illustrated by the last two examples of explicit casts. In the last example, two integer types are cast to double types before the division is done so the result will have decimal places if they are needed. Without explicit casting, the expression would return an integer value that would then be cast to a double.

Although you typically cast between numeric data types, you should know that you can also cast between the int and char types as well as the int and wchar_t types. That's because every char and wchar_t type corresponds to an int value.