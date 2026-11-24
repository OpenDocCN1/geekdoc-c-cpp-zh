# Appendix B Objective-C 2.0 Language Summary

All arguments to a method are passed by value; therefore, their values cannot be changed by the method. If a pointer is passed to a method, the method can change values referenced by the pointer, but it still cannot change the value of the pointer itself.

# Format 3:

```
receiver.property
```

This calls the getter method (by default property) for receiver; unless this expression is used as an lvalue (see Format 4). The getter method name can be changed with an property directive, in which case that will be the method that gets called.

If the default getter method name is used, then the previous expression is equivalent to the following:

```
[receiver property]
```

# Format 4:

```
receiver.property = expression
```

This calls the setter method associated with the property property, passing as its argument the value of expression. By default, the setter method setProperty: gets called, unless another setter method name was assigned to the property using a prior property directive.

If the default setter property name is used, the previous expression is equivalent to writing the following:

```
[receiver setProperty: expression]
```

# Statements

A program statement is any valid expression (usually an assignment or a function call) that is immediately followed by a semicolon, or it is one of the special statements described in the following. A label can optionally precede any statement and consists of an identifier followed immediately by a colon (see the goto statement).

# Compound Statements

Program statements contained within a pair of braces are known collectively as a compound statement or block and can appear anywhere in the program that a single statement is permitted. A block can have its own set of variable declarations, which override any similarly named variables defined outside the block. The scope of such local variables is the block in which they are defined.

# The break Statement

# General Format:

```
break;
```