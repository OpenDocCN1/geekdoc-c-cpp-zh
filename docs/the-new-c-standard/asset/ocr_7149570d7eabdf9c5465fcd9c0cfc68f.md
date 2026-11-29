# 826 An integer constant begins with a digit, but has no period or exponent part.

integer constant

# Commentary

A restatement of information given in the Syntax clause.

# 827 It may have a prefix that specifies its base and a suffix that specifies its type.

# Commentary

A suffix need not uniquely determine an integer constants type, only the lowest rank it may have. There is no syntax for specifying the type int, or any integer type with rank less than int (although implementations may provide these as an extension).

The base document did not specify any suffixes; they were introduced in C90.

base document

# Other Languages

A few other languages also support some kind of suffix, including C++, Fortran, and Java.

# Coding Guidelines

Developers do not normally think in terms of an integer constant having a prefix. The term integer constant is often used to denote what the standard calls a decimal constant, which corresponds to the common case. When they occur in source, both octal and hexadecimal constants are usually referred to by these names, respectively. The benefits of educating developers to use the terminology decimal constant instead of integer constant are very unlikely to exceed the cost.

terminology integer constant

# 828 A decimal constant begins with a nonzero digit and consists of a sequence of decimal digits.

decimal constant

# Commentary

A restatement of information given in the Syntax clause.

# Coding Guidelines

The constant 0 is, technically, an octal constant. Some guideline documents use the term decimal constant in their wording, overlooking the fact that, technically, this excludes the value 0. The guidelines given in this book do not fall into this trap, but anybody who creates a modified version of them needs to watch out for it.

# 829 An octal constant consists of the prefix 0 optionally followed by a sequence of the digits 0 through 7 only.

octal constant

# Commentary

A restatement of information given in the Syntax clause. An octal constant is a natural representation to use when the value held in a single byte needs to be displayed (or read in) and the number of output indicators (or input keys) is limited (only eight possibilities are needed). For instance, a freestanding environment where the output device can only represent digits. The users of such input/output devices tend to be technically literate.

# Other Languages

A few other languages (e.g., Java and Ada) support octal constants. Most do not.

# Common Implementations

K&R C supported the use of the digits 8 and 9 in octal constants (support for this functionality was removed during the early evolution of C[1199] although some implementations continue to support it[610,1094]). They represented the values 10 and 11, respectively.

# Coding Guidelines

Octal constants are rarely used (approximately 0.1% of all integer-constants, not counting the value 0). There seem to be a number of reasons why developers occasionally use octal constants: