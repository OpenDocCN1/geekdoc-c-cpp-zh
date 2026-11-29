# Common Implementations

A few implementations (e.g., gcc) support casting constants to floating types.

More latitude is permitted for constant expressions in initializers.

# Commentary

The C language specification of initializers does not require translation-time knowledge of their values. The initialization can be evaluated as part of program's startup, allowing translators to treat initializers like any other expression. For instance, a translator need not concern itself with how many digits are significant in the evaluation of:

```
int x = (int)(1.0/3.0 + 2.0/3.0);
```

# C++

Other expressions are considered constant-expressions only for the purpose of non-local static object initialization (3.6.2).

# Other Languages

Most languages that support the use of initializers in declarations allow noninteger types to be assigned values having the appropriate type.

Such a constant expression shall be, or evaluate to, one of the following:

# Commentary

As well as evaluating to one of the constructs on this list, the type of the constant expression also has to be compatible with the type of the object it is initializing.

+   — an arithmetic constant expression,

# Commentary

This case is discussed elsewhere.

+   — a null pointer constant,

# Commentary

The standard specifies two possible token sequences that can be used to represent the null pointer constant.

96 The operand of a sizeof operator is usually not evaluated (6.5.3.4).

# Commentary

The only time the operand of a sizeof operator may need to be evaluated is if its operand contains a VLA. If the operand of the sizeof operator contains a VLA, it is not a constant expression and must be evaluated at execution time.

# C90

The operand of a sizeof operator is not evaluated (6.3.3.4) and thus any operator in 6.3 may be used.

Unless the operand contains a VLA, which is new in C99, it will still not be evaluated.