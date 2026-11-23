# FIGURE 17.9 Implementation of the parser module

```
/*
 * File: parser.cpp
 * *
 * Implements the parser.h interface.
 */
#include <iostream>
#include <string>
#include "error.h"
#include "exp.h"
#include "parser.h"
#include "strlib.h"
#include "tokenscanner.h"
using namespace std;

/*
 * Implementation notes: parseExp
 * *
 * This code just reads an expression and then checks for extra tokens.
 */
Expression *parseExp(TokenScanner & scanner) {
    Expression *exp = readE(scanner, 0);
    if (scanner.hasMoreTokens()) {
        error("parseExp: Found extra token: " + scanner.nextToken());
    }
    return exp;
}

/*
 * Implementation notes: readE
 * *
 * Usage: exp = readE(scanner, prec);
 * *
 * This version of readE uses precedence to resolve the ambiguity in
 * the grammar. At each recursive level, the parser reads operators and
 * subexpressions until it finds an operator whose precedence is greater
 * than the prevailing one. When a higher-precedence operator is found,
 * readE calls itself recursively to read in that subexpression as a unit.
 */
Expression *readE(TokenScanner & scanner, int prec) {
    Expression *exp = readT(scanner);
    string token;
    while (true) {
        token = scanner.nextToken();
        int newPrec = precedence(token);
        if (newPrec <= prec) break;
        Expression *rhs = readE(scanner, newPrec);
        exp = new CompoundExp(token, exp, rhs);
    }
    scanner.saveToken(token);
    return exp;
}
```