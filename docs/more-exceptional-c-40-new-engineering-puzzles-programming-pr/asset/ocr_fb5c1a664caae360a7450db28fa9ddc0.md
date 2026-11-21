When designing your programs, strive for simplicity and elegance wherever possible. Some of the intermediate above solutions would arguably “work” but should never be allowed to see the light of day in production code. They are complex, difficult to understand, and therefore difficult and expensive to maintain.

> **Guideline**
> Prefer clarity. Avoid complex designs. Eschew obfuscation.

Simpler designs are easier to code and test. Avoid complex solutions, which are almost certain to be fragile and harder to understand and maintain. While being careful to avoid the trap of overengineering, recognize that even if coming up with a judicious simple design takes a little extra time up front, the long-term benefits usually make that time well spent. Putting in a little time now often means saving more time later. And most people would agree that the “more time later” is better spent with the family at the cottage than slaving away over a hot keyboard, trying to find those last few bugs in a complicated rat’s nest of code.

# **ITEM 34: PREPROCESSOR MACROS** **DIFFICULTY: 4**

> *Preprocessor macros are part of C++’s heritage from C. This Item considers whether they are still relevant in the modern C++ scheme of things.*

With flexible features such as overloading and type-safe templates available, why would a C++ programmer ever write a preprocessor directive like “#define”?

# **SOLUTION**

C++ features often, but not always, cancel out the need for using #define. For example, “const int c = 42;” is superior to “#define c 42” because it provides type safety, and avoids accidental preprocessor edits, among other reasons.

There are, however, still a few good reasons to write #define.

# # 1. Header Guards

This is the usual trick to prevent multiple header inclusions.

```
#ifndef MYPROG_X_H
#define MYPROG_X_H
```