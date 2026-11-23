
An expression is then either of the following:

- A term
- Two expressions separated by an operator

This informal definition can be translated directly into the following grammar, presented in what programmers call BNF, which stands for Backus-Naur Form after its inventors John Backus and Peter Naur:

```
E → T
E → E op E

T → integer
T → identifier
T → ( E )
```

In the grammar, uppercase letters like E and T are called nonterminal symbols and stand for an abstract linguistic class, such as an expression or a term. The specific punctuation marks and the italicized words represent the terminal symbols, which are those that appear in the token stream. Explicit terminal symbols, such as the parentheses in the last rule, must appear in the input exactly as written. The italicized words represent placeholders for tokens that fit their general description. Thus, the notation integer stands for any string of digits returned by the scanner as a token. Each terminal corresponds to exactly one token in the scanner stream. Nonterminals typically correspond to an entire sequence of tokens.

Like the informal rules for defining expressions presented in the section on “A recursive definition of expressions” earlier in the chapter, grammars can be used to generate parse trees. Just like those rules, this grammar is ambiguous as written and can generate several different parse trees for the same sequence of tokens. Once again, the problem is that the grammar does not take into account the precedence of the operators and is therefore not immediately useful in constructing a parser.

## Parsing without precedence

Before considering how it might be possible to add precedence to the grammar, it helps to think about circumventing this problem in a simpler way. What if there were no precedence in the language? Would that make parsing easier? Throwing away precedence is not as crazy an idea as it might seem. In the 1960s, Ken Iverson designed a language called APL (an abbreviation for A Programming Language). Instead of using standard rules of precedence, APL operators all have equal precedence and are executed in strictly right-to-left order. Thus, the expression

```
2 * x + y
```

is interpreted in APL as if it had been written

```
2 * (x + y)
```

This precedence rule, which is called Iversonian precedence after its inventor, runs counter to the conventional mathematical interpretation, at least in this case. To recover the conventional meaning in APL, you would have to write

```
(2 * x) + y
```

The problem of parsing turns out to be much easier for languages that use Iversonian precedence, mostly because the grammar for expressions can be written in a form that is both unambiguous and simple to parse:

```
E → T       T → integer
E → T op E  T → identifier
            T → ( E )
```

This grammar is almost the same as the ambiguous grammar presented in the preceding section. The only difference is the rule

```
E → T op E
```

which specifies that the left-hand operand to any operator must be a simple term.

Writing a parser based on the Iversonian expression grammar requires little more than a direct translation of the grammar into code. For each of the nonterminal symbols, you write a function that follows the structure of the grammar. For example, the task of reading an expression is assigned to a function called readE, whose structure follows the rules for expressions. To parse either of the two expression forms, the readE function must first call the function readT to read a term and then check to see whether the next token is an operator. If it is, readE calls itself recursively to read the expression following the operator and creates a compound expression node from the parts. If the token is not an operator, readE calls saveToken to put that token back in the input being scanned where it will be read at a higher level of the recursive structure. In much the same way, the readT function implements the rules in the grammar that define a term. The code for readT begins by reading a token and determining whether it represents an integer, an identifier, or a parenthesized expression. If it does, readT returns the corresponding expression. If the token does not correspond to any of these possibilities, the expression is illegal.

Parsers that are structured as a collection of functions that call themselves recursively in a fashion guided by a grammar are called recursive-descent parsers. The readE and readT functions for a recursive-descent parser for expressions with Iversonian precedence appears in Figure 17-8. The isOperator function simply checks to see if its argument is one of the defined operators.

![](img/0b1a45d6f24e03accf8c3b950de16661_762_0.png)

## Adding precedence to the parser

Although the Iversonian parser presented in the preceding section illustrates the techniques of recursive-descent parsing, it is a bit unsatisfying that it doesn't interpret expressions in the traditional way. Unfortunately, writing an unambiguous grammar that supports conventional mathematical precedence is beyond the scope of this text. Nevertheless, you can incorporate the notion of precedence explicitly into the design of the recursive-descent parser.

As a start, you can define the precedence of the operators by writing a function that returns a numeric precedence for each of the legal operators, as follows:

```
int precedence(string token) {
    if (token == "") return 1;
    if (token == "+" || token == "-") return 2;
    if (token == "*" || token == "/") return 3;
    return 0;
}
```

Once you have assigned precedence values to each of the operators, you can then extend the definition of readE so that it takes the current precedence level as an argument. As long as the precedence of the operators it encounters is greater than the current precedence, readE can create the appropriate compound expression node and then loop back to check the next operator. When readE encounters the end of the input or an operator whose precedence is less than or equal to the precedence at this level, it simply returns to the next higher level, where the prevailing precedence is lower. The code for the revised readE function therefore looks like this:

```
Expression *readE(TokenScanner & scanner, int prec) {
    Expression *exp = readT(scanner);
    string token;
    while (true) {
        token = scanner.nextToken();
        int newPrec = getPrecedence(token);
        if (newPrec <= prec) break;
        Expression *rhs = readE(scanner, newPrec);
        exp = new CompoundExp(token, exp, rhs);
    }
    scanner.saveToken(token);
    return exp;
}
```

The complete code for the parser.cpp module appears in Figure 17-9. The parser.h interface is not listed but exports each of the functions in parser.cpp.

## FIGURE 17.9 Implementation of the parser module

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
