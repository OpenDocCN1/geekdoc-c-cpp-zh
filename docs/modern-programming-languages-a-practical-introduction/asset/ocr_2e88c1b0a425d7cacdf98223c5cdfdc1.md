sion. The result is then promoted to a value of type int by a widening conversion.

+   Otherwise, if the operand is of compile-time type Long, Float, or Double it is subjected to unboxing conversion.

+   Otherwise, if the operand is of compile-time type byte, short, or char, unary numeric promotion promotes it to a value of type int by a widening conversion.

+   Otherwise, a unary numeric operand remains as is and is not converted.

In any case, value set conversion is then applied.

Unary numeric promotion is performed on expressions in the following situations:

+   Each dimension expression in an array creation expression.

+   The index expression in an array access expression.

+   The operand of a unary plus operator +.

+   The operand of a unary minus operator -.

+   The operand of a bitwise complement operator ~.

+   Each operand, separately, of a shift operator >>, >>>, or <<; therefore a long shift distance (right operand) does not promote the value being shifted (left operand) to long.

The specification goes on—and this addresses only one limited kind of coercion.2 The full description of Java's coercions takes up a whole chapter in the specification—roughly 10,000 words. Java actually has a relatively simple collection of coercions. Many languages do more, especially some of the older languages. Algol 68 and PL/I have famously large repertoires of coercions. Coercions can simplify a programmer's task by making it unnecessary to write obvious type conversions explicitly. They can also make a programmer's task harder by performing not-so-obvious type conversions unexpectedly.

One thing that makes it tricky to design a good collection of coercions for a programming language is the potential for interaction between coercion and overload-

2. You may have noticed that the Java definition does not use the word coercion. Numeric promotion is used, as is widening conversion. This is typical. Every language definition seems to use its own special terminology for coercion. A numeric promotion in Java documentation means a coercion of the numeric operands of an operator; for example, the coercion of 1 to 1.0 in the expression 1+2.0. The same word promotion is used in PL/I documentation to mean coercion from a scalar to an aggregate; for example, the coercion of the integer 1 to an array containing all 1s. There is no universal definition for such terms, so caveat lector,