| Arithmetic | + | - | * | / | % | ++ | -- |
| Bitwise (Boolean) | ^ | & | | | ~ | << | >> |
| Conditional | < | > | == | != | <= | >= | ! | && || |
| Assignment | = |
| Combined Assignment | += | -= | *= | /= | %= | ^= |
| | &= | |= | >>= | <<= |
| Enclosure and separator | ( ) | [ ] | , |
| Memory Management | new | new[] | delete | delete[] |
| Pointer and reference | & | * | -> | ->* |

See Appendix A for information regarding the syntax and usage of these operators.

The following C++ operators cannot be overloaded:

+   - . (dot) member selection operator
+   - .* pointer-to-member-using-object operator
+   - -> pointer-to-member-using-pointer operator
+   - :: class scope resolution operator
+   - ?: ternary conditional operator
+   - sizeof operator to give size of a primitive or derived variable type in bytes

The next two sections of this chapter discuss the operator overloads of two types of operators that have syntax different from the type of operator that was discussed in the previous section. The first overload is for the round-parentheses operator ( ), which is composed of two separated characters. The second overload is for the operator ++, which may be used either as a pre-increment or as a post-increment.

# 13.3.2 Overloading Operators That Have Separate Opening and Closing Parts

The round-parentheses operator ( ) represents a small class of operators, which are composed of two characters that are typically separated and whose purpose is to enclose