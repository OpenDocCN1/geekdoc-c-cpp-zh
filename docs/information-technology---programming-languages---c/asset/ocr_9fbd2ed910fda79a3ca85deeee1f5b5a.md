contains the two characters `\xAB` and `’B’` after concatenation (and not the single hexadecimal character `\xABB`). — _end example_]

After any necessary concatenation, in translation phase 7 (2.2), `\0` is appended to every string literal so that programs that scan a string can find its end.

Escape sequences and universal-character-names in non-raw string literals have the same meaning as in character literals (2.14.3), except that the single quote `’` is representable either by itself or by the escape sequence `\’`, and the double quote `"` shall be preceded by a `\`. In a narrow string literal, a universal-character-name may map to more than one `char` element due to _multibyte encoding_. The size of a `char32_t` or wide string literal is the total number of escape sequences, universal-character-names, and other characters, plus one for the terminating `U’\0’` or `L’\0’`. The size of a `char16_t` string literal is the total number of escape sequences, universal-character-names, and other characters, plus one for each character requiring a surrogate pair, plus one for the terminating `u’\0’`. [Note: The size of a `char16_t` string literal is the number of code units, not the number of characters. — _end note_] Within `char32_t` and `char16_t` literals, any universal-character-names shall be within the range 0x0 to 0x10FFFF. The size of a narrow string literal is the total number of escape sequences and other characters, plus at least one for the multibyte encoding of each universal-character-name, plus one for the terminating `\0`.

# 2.14.6 Boolean literals

```
boolean-literal:
false
true
```

The Boolean literals are the keywords `false` and `true`. Such literals are prvalues and have type `bool`.

# 2.14.7 Pointer literals

```
pointer-literal:
nullptr
```

The pointer literal is the keyword `nullptr`. It is a prvalue of type `std::nullptr_t`. [Note: `std::nullptr_t` is a distinct type that is neither a pointer type nor a pointer to member type; rather, a prvalue of this type is a null pointer constant and can be converted to a null pointer value or null member pointer value. See 4.10 and 4.11. — _end note_]

# 2.14.8 User-defined literals

```
user-defined-literal:
 user-defined-integer-literal
 user-defined-floating-literal
 user-defined-string-literal
 user-defined-character-literal
 user-defined-integer-literal:
 decimal-literal ud-suffix
 octal-literal ud-suffix
 hexadecimal-literal ud-suffix
 user-defined-floating-literal:
 fractional-constant exponent-part_opt ud-suffix
 digit-sequence exponent-part ud-suffix
 user-defined-string-literal:
 string-literal ud-suffix
 user-defined-character-literal:
 character-literal ud-suffix
```