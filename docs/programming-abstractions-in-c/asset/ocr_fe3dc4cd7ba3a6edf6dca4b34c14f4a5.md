# FIGURE 5-4 Program to implement a simple RPN calculator

```
```cpp
/* File: RPNCalculator.cpp
 * This program simulates an electronic calculator that uses
 * reverse Polish notation, in which the operators come after
 * the operands to which they apply. Information for users
 * of this application appears in the helpCommand function.
 */
#include <iostream>
#include <cctype>
#include <string>
#include "error.h"
#include "stack.h"
#include "strlib.h"
using namespace std;

/* Function prototypes */
void applyOperator(char op, Stack<double> & operandStack);
void helpCommand();

/* Main program */
int main() {
    cout << "RPN Calculator Simulation (type H for help)" << endl;
    Stack<double> operandStack;
    while (true) {
        cout << "> ";
        string line;
        getline(cin, line);
        if (line.length() == 0) line = "Q";
        char ch = toupper(line[0]);
        if (ch == 'Q') {
            break;
        } else if (ch == 'C') {
            operandStack.clear();
        } else if (ch == 'H') {
            helpCommand();
        } else if (isdigit(ch)) {
            operandStack.push(stringToReal(line));
        } else {
            applyOperator(ch, operandStack);
        }
    }
    return 0;
}
```
```