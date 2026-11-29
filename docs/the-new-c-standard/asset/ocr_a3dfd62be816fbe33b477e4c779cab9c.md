# Commentary

This is a restatement of information given in the Syntax clause which also defines the term character string literal.

The ordering of the sequence of characters in a source file forming a string literal token is honored in their ordering in storage. (There is no such guarantee for character constants containing more than one character.)

The standard requires that implementations support a minimum number of characters in a string literal.

A string literal has uses other than for organizing characters to be sent to an output stream. The characters can also represent data that is used by algorithms within a program — for instance, the four letters ATCG representing the DNA bases in a program that recognizes sequences in genes.

# Other Languages

Virtually every language has some form of string literal. Some languages enclose the characters in single-quotes.

# Coding Guidelines

Any conversion by the translator of multibyte characters in string literals and character constants occurs in the locale of the translator. This locale need not be the same as the one that applies during program execution (which can be changed during program execution via calls to the setlocale library function). Ensuring consistency between translation- and execution-time locales is a software engineering issue that is outside the scope of these coding guidelines.

A wide string literal is the same, except prefixed by the letter L.

# Commentary

This defines the term wide string literal. The prefix changes the type of the string literal. Like character string literals, the ordering of wide string characters in storage is the same as that given in the source code.

The standard says nothing about the ordering of bytes within an object that has type wchar_t.

The same considerations apply to each element of the sequence in a character string literal or a wide string literal as if it were an integer character constant or a wide character constant, except that the single-quote ' is representable either by itself or by the escape sequence \', but the double-quote " shall be represented by the escape sequence \".

# Commentary

These issues are discussed in the subsection on character constants.

# Other Languages

The idea of doubling up on the string delimiter to represent a single one of these characters is used in some languages, while others use some form of escape sequence. Pascal represents a ' character within a string literal using the notation ''. The null string is represented by "", and "" represents a string containing one single-quote, not two null strings. Pascal also uses the ' character to delimit both character constants and string literals.

# Coding Guidelines

The same possibilities for confusing sequences of escape sequences applies to string literals as integer character constants.

# Semantics

In translation phase 6, the multibyte character sequences specified by any sequence of adjacent character and wide string literal tokens are concatenated into a single multibyte character sequence.

# Commentary

Being able to concatenate character and wide string literals is needed in a number of situations, including: