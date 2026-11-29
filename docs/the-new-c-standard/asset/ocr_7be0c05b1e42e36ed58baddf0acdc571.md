# C++

The C++ Standard does not explicitly state the behavior for this situation.

# Common Implementations

For most implementations the undefined behavior is decided by the behavior of the processor executing the program. The root cause of applying the indirection operator to an invalid valid is often a fault in a program and implementations that perform runtime checks sometimes issue a diagnostic when such an event occurs. (Some vendors have concluded that their customers would not accept the high performance penalty incurred in performing this check, and they don't include it in their implementation.) The result can often be manipulated independently of whether there is an object at that storage location, although some processors do perform a few checks.

Techniques for detecting the dereferencing of invalid pointer values usually incur a significant runtime overhead[65,692,701,1049,1314] (programs often execute at least a factor of 10 times slower). A recent implementation developed by Dhuriati and Adve[357] reported performance overheads in the range 12% to 69%.

# Coding Guidelines

This usage corresponds to a fault in the program and these coding guidelines are not intended to recommend against the use of constructs that are obviously faults.

Forward references: storage-class specifiers (6.7.1), structure and union specifiers (6.7.2.1).

# 6.5.3.3 Unary arithmetic operators

# Constraints

The operand of the unary + or - operator shall have arithmetic type;

# Commentary

The unary - operator is sometimes passed as a parameter in a macro invocation. In those cases where negation of an operand is not required (in the final macro replacement), the unary + operator can be passed as an argument (empty macro arguments cause problems for some preprocessors). The symmetry of having two operators can also simplify the automatic generation of source code. While it would have been possible to permit the unary + operator to have an operand of any type (since it has no effect other than performing the integer promotions on its operand), it is very unlikely that this operator would ever appear in a context that the unary - operator would not also appear in.

# C++

The C++ Standard permits the operand of the unary + operator to have pointer type (5.3.1p6).

# Coding Guidelines

While applying the unary minus operator to an operand having an unsigned integer type is seen in some algorithms (it can be a more efficient method of subtracting the value from the corresponding U=_MAX macro, in <limits.h>, and adding one), this usage is generally an oversight by a developer.

Rev 1101.1 The promoted operand of the unary - operator shall not be an unsigned type.

of the ~ operator, integer type;