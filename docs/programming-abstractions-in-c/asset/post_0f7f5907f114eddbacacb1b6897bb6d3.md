
## Chapter 17 Expression Trees

> "What's twice eleven?" I said to Pooh.
> ("Twice what?" said Pooh to Me.)
> "I think it ought to be twenty-two."
> "Just what I think myself," said Pooh.
>
> — A. A. Milne, "Us Two," Now We Are Six, 1927

Chapter 16 focused on binary search trees because they provide a simple context for explaining how trees work. Trees occur in many other programming contexts as well. In particular, trees often show up in the implementation of compilers because they are ideal for representing the hierarchical structure of a program. By exploring this topic in some detail, you will learn quite a bit, not only about trees, but also about the compilation process itself. Understanding how compilers work removes some of the mystery surrounding programming and makes it easier to understand the process as a whole.

Unfortunately, designing a complete compiler is far too complex to serve as a useful illustration. Typical commercial compilers require many person-years of programming, much of which is beyond the scope of this text. Even so, it is possible to give you a sense of how they work—and, in particular, of how trees fit into the process—by making the following simplifications:

- Having you build an interpreter instead of a compiler. As described in the section on “The compilation process” in Chapter 1, a compiler translates a program into machine-language instructions that the computer can then execute directly. Although it has much in common with a compiler, an **interpreter** never actually translates the source code into machine language but simply performs the operations necessary to achieve the effect of the compiled program. Interpreters are generally easier to write, but have the disadvantage that interpreted programs run much more slowly than their compiled counterparts.

- Focusing only on the problem of evaluating arithmetic expressions. A full-scale language translator for a modern programming language—whether a compiler or an interpreter—must be able to process control statements, function calls, type definitions, and many other language constructs. Most of the fundamental techniques used in language translation, however, are illustrated in the seemingly simple task of translating arithmetic expressions. For the purpose of this chapter, arithmetic expressions will be limited to constants and variables combined using the operators `+`, `-`, `*`, `/`, and `=` (assignment). As in C++, parentheses may be used to define the order of operations, which is otherwise determined by applying precedence rules.

- Limiting the types used in expressions to integers. Modern programming languages like C++ allow expressions to manipulate data of many different types. In this chapter, all data values are assumed to be of type `int`, which simplifies the structure of the interpreter considerably.

### 17.1 Overview of the interpreter

The goal of this chapter is to show you how to design a program that accepts arithmetic expressions from the user and then displays the results of evaluating those expressions. The basic operation of the interpreter is therefore to execute the following steps repeatedly as part of a loop in the main program:

- Read in an expression and translate it into an appropriate internal form.
- Evaluate the expression to produce an integer result.
- Print the result of the evaluation on the console.

This iterated process is called a read-eval-print loop and is characteristic of most interpreters.

The operation of reading in an expression and translating it into its internal form can also be decomposed into three phases, as follows:

- **Input.** The input phase consists of reading in a line of text from the user, which can be accomplished with a simple call to the `getline` function from `simpio.h`.

- **Lexical analysis.** The lexical analysis phase consists of dividing the input line into individual units called *tokens*, each of which represents a single logical entity, such as an integer constant, an operator, or a variable name. Fortunately, all the facilities required to implement lexical analysis are provided by the `TokenScanner` class introduced in Chapter 6.

- **Parsing.** Once the line has been broken down into its component tokens, the parsing phase consists of determining whether the individual tokens represent a legal expression and, if so, what the structure of that expression is. To do so, the parser must determine how to construct a valid parse tree from the individual tokens in the input.

The main program for the interpreter that incorporates these phases appears in Figure 17-1. A sample run of this program might look like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_736_0.png)

### FIGURE 17-1 Main module for the interpreter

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

The heart of the implementation is the **Expression** class which represents an arithmetic expression in a form that makes it easy to manipulate. At this point, however, you don't have a detailed sense of what the **Expression** class is or how it is represented. From its declaration, you know that the variable *exp* is a pointer to an **Expression** object, which means that any methods pertaining to the object to which *exp* points will use the -> operator rather than the . operator that appears when objects are used directly. Also, you can infer from the code that the **Expression** class has a method called **eval**, even though you don't know the details of that operation. That, of course, is how it should be. As a client of the expression package, you are less concerned with how expressions are implemented than you are with how to use them. As a client, you need to think of the Expression class as an abstract data type. The underlying details become important only when you have to understand the implementation.

Another thing you might notice from Figure 17-1 is that the eval method takes a parameter called state, which is an object of type EvalState. This parameter contains, possibly along with additional information, a symbol table, which maps each variable name to its corresponding value. Because variables maintain their values across many calls to eval, the symbol table information must be passed as a parameter. If the symbol table were the only shared information, it would be sufficient to pass a Map to the eval method. The advantage of defining a separate EvalState class is doing so makes it easier to share other information as the capabilities of the interpreter expand. A minimal definition of the EvalState class that contains only the symbol table appears in Figures 17-2 and 17-3.

### FIGURE 17-2 Interface for the EvalState class

```
/*
 * File: evalstate.h
 * -----------------
 * This interface exports a class called EvalState, which keeps track
 * of additional information required by the evaluator, most notably
 * the values of variables.
 */

#ifndef _evalstate_h
#define _evalstate_h

#include <string>
#include "map.h"

/*
 * Class: EvalState
 * ----------------
 * This class is passed by reference through the recursive levels
 * of the evaluator and contains information from the evaluation
 * environment that the evaluator may need to know. In this
 * version, the only information maintained by the EvalState class
 * is a symbol table that maps variable names into their values.
 * Section 17.3 of the text, however, expects you to include
 * additional information in the EvalState class.
 */

class EvalState {
public:
