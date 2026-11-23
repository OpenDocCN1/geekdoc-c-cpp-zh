
FIGURE 17-9 Implementation of the parser module (continued)

```
*
 * Implementation notes: readT
 * --------------------------
 * This function scans a term, which is either an integer, an identifier,
 * or a parenthesized subexpression.
 */

Expression *readT(TokenScanner & scanner) {
   string token = scanner.nextToken();
   TokenType type = scanner.getTokenType(token);
   if (type == WORD) return new IdentifierExp(token);
   if (type == NUMBER) return new ConstantExp(stringToInteger(token));
   if (token != "(") error("Illegal term in expression");
   Expression *exp = readE(scanner, 0);
   if (scanner.nextToken() != ")") {
      error("Unbalanced parentheses in expression");
   }
   return exp;
}

/*
 * Implementation notes: precedence
 * --------------------------------
 * This function checks the token against each of the defined operators
 * and returns the appropriate precedence value.
 */

int precedence(string token) {
   if (token == "=") return 1;
   if (token == "+" || token == "-") return 2;
   if (token == "*" || token == "/") return 3;
   return 0;
}
```

## Summary

- The conventional tools for implementing programming languages fall into two classes: compilers and interpreters. Compilers translate source code into a set of instructions that can be executed directly by the hardware. Interpreters do not actually produce machine-executable code but instead achieve the same effect by executing the operations directly, as the source program is translated.

- A typical interpreter system operates by repeatedly reading an expression from the user, evaluating it, and displaying the result. This approach is called a read-eval-print loop.

- Expressions have a fundamentally recursive structure. There are simple expressions, which consist of constants and variable names. More complex expressions are created by combining simpler subexpressions into larger units, forming a hierarchical structure that can easily be represented as a tree.

- If you define expressions in their most straightforward recursive form, those involving multiple operators may be ambiguous in the sense that you can come up with several interpretations that are consistent with the basic form. Despite the ambiguity of the expression itself, the trees for the different interpretations are distinct, which means that ambiguity is a property of the written form of the expression and not its internal representation.

- It is easy to define a class to represent nodes in expression trees. The corresponding implementation, however, must support multiple representations to account for the fact that there are several different kinds of expressions. C++ inheritance can be used to define several subclasses that encompass the various possibilities.

- The process of reading an expression from the user can be divided into the phases of input, lexical analysis, and parsing. The input phase is the simplest and consists of reading a string from the user. Lexical analysis involves breaking a string into component tokens in the way that the token scanner abstraction in Chapter 6 does. Parsing consists of translating the collection of tokens returned from the lexical analysis phase into its internal representation, following a set of syntactic rules called a grammar.

- For many grammars, it is possible to solve the parsing problem using a strategy called recursive descent. In a recursive-descent parser, the rules of the grammar are encoded as a set of mutually recursive functions.

- Once parsed, expression trees can be manipulated recursively in much the same way as the trees in Chapter 16. In the context of the interpreter, one of the most important operations is evaluating an expression tree, which consists of walking the tree recursively to determine its value.

## Review questions

- 1. What is the difference between an interpreter and a compiler?
- 2. What is a read-eval-print loop?
- 3. What are the three phases involved in reading an expression?
- 4. State the recursive definition for an arithmetic expression as given in this chapter.
- 5. Identify which of the following lines constitutes an expression according to the definition used in this chapter:
  a. (((()))
  b. 2x + 3y
  c. x - (y * (x / y))
  d. -y
  e. x = (y = 2 * x - 3 * y)
  f. 10 - 9 + 8 / 7 * 6 - 5 + 4 * 3 / 2 - 1
- 6. For each of the legal expressions in the preceding question, draw a parse tree that reflects the standard precedence assumptions of mathematics.
- 7. Of the legal expressions in question 5, which ones are ambiguous with respect to the simple recursive definition of expressions?
- 8. What are the differences between parse trees and expression trees?
- 9. What are the three types of expressions that can occur in an expression tree?
- 10. True or false: The methods in the `exp.h` interface do not work with `Expression` objects directly but instead use pointers to `Expression` objects.
- 11. What are the public methods of the `Expression` class?
- 12. In your own words, describe the effect of the `virtual` keyword.
- 13. What is a pure virtual method? Why is such a construct useful?
- 14. What is an abstract class? Is it possible for an abstract class to have public methods?
- 15. Using Figure 17-6 as a model, draw a complete structure diagram for the following expression:
  `y = (x + 1) / (x - 2)`
- 16. Why are grammars useful in translating programming languages?
- 17. What do the letters in BNF stand for?
- 18. In a grammar, what is the difference between a terminal symbol and a nonterminal symbol?
- 19. What is the value of the following expression if parsed using Iversonian precedence:
  1 + 4 * 3 / 2 - 1
- 20. What is the value of the expression in the preceding question if parsed using standard mathematical precedence?
- 21. What is a recursive-descent parser?
- 22. What is the significance of the second argument to the `readE` function in the precedence-based implementation of the parser?
- 23. If you look at the definition of `readT` in Figure 15-8, you will see that the function body does not contain any calls to `readT`. Is `readT` a recursive function?
- 24. Why is the `=` operator handled specially in the `eval` method for the `CompoundExp` subclass?

## Exercises

- 1. Make all the necessary changes to the interpreter program to add the operator %, which returns the remainder of its arguments as in C++. The precedence of % is the same as that for * and /.
- 2. Make the changes you would need to have the interpreter work with values of type double instead of type int.
- 3. Once you have finished implementing the change from int to double described in the previous exercise, extend the interpreter so that it supports simple mathematical functions, each of which takes an argument of type double and returns a double result. This change requires several extensions to the existing framework, including the following:

  - The expression structure defined in exp.h will need a new expression subclass that corresponds to a function call on a single argument.
  - The parser module will need to include a new grammatical rule for expressions that represents a function call with a single argument.
  - The evaluator implemented in exp.cpp will need to implement some mechanism to apply the appropriate mathematical function given its name.

Your implementation should allow functions to be combined and nested just as they can be in a programming language. For example, if your interpreter defines the functions `sqrt`, `sin`, and `cos`, your program should be able to produce the following sample run:

```
Interpreter
>> sqrt(2)
1.41421
>> sqrt( sqrt( sqrt(256) ))
2
>> cos(0)
1
>> PI = 3.14159265358
3.14159
>> sin(PI / 2)
>> sin( PI / 6)
0.5
>> x = 5
5
>> y = 12
12
>> sqrt( x * x + y * y )
13
```

- 4. In mathematics, there are several common procedures that require you to replace all instances of a variable in a formula with some other variable. Working entirely as a client of the `exp.h` interface, write a function

```
Expression *changeVariable(Expression *exp,
string oldName,
string newName);
```

that returns a new expression which is the same as `exp` except that every occurrence of the identifier `oldName` is replaced with `newName`. For example, if `exp` is the expression

![](img/0b1a45d6f24e03accf8c3b950de16661_769_0.png)

calling

```
Expression *newExp = changeVariable(exp, "x", "y");
```

will assign the following expression tree to `newExp`:
