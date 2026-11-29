350 All except DECIMAL_DIG, FLT_EVAL_METHOD, FLT_RADIX, and FLT_ROUNDS have separate names for all three floating-point types.

# **Commentary**

DECIMAL_DIG applies to “... the widest supported floating type ...”. One of the floating types has to be selected; there cannot be three widest types. It is the type **long double**, even if an implementation supports a floating type with more precision as an extension (the standard requires it to be one of the types it specifies, and is silent on the issue of additional floating-point types provided by the implementation, as an extension).
The fact that the three FLT_* macros have a single value for all three floating-point types implies a requirement that the floating-point evaluation method, radix, and rounding behavior be the same for these floating-point types, which is also required in IEC 60559.

# **C90**

Support for DECIMAL_DIG and FLT_EVAL_METHOD is new in C99. The FLT_EVAL_METHOD macro appears to add functionality that could cause a change of behavior in existing programs. However, in practice it provides access to information on an implementation’s behavior that was not previously available at the source code level. Implementations are not likely to change their behavior because of this macro, other than to support it.

# **C++**

It is possible that some implementations will only meet the requirements contained in the C90 Standard.

# **Common Implementations**

For those processors containing more than one floating-point unit (e.g., Intel Pentium with SSE extensions, [636] AMD Athlon with 3Dnow!, [1350] and PowerPC with AltiVec support[988]) implementations may choose to evaluate some expressions in different units. Such implementations may then support more than one name/value for some of these macros; for instance, the evaluation method each representing the characteristics of a different floating-point unit.

1147 multiply
always truncate

351 The floating-point model representation is provided for all values except FLT_EVAL_METHOD and FLT_ROUNDS.

# **Commentary**

That is, the characteristics of the model used to define floating types does not include FLT_EVAL_METHOD or FLT_ROUNDS as one of its parameters. The standard lists the possible values for these macros and their meaning separately. The actual values used are implementation-defined. These two macros correspond to two classes of implementation-defined behavior described by the IEC 60559 Standard.
The IEC 60559 Standard also allows implementations latitude in how some constructs are performed. These macros give software developers explicit control over some aspects of the evaluation of arithmetic operations.

# **C90**

Support for FLT_EVAL_METHOD is new in C99.

# **C++**

It is possible that some implementations will only meet the requirements contained in the C90 Standard.

# **Coding Guidelines**

Educating developers about the availability of these options and there implications is outside the scope of these coding guidelines. A statement of the form “It is possible to obtain different results, using the same expression, operand values and compiler, between different IEC 60559 implementations or even the same implementation operating in a different mode.” might be used as an introductory overview of floating point.

330 floating types
characteristics
FLT_EVAL_METHOD
FLT_ROUNDS

352 The rounding mode for floating-point addition is characterized by the implementation-defined value of FLT_ROUNDS.<sup>18)</sup>