
An object declared as type **bool** is large enough to store the values 0 and 1.

### Commentary

Many existing programs contain a type defined, by developers, with these properties. The C committee did not want to break existing code by introducing a new keyword for an identifier that was likely to be in widespread use. **bool** was chosen. The header `<stdbool.h>` was also created and defined to contain more memorable identifiers. Like other scalar types, **bool** is specified in terms of the values it can hold, not the number of bits in its representation.

While an object of type **bool** can only hold the values 0 and 1, its behavior is not the same as that of an unsigned **int** bit-field of width one. In the case of **bool** the value being assigned to an object having this type is first compared against zero. In the case of a bit-field the value is cast to an unsigned type of the appropriate width. An example of the difference in behavior is that even, positive values will always cause 1 to be assigned to an object of type **bool**, while the same values will cause a 0 to be assigned to the object having the bit-field type. The standard does not prohibit an object of type **bool** from being larger than necessary to store the values 0 and 1. The only way of storing a value other than 0 or 1 into such a larger object depends on undefined behavior (i.e., two members of a union type, or casting pointer types). Whether, once stored, such a value may be read from the object using its **bool** type will also depend on the implementation (which may simply load a byte from storage, or may extract the value of a single bit from storage).

The term *boolean* is named after George Boole whose book, “An investigation of the laws of thought”,[136] introduced the concept of Boolean algebra (*or logic* as it is commonly known, a term that is something of an overgeneralization).

Support for the type **bool** is new in C99.

- C99

- C++

> Values of type **bool** are either **true** or **false**.

> A value of type **bool** can be converted to a value of type **int**, with **false** becoming zero and **true** becoming one.

> A **bool** value can successfully be stored in a bit-field of any nonzero size.

### Other Languages

Many languages, including Java, support a boolean type; however, they don’t usually get involved in specifying representation details. Fortran calls its equivalent type *LOGICAL*.

### Common Implementations

Only a few processors contain instructions for loading and storing individual bits—from/to storage. Most implementations have to generate multiple instructions to achieve the required effect. Representing the type **bool** using a byte of storage simplifies (shorter, faster code) the loading and storing of its values. Many implementations make this choice.

The Intel 8051[1635] has a 16-byte internal data-storage area and supports bit-level accesses to it. Several implementations (e.g., Keil,[728] Tasking[22]) include support for the type specifier **bit**, which enables objects to be declared that denote specific bits in this data area.

![](img/6ea6e31db55f4232776e312caa41a33e_481_0.png)

## Coding Guidelines

George Boole intended his work to “... investigate the fundamental laws of those operations of the mind by which reasoning is performed.” It was some time before people realized that the reasoning carried out by the human mind is based on principles other than mathematical logic.

Experience with character types has shown that developers sometimes overlook the effects of promotion of operands, to the type int. It remains to be seen whether objects of type _Bool will be used in contexts where such oversights, if made, will be significant.

Existing programs that define their own boolean type often use the type unsigned char as the underlying representation type. Given that implementations are likely to use this representation, internally, for the type _Bool, there would not appear to be any worthwhile benefits to changing the underlying type of the developer-defined boolean type. However, translators and static analysis tools are becoming more sophisticated and use of the type _Bool provides them with more tightly specified information on the range of possible intended values.

The type _Bool is based on concepts derived from boolean algebra and mathematical logic. Other than defining this type, the concept is not discussed again in the standard. Some languages (including C++) specify the result of some operators as having a boolean type. This is not the case in C99 (largely for backwards compatibility with C90).

While the C Standard does not use _Bool in the specification of any other constructs, the concept of a boolean role is invariably part of a developer’s comprehension of source code. Other terms used by developers when discussing boolean roles include flag, indicator, switch, toggle, and bit. These terms are usually associated with situations having two different values, or values. True and false, or 0 and 1, are simply different ways of representing these states. Mathematically the representation values could just as well be 222 and 4,567, or 0 and any number except 0. However, in practice the representation does play a part and the minimalist approach is often used (the values 0 and 1 are also representable a bit).

Should the concept of boolean be interpreted in its broadest sense, with any operation that can only ever deliver one of two results be considered as boolean? Or should the C definition of the type _Bool be used as the sole basis for how the concept of boolean is interpreted? The former interpretation probably corresponds more closely with how developers think about boolean concepts, while the latter avoids subtle problems with different representations of the two values used in the representation. However, there is no evidence to suggest that either interpretation is unconditionally better than the other.

At the source code level the difference in specification of behavior for boolean and the other arithmetic types can be a small one. In all but the first case C defines the result of the following operations have an integer type (which differs from C++ where some of them have type bool):

- Cast of an expression to type _Bool.
- The result of a relational, equality, or logical operator.
- The definition of an enumerated type containing two enumeration constants.
- The definition of a bit-field of width one.
- The result of the remainder operator when the denominator has a value of 2.

Is there a worthwhile benefit in a guideline recommendation that classifies certain kinds of operations as delivering a result that has a boolean role and places restrictions on the subsequent use of these results?

The type _Bool is new in C99, and there is little experience available on the kinds of developer comprehension costs associated with its use. However, a boolean type has long been supported in other languages. Is there anything to be learned from this other language usage? The other languages containing a boolean type, known to your author, do not promote operands (having this type) to an integer type. Because the operands retain their boolean type, some of the operators (e.g., addition) available to the C developer are not permitted (without explicitly casting to an integer type). Creating a stricter type system for C which treated the type **Bool** as being distinct from the integer types and specified a result type of **bool** for some operators (e.g., logical negation, relational, equality, logical-AND, and logical-OR), is likely to be a nontrivial exercise that will touch nearly all aspects of the language specification. The approach taken in these code guidelines is to introduce the concept of roles (leaving the C type system alone) and provide guideline recommendations on the contexts in which objects having these roles may occur.

## 6.2.5 Types

An object having an integer type has a boolean role if it is only expected to hold one of two possible values or it is assigned objects that have a boolean role.

The semantic associations implied by boolean usage could suggest spellings of identifiers denoting states that only ever take on one of two values. This issue is discussed elsewhere.

### Example

```c
   1 #include <stdio.h>
   2
   3 extern _Bool E;
   4
   5 void f(void)
   6 {
   7   if (((E ? 1 : 0) != (!(E))) ||
   8       ((E += 2, E) != 1)       ||
   9       ((--E, --E, E) != E))
  10      printf("This is not a conforming implementation\n");
  11 }
  12
  13 void g(void)
  14 {
  15   _Bool Q;
  16   struct {
  17     unsigned int u_bit :1;
  18   } u;
  19   #define U (u.u_bit)
  20
  21   Q = 0;    U = 0;    // sets both to 0
  22   Q = 1;    U = 1;    // sets both to 1
  23   Q = 4;    U = 4;    // sets Q to 1 U to 0
  24   Q = 0.5;  U = 0.5;  // sets Q to 1 U to 0
  25   Q++;      U++;      // sets Q to 1; sets U to 1-U
  26   Q--;      U--;      // sets Q to 1-Q; sets U to 1-U
  27 }
```

An object declared as type **char** is large enough to store any member of the basic execution character set.

### Commentary

This requirement on the implementation is not the same as that for byte. One is based on storage and the other on type. The values of the CHAR_MIN and CHAR_MAX macros delimit the range of integer values that can be stored into an object of type **char**.

### C++

> *Objects declared as characters (**char**) shall be large enough to store any member of the implementation's basic character set.*

The C++ Standard does not use the term character in the same way as C.
