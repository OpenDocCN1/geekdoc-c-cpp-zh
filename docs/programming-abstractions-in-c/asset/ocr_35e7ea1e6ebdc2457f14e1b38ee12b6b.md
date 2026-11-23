details of that operation. That, of course, is how it should be. As a client of the expression package, you are less concerned with how expressions are implemented than you are with how to use them. As a client, you need to think of the Expression class as an abstract data type. The underlying details become important only when you have to understand the implementation.

Another thing you might notice from Figure 17-1 is that the eval method takes a parameter called state, which is an object of type EvalState. This parameter contains, possibly along with additional information, a symbol table, which maps each variable name to its corresponding value. Because variables maintain their values across many calls to eval, the symbol table information must be passed as a parameter. If the symbol table were the only shared information, it would be sufficient to pass a Map to the eval method. The advantage of defining a separate EvalState class is doing so makes it easier to share other information as the capabilities of the interpreter expand. A minimal definition of the EvalState class that contains only the symbol table appears in Figures 17-2 and 17-3.

# FIGURE 17-2 Interface for the EvalState class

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
```