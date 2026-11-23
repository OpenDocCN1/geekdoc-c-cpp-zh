# FIGURE 17-1 Main module for the interpreter

```
/*
 * File: Interpreter.cpp
 *
 * This program simulates the top level of a programming language
 * interpreter. The program reads an expression, evaluates that
 * expression, and then displays the result.
 */

#include <iostream>
#include <string>
#include "evalstate.h"
#include "exp.h"
#include "parser.h"
#include "simpio.h"
#include "tokenscanner.h"

using namespace std;

/* Main program */

int main() {
   EvalState state;
   TokenScanner scanner;
   scanner.ignoreWhitespace();
   scanner.scanNumbers();
   while (true) {
      string line = getLine("=> ");
      if (line == "quit") break;
      scanner.setInput(line);
      Expression *exp = parseExp(scanner);
      int value = exp->eval(state);
      cout << value << endl;
      delete exp;
   }
   return 0;
}
```

As the sample run makes clear, the interpreter allows assignment to variables and adheres to C++'s precedence conventions by evaluating multiplication before addition.

The heart of the implementation is the **Expression** class which represents an arithmetic expression in a form that makes it easy to manipulate. At this point, however, you don't have a detailed sense of what the **Expression** class is or how it is represented. From its declaration, you know that the variable *exp* is a pointer to an **Expression** object, which means that any methods pertaining to the object to which *exp* points will use the -> operator rather than the . operator that appears when objects are used directly. Also, you can infer from the code that the **Expression** class has a method called **eval**, even though you don't know the