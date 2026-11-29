The wording was changed by the response to DR #318.

# ### C90

This case is not specified in the C90 Standard.

# ### Coding Guidelines

Relying on the converted value being equal to the original value is simply a special case of comparing two floating-point values for equality.

124 equality operators not floating-point operands

Why is a floating-point value being demoted? If a developer is concerned about a floating-point value being represented to a greater precision than required by its semantic type, explicit conversions might be used simply as a way of ensuring known behavior in the steps in a calculation. Or perhaps a computed value is being assigned to an object. There are sometimes advantages to carrying out the intermediate steps in an expression evaluation in greater precision than the result that will be saved.

134 FLT_EVAL_METHOD

44 correctly rounded result

697 If the value being converted is in the range of values that can be represented but cannot be represented exactly, the result is either the nearest higher or nearest lower representable value, chosen in an implementation-defined manner.

132 FLT_ROUNDS

# ### Commentary

Although FLT_ROUNDS is only defined to characterize floating-point addition, its value is very likely to characterize the behavior in this case as well.

29 IEC 60559

# ### Other Languages

Java specifies the IEEE-754 round-to-nearest mode.

# ### Common Implementations

132 FLT_ROUNDS

Many implementations round-to-nearest. However, rounding to zero (ignoring the least significant bits) can have performance advantages. Changing the rounding mode of the hardware floating-point unit requires an instruction to be executed, which in itself is a fast instruction. However, a common side effect is to require that the floating-point pipeline be flushed before another floating-point instruction can be issued—an expensive operation. Leaving the processor in round-to-zero mode may offer savings. The IBM S/360, when using its hexadecimal floating point representation, truncates a value when converting it to a representation having less precision.

# ### Coding Guidelines

Like other operations on floating values, conversion can introduce a degree of uncertainty into the result. This is a characteristic of floating point; there are no specific guidelines for this situation.

floating value converted not representable

698 If the value being converted is outside the range of values that can be represented, the behavior is undefined.

# ### Commentary

For very small values there is always a higher and lower value that bound them. The situation describes in the C sentence can only occur if the type being demoted from is capable of representing a greater range of exponent values than the destination type.

# ### Other Languages

132 FLT_ROUNDS

> > A value too small to be represented as a **float** is converted to positive or negative zero; a value too large to be represented as a **float** is converted to a (positive or negative) infinity.

In Java

# ### Common Implementations

On many processors the result of the conversion is controlled by the rounding mode. A common behavior is to return the largest representable value (with the appropriate sign) if rounding to zero is in force, and to infinity (with the appropriate sign) if rounding to nearest is in force. When rounding to positive or negative