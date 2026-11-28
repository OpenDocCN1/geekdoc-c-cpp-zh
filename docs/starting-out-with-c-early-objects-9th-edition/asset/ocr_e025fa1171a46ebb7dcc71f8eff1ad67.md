recursively apply this strategy to the subexpressions (the operands of the outermost operator). Continue this until all subexpressions have been converted to prefix. Here is an example of this process:

+   1. Original infix expression is (x + 23) * y.
+   2. Place the outermost operator before its operands to give the result * (x + 23) y.
+   3. Recursively apply the same strategy to the inner subexpression x + 23 by placing + before x and 23 to give the result * + x 23 y.
+   4. Recursively apply the strategy to x, 23, and y. However, these are all base cases so they remain unchanged. The procedure terminates with the result * + x 23 y.

Having gained some practice working with prefix expressions, let’s write a program that reads in prefix expressions, evaluates them, and prints the results. We assume that the prefix expressions contain no variables.

We use a recursive strategy. The base case is when the prefix expression is a single number. In that case, we just read the number and return its value. A prefix expression that is not a single number must consist of an operator followed by two prefix expressions. To evaluate such an expression, we read and store the operator, recursively evaluate the two prefix expressions to get two results, and then apply the operator to the two results. The recursive function prefixExpr() shown in Program 14-11 implements this strategy.

The prefixExpr() function uses the peek() member function of the istream class to skip whitespace and locate the beginning of the prefix expression. The peek() function returns the next available character from the stream without actually reading it and removing it from the stream. We use peek() to ensure that we do not skip a character that is part of the expression while we are skipping leading whitespace. We also use the peek() function to check if the first nonspace character is a digit: If it is, we know the prefix expression is a number, and we read it using the extraction operator in line 50:

```
exprStream >> number;
```

A nonspace character that begins a prefix expression but is not a digit must be an operator. In that case, we read the character using the get() member function in line 42:

```
ch = exprStream.get();
```

The main function of this program just reads one line at a time, transforms the string retrieved into an istringstream object, and calls the prefixExpr() function. The user can enter multiple infix expressions with each expression being entered on its own line. The program terminates when the user enters a blank line.

# Program 14-11

```
// This program evaluates prefix expressions.
#include <stdlib.h>
#include <string>
#include <sstream>
#include <iostream>
using namespace std;

int prefixExpr(istream &exprStream); //Prototype

int main()
```