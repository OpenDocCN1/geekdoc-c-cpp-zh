As another example, in Pascal named constants are implicitly typed by the literals they represent:

```
const
PI = 3.14156; (* implicitly real *)
Answer = 42; (* implicitly integer *)
```

Indeed, literals are the major example of implicitly typed entities in all languages. For example, 123456789 is implicitly an int in C, unless it would overflow the space allocated for an int, in which case it is a long int (or perhaps even an unsigned long int, if necessary). On the other hand, 12345671 is a long int by virtue of the “L” suffix. Similarly, any sequence of characters surrounded by double quotation marks such as “Hello” (a “C string”) is implicitly a character array of whatever size is necessary to hold the characters plus the delimiting null character that ends every such literal. Thus, “Hello” is of type char[6].

When subranges are available as independent types in a language (such as Ada), new problems arise in that literals must now be viewed as potentially several different types. For instance, if we define:

```
type Digit_Type is range 0..9;
```

then the number 0 could be an integer or a Digit_Type. Usually in such cases the context of use is enough to tell a translator what type to choose. Alternatively, one can regard 0 as immediately convertible from integer to Digit_Type.

# 8.6.3 Overlapping Types and Multiply-Typed Values

As just noted, types may overlap in that two types may contain values in common. The Digit_Type example above shows how subtyping and subranges can create types whose sets of values overlap. Normally, it is preferable for types to be disjoint as sets, so that every expressive value belongs to a unique type, and no ambiguities or context sensitivities arise in determining the type of a value. However, enforcing this rule absolutely would be far too restrictive and would, in fact, eliminate one of the major features of object-oriented programming—the ability to create subtypes through inheritance that refine existing types yet retain their membership in the more general type. Even at the most basic level of predefined numeric types, however, overlapping values are difficult to avoid. For instance, in C the two types unsigned int and int have substantial overlap, and in Java, a small integer could be a short, an int, or a long. Thus, rules such as the following are necessary (Arnold, Gosling, and Holmes [2000], p. 143):

> Integer constants are long if they end in L or l, such as 29L; L is preferred over l (lowercase L) can easily be confused with 1 (the digit one). Otherwise, integer constants are assumed to be of type int. If an int literal is directly assigned to a short, and its value is within the valid range for a short, the integer literal is treated as if it were a short literal. A similar allowance is made for integer literals assigned to byte variables.

Also, as already noted, subranges and subtypes are the source of range errors during execution that cannot be predicted at translation time and, thus, a source of program failure that type systems were in part designed to prevent. For example, the Ada declarations