of 3.2 / 2 is 1.6. When at least one of the operands in division is a floating-point value, then the result is floating point, and the fractional part is not lost.

An expression such as 3.2 * 2 is a mixed expression—one in which the operands have different data types. When you mix data types in a binary arithmetic expression, the values on each side of the arithmetic operator are temporarily converted to a unifying type—the data type of the value that occupies more memory and to which all the types in the expression are converted. The result is then calculated to be the unifying type. In binary arithmetic expressions, the order of precedence of unifying types from highest to lowest is as follows:

+   long double
+   double
+   float
+   unsigned long
+   long
+   unsigned int
+   int
+   short
+   char

For example, any binary arithmetic expression that contains a double and an int results in a double, and any binary arithmetic expression that contains a float and an int (and no other data types) results in a float. Figure 2-3 shows some arithmetic examples and explains the computed results that are output in Figure 2-4.

```
#include<iostream>
// Using arithmetic expressions
// Note that a, b, c, and so on are not very
// descriptive variable names
// They are used here simply to hold values
using namespace std;
int main()
{
   int a = 2, b = 4, c = 10, intResult;
   double d = 2.0, e = 4.4, f = 12.8, doubleResult;
   float g = 2.0f, h = 4.4f, i = 12.8f, floatResult;
   intResult = a + b;
   cout << intResult << endl;
      // result is 6, an int
      // because both operands are int
   intResult = a * b;
   cout << intResult << endl;
      // result is 8, an int
      // because both operands are int
   intResult = a / b;
   cout << intResult << endl;
      // result is 5, an int
      // because both operands are int
```

Figure 2-3 The resulting values of some arithmetic expressions (continued)