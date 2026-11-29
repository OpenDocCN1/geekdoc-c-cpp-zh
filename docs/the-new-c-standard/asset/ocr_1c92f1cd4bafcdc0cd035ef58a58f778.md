An object having a bit-set role that appears as the operand of a bitwise operator is not considered to be making use of representation information.

# Example

Bitwise operations allow several conditions to be checked at the same time.

```
#define R_OK (0x01)
#define W_OK (0x02)
#define X_OK (0x04)

_Bool f(unsigned int permission)
{
    return (permission & (R_OK | W_OK)) == 0;
}
```

These operators yield values that depend on the internal representations of integers, and have implementation-defined and undefined aspects for signed types.

# Commentary

The choice of behavior was largely influenced by what the commonly available processors did at the time the standard was originally written. In some cases there is a small set of predictable behaviors; for instance, left-shift can exhibit undefined behavior, while under the same conditions right-shift is implementation-defined. Efficiency of execution has been given priority over specifying the exact behavior (which may be inefficient to implement on some processors). Warren[1470] provides an extensive discussion of calculations that can be performed and information obtained via bitwise operations on values represented in two's complement notation.

# C++

These operators exhibit the same range of behaviors in C++. This is called out within the individual descriptions of each operator in the C++ Standard.

# Other Languages

The issues involved are not specific to C. They are caused by the underlying processor representations of integers and how instructions that perform bitwise operations on these types are defined to operate. As such, other languages that support bitwise operations also tend to exhibit the same kinds of behaviors.

# Coding Guidelines

The issues involved in using operators that rely on undefined and implementation-defined behavior are discussed under the respective operators.

If an exceptional condition occurs during the evaluation of an expression (that is, if the result is not mathematically defined or not in the range of representable values for its type), the behavior is undefined.

# Commentary

This defines the term exceptional condition. Note that the wording does not specify that an exception is raised, but that the condition is exceptional (i.e., unusual). These exceptional conditions can only occur for operations involving values that have signed integer types or real types.

There are only a few cases where results are not mathematically defined (e.g., divide by zero). The more common case is the mathematical result not being within the range of values supported by its type (a form of overflow). For operations on real types, whether values such as infinity or NaN are representable will depend on the representation used. In the case of IEC 60559 there is always a value that is capable of representing the result of any of its defined operations.