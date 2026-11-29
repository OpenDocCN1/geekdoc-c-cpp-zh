
Note that /* style comments do not nest. For example:

```
/*
    remove expensive check
    if (check(p,q)) error("bad p q") /* should never happen */
*/
```

This nesting should give an error for an unmatched final */.

### 9.8 Advice

- [1] Don't declare a variable until you have a value to initialize it with; §9.3, §9.4.3, §9.5.2.
- [2] Prefer a switch-statement to an if-statement when there is a choice; §9.4.2.
- [3] Prefer a range-for-statement to a for-statement when there is a choice; §9.5.1.
- [4] Prefer a for-statement to a while-statement when there is an obvious loop variable; §9.5.2.
- [5] Prefer a while-statement to a for-statement when there is no obvious loop variable; §9.5.3.
- [6] Avoid do-statements; §9.5.
- [7] Avoid goto; §9.6.
- [8] Keep comments crisp; §9.7.
- [9] Don't say in comments what can be clearly stated in code; §9.7.
- [10] State intent in comments; §9.7.
- [11] Maintain a consistent indentation style; §9.7.

## Expressions

> Programming is like sex:
> It may give some concrete results,
> but that is not why we do it.
> – apologies to Richard Feynman

- Introduction
- A Desk Calculator
  - The Parser; Input; Low-Level Input; Error Handling; The Driver; Headers; Command-Line Arguments; A Note on Style
- Operator Summary
  - Results; Order of Evaluation; Operator Precedence; Temporary Objects
- Constant Expressions
  - Symbolic Constants; consts in Constant Expressions; Literal Types; Reference Arguments; Address Constant Expressions
- Implicit Type Conversion
  - Promotions; Conversions; Usual Arithmetic Conversions
- Advice

### 10.1 Introduction

This chapter discusses expressions in some detail. In C++, an assignment is an expression, a function call is an expression, the construction of an object is an expression, and so are many other operations that go beyond conventional arithmetic expression evaluation. To give an impression of how expressions are used and to show them in context, I first present a small complete program, a simple “desk calculator.” Next, the complete set of operators is listed and their meaning for built-in types is briefly outlined. The operators that require more extensive explanation are discussed in Chapter 11.

### 10.2 A Desk Calculator

Consider a simple desk calculator program that provides the four standard arithmetic operations as
infix operators on floating-point numbers. The user can also define variables. For example, given
the input

```
r = 2.5
area = pi * r * r
```

(pi is predefined) the calculator program will write

```
2.5
19.635
```

where 2.5 is the result of the first line of input and **19.635** is the result of the second.

The calculator consists of four main parts: a parser, an input function, a symbol table, and a
driver. Actually, it is a miniature compiler in which the parser does the syntactic analysis, the input
function handles input and lexical analysis, the symbol table holds permanent information, and the
driver handles initialization, output, and errors. We could add many features to this calculator to
make it more useful, but the code is long enough as it is, and most features would just add code
without providing additional insight into the use of C++.

### 10.2.1 The Parser

Here is a grammar for the language accepted by the calculator:

```
program:
    end
    expr_list end

expr_list:
    expression print           // print is newline or semicolon
    expression print expr_list

expression:
    expression + term
    expression - term
    term

term:
    term / primary
    term * primary
    primary

primary:
    number                     // number is a floating-point literal
    name                       // name is an identifier
    name = expression
    - primary
    ( expression )
```

In other words, a program is a sequence of expressions separated by semicolons. The basic units of an expression are numbers, names, and the operators *, /, +, – (both unary and binary), and = (assignment). Names need not be declared before use.

I use a style of syntax analysis called recursive descent; it is a popular and straightforward top-down technique. In a language such as C++, in which function calls are relatively cheap, it is also efficient. For each production in the grammar, there is a function that calls other functions. Terminal symbols (for example, end, number, +, and –) are recognized by a lexical analyzer and non-terminal symbols are recognized by the syntax analyzer functions, expr(), term(), and prim(). As soon as both operands of a (sub)expression are known, the expression is evaluated; in a real compiler, code could be generated at this point.

For input, the parser uses a Token_stream that encapsulates the reading of characters and their composition into Tokens. That is, a Token_stream “tokenizes”: it turns streams of characters, such as 123.45, into Tokens. A Token is a (kind-of-token,value) pair, such as (number,123.45), where the 123.45 has been turned into a floating point value. The main parts of the parser need only to know the name of the Token_stream, ts, and how to get Tokens from it. To read the next Token, it calls ts.get(). To get the most recently read Token (the “current token”), it calls ts.current(). In addition to providing tokenizing, the Token_stream hides the actual source of the characters. We’ll see that they can come directly from a user typing to cin, from a program command line, or from any other input stream (§10.2.7).

The definition of Token looks like this:

```
enum class Kind : char {
    name, number, end,
    plus='+', minus='-', mul='*', div='/', print=';', assign='=', lp='(', rp=')'
};
```

```
struct Token {
    Kind kind;
    string string_value;
    double number_value;
};
```

Representing each token by the integer value of its character is convenient and efficient and can be a help to people using debuggers. This works as long as no character used as input has a value used as an enumerator – and no current character set I know of has a printing character with a single-digit integer value.

The interface to Token_stream looks like this:

```
class Token_stream {
public:
    Token get(); // read and return next token
    const Token& current(); // most recently read token
    ...
};
```

The implementation is presented in §10.2.2.

Each parser function takes a bool (§6.2.2) argument, called get, indicating whether the function needs to call Token_stream::get() to get the next token. Each parser function evaluates “its” expression and returns the value. The function expr() handles addition and subtraction. It consists of a single loop that looks for terms to add or subtract:

```
double expr(bool get)    // add and subtract
{
    double left = term(get);
    for (;;) {            // "forever"
        switch (ts.current().kind) {
        case Kind::plus:
            left += term(true);
            break;
        case Kind::minus:
            left -= term(true);
            break;
        default:
            return left;
        }
    }
}
```

This function really does not do much itself. In a manner typical of higher-level functions in a large program, it calls other functions to do the work.

The switch-statement (§2.2.4, §9.4.2) tests the value of its condition, which is supplied in parentheses after the switch keyword, against a set of constants. The break-statements are used to exit the switch-statement. If the value tested does not match any case label, the default is chosen. The programmer need not provide a default.

Note that an expression such as 2-3-44 is evaluated as (2-3)-44, as specified in the grammar.

The curious notation for(;;) is a way to specify an infinite loop; you could pronounce it “forever” (§9.5); while(true) is an alternative. The switch-statement is executed repeatedly until something different from + and – is found, and then the return-statement in the default case is executed.

The operators += and -= are used to handle the addition and subtraction; left+left+term(true) and left=left-term(true) could have been used without changing the meaning of the program. However, left+=term(true) and left-=term(true) are not only shorter but also express the intended operation directly. Each assignment operator is a separate lexical token, so a + = 1; is a syntax error because of the space between the + and the =.

C++ provides assignment operators for the binary operators:

+ - * / % & | ^ << >>

so that the following assignment operators are possible:

= += -= *= /= %= &= |= ^= <<= >>=

The % is the modulo, or remainder, operator; &, |, and ^ are the bitwise logical operators and, or, and exclusive or; << and >> are the left shift and right shift operators; §10.3 summarizes the operators and their meanings. For a binary operator @ applied to operands of built-in types, an expression x @= y means x = x @ y, except that x is evaluated once only.
