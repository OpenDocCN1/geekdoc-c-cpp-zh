```
31: {
32:    Counter alpha(4), beta(13), gamma,
33:    gamma = alpha + beta;
34:    std::cout << "alpha: " << alpha.getValue() << std::endl;
35:    std::cout << "beta: " << beta.getValue() << std::endl;
36:    std::cout << "gamma: " << gamma.getValue() << std::endl;
37:
38:    << std::endl;
39:    return 0;
39: }
```

The program adds two Counter objects, storing the sum in a third:

alpha: 4
beta: 13
gamma: 17

As you can see from the output, the gamma object contains the sum of alpha plus beta.

The addition operator is invoked on line 33:

```
gamma = alpha + beta;
```

The compiler interprets the statement as if you had written the following code:

```
gamma = alpha.operator+(beta);
```

Line 33 invokes the operator+ member function declared on line 11 and defined on lines 25-28.

There are two operands in an addition expression. The left operand is the object whose operator+() function is called. The right operand is the parameter of this method.

If you had written an add() method to add two objects together, it could have been called with
a statement of this kind:

```
gamma = alpha.add(beta);
```

Operator overloading makes programs easier to use and understand by replacing explicit
function calls.

# Limitations on Operator Overloading

Although operator overloading is one of the most powerful features in the C++ language, it has
limits.

Operators for built-in types such as int cannot be overloaded. The precedence order cannot
be changed, and the arity of the operator—whether it is unary, binary, or trinary—cannot be
altered, either. You also cannot make up new operators, so there’s no way to do something such
as declaring ** to be the exponentiation (power of) operator.