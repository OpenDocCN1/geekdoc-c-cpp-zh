```
#include <limits.h>

int a[INT_MAX * INT_MAX];
```

# Semantics

An expression that evaluates to a constant is required in several contexts.

# Commentary

The standard lists many of the contexts requiring integer constant expressions (additional ones include the *constant-expression* in a designator and the expression that controls conditional inclusion). All initializers for objects having static storage duration must be constant.

# Other Languages

A few languages do not require constants in any contexts. However, the execution-time overhead on such a language design decision is often perceived to be much higher than users are willing to tolerate. It also complicates the job of writing a translator.

# Common Implementations

Extensions created by vendors sometimes relax the contexts in which a constant expression is required. A common extension is to allow nonconstant expressions in initializers for objects having file scope (also supported in C++).

# Coding Guidelines

As discussed elsewhere, expressions that evaluate to constants in other contexts are sometimes suspicious.

# Commentary

This is a requirement on the implementation. The prohibition against raising exceptions applies to floating constants, not to constant expressions.

To ensure adequate range and precision, a translator that evaluates floating expressions will need to be aware of the value of the FLT_EVAL_METHOD macro. Arithmetic range and precision are two attributes of floating-point expression evaluation. Others, not included by this requirement, are specified by the FLT_ROUNDS macro and the FLT_RADIX macro. Also, while the status of FENV_ACCESS macro is known by the implementation, the affect of any execution-time calls to the floating-point status library functions will not.

# C++

This requirement is not explicitly specified in the C++ Standard.

# Other Languages

Very few languages require floating expressions to be evaluated during translation.

# Common Implementations

A few implementations (e.g., gcc) do evaluate floating expressions during translation. Translators may, or may not, provide an option to control the optimization of floating-point operations (gcc provides many).

**integer constant expression** An integer constant expression(77) shall have integer type and shall only have operands that are integer constants, enumeration constants, character constants, sizeof expressions whose results are integer constants, and floating constants that are the immediate operands of casts.