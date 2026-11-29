# Coding Guidelines

George Boole intended his work to “... investigate the fundamental laws of those operations of the mind by which reasoning is performed.” It was some time before people realized that the reasoning carried out by the human mind is based on principles other than mathematical logic.

Experience with character types has shown that developers sometimes overlook the effects of promotion of operands, to the type int. It remains to be seen whether objects of type _Bool will be used in contexts where such oversights, if made, will be significant.

Existing programs that define their own boolean type often use the type unsigned char as the underlying representation type. Given that implementations are likely to use this representation, internally, for the type _Bool, there would not appear to be any worthwhile benefits to changing the underlying type of the developer-defined boolean type. However, translators and static analysis tools are becoming more sophisticated and use of the type _Bool provides them with more tightly specified information on the range of possible intended values.

The type _Bool is based on concepts derived from boolean algebra and mathematical logic. Other than defining this type, the concept is not discussed again in the standard. Some languages (including C++) specify the result of some operators as having a boolean type. This is not the case in C99 (largely for backwards compatibility with C90).

While the C Standard does not use _Bool in the specification of any other constructs, the concept of a boolean role is invariably part of a developer’s comprehension of source code. Other terms used by developers when discussing boolean roles include flag, indicator, switch, toggle, and bit. These terms are usually associated with situations having two different values, or values. True and false, or 0 and 1, are simply different ways of representing these states. Mathematically the representation values could just as well be 222 and 4,567, or 0 and any number except 0. However, in practice the representation does play a part and the minimalist approach is often used (the values 0 and 1 are also representable a bit).

Should the concept of boolean be interpreted in its broadest sense, with any operation that can only ever deliver one of two results be considered as boolean? Or should the C definition of the type _Bool be used as the sole basis for how the concept of boolean is interpreted? The former interpretation probably corresponds more closely with how developers think about boolean concepts, while the latter avoids subtle problems with different representations of the two values used in the representation. However, there is no evidence to suggest that either interpretation is unconditionally better than the other.

At the source code level the difference in specification of behavior for boolean and the other arithmetic types can be a small one. In all but the first case C defines the result of the following operations have an integer type (which differs from C++ where some of them have type bool):

+   - Cast of an expression to type _Bool.
+   - The result of a relational, equality, or logical operator.
+   - The definition of an enumerated type containing two enumeration constants.
+   - The definition of a bit-field of width one.
+   - The result of the remainder operator when the denominator has a value of 2.

Is there a worthwhile benefit in a guideline recommendation that classifies certain kinds of operations as delivering a result that has a boolean role and places restrictions on the subsequent use of these results?

The type _Bool is new in C99, and there is little experience available on the kinds of developer comprehension costs associated with in its use. However, a boolean type has long been supported in other languages. Is there anything to be learned from this other language usage? The other languages containing a boolean type, known to your author, do not promote operands (having this type) to an integer type. Because the operands retain their boolean type, some of the operators (e.g., addition) available to the C developer are not permitted (without explicitly casting to an integer type). Creating a stricter type system for C which treated the type