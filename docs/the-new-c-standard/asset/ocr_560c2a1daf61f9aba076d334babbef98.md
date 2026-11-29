This International Standard does not specify

# Commentary

The C committee is up front about what the C Standard is not about.

# C++

The C++ Standard does not list any issues considered to be outside of its scope.

# Other Languages

Some languages standards include a list of items not specified by their respective documents, while others do not. Many of the items listed in the C Standard also appear in the Fortran Standard.

# Coding Guidelines

A set of coding guideline recommendations cannot hope to cover every issue that occurs in source code. Delimiting the areas not covered by a set of guidelines is as important as specifying those areas covered.

+   - — the mechanism by which C programs are transformed for use by a data-processing system;

# Commentary

The standard uses the term *translator* to disassociate itself from known implementation techniques for transforming programs, such as compilers and interpreters. There is no requirement that the transformation process use programs that have been written in C, although the library does contain many of the support functions needed in the implementation of such a translator.

All suggestions requiring some mechanism to exist for passing options to a translator, at translation-time, were turned down by the Committee.

One proposal long entertained by the C89 Committee was to mandate that each implementation have a translation-time switch for turning off extensions and making a pure Standard-conforming implementation. It was pointed out, however, that virtually every translation-time switch setting effectively creates a different “implementation”, however close may be the effect of translating with two different switch settings. Whether an implementation chooses to offer a family of conforming implementations, or to offer an assortment of non-conforming implementations along with one that conforms, was not the business of the C89 Committee to mandate. The Standard therefore confines itself to describing conformance, and merely suggests areas where extensions will not compromise conformance.

Many existing translators operate in a single pass and continued support for this form of implementation was a consideration for many members of WG14 when considering the specification of C syntax and semantics.

# Other Languages

Some language standards (e.g., Fortran) use the term *language processor* to define what C calls a translator.

# Common Implementations

The most common transformation mechanism (implementation technique) is to compile the program’s source code to some form of machine code. This machine code could represent the instructions of a real processor (in the sense of being able to hold it in one’s hand), or some virtual machine whose operations are performed in software (usually called an interpreter). In a few cases processors have been designed to execute a representation of some language directly. The Bell Labs CRISP processor[4,5] was designed to efficiently support the execution of translated C programs (although the extent to which its instruction set might be claimed to be C-like is open to debate); the Symbolics 3600 processor used Lisp as its machine language;[4,9] the Novix NC4016[7,72] used Forth as its instruction set.

The ability to execute source code on a line-by-line basis is rarely provided (the Extensible Interactive C system[1,5] is an exception). In such an approach the standard still requires (if a vendor wanted to claim that their product was a conforming implementation) that the entire program’s source code, even the unexecuted