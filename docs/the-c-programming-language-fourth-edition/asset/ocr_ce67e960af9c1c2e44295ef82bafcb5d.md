The reference **v** is used to hold on to the **double** associated with **radius** while **expr()** calculates the value 6378.388 from the input characters.

Chapter 14 and Chapter 15 discuss how to org anize a program as a set of modules. However, with one exception, the declarations for this calculator example can be ordered so that everything is declared exactly once and before it is used. The exception is **expr()**, which calls **term()**, which calls **prim()**, which in turn calls **expr()**. This loop of calls must be broken somehow. A declaration **double expr(bool);** before the definition of **prim()** will do nicely.

# Section 10.2.2

# Input

247

# 10.2.2 Input

Reading input is often the messiest part of a program. To communicate with a person, the program must cope with that person's whims, conventions, and seemingly random errors. Trying to force the person to behave in a manner more suitable for the machine is often (rightly) considered offensive. The task of a low-level input routine is to read characters and compose higher-level tokens from them. These tokens are then the units of input for higher-level routines. Here, low-level input is done by **ts.get()**. Writing a low-level input routine need not be an everyday task. Many systems provide standard functions for this.

First we need to see the complete definition of **Token_stream**:

```
class Token_stream {

public:

Token_stream(istream& s) : ip{&s}, owns{false} { }

Token_stream(istream* p) : ip{p}, owns{true} { }
```