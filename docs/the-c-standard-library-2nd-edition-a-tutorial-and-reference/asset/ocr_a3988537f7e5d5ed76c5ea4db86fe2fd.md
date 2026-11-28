| Feature | ECMAScript | basic | extended | awk | grep | egrep |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Characters for grouping | ( ) | \( \) | ( ) | ( ) | \( \) | ( ) |
| Characters for repetitions | { } | \{ \} | { } | { } | \{ \} | { } |
| ? means "zero or one" | Yes | - | Yes | Yes | - | Yes |
| + means "at least one" | Yes | - | Yes | Yes | - | Yes |
| | means "or" | Yes | - | Yes | Yes | - | Yes |
| \\n separates alternative patterns | - | - | - | - | Yes | Yes |
| \\n refers to group n | Yes | Yes | - | - | - | Yes |
| Word boundaries (\\b and \\B) | Yes | - | - | - | - | - |
| Hex and Unicode escape seq. | Yes | - | - | - | - | - |
| Character class escape sequences | Yes | - | - | - | - | - |
| \\n, \\t, \\f, \\v, \\r | Yes | - | - | Yes | - | - |
| \\a (alert) and \\b (backspace) | - | - | - | Yes | - | - |
| \\ooo for octal values | - | - | - | Yes | - | - |

Table 14.5. Regex Grammar Differences

# 14.10 Basic Regex Signatures in Detail

Table 14.6 lists the signatures of the basic regex operations `regex_match()` (see Section 14.1, page 717), `regex_search()` (see Section 14.1, page 717), and `regex_replace()` (see Section 14.5, page 730). As you can see, there are always overloads to operate on strings, which can be both objects of class `basic_string<>` and ordinary C-strings, such as string literals, and iterators, which specify the begin and end of the character sequence to process. In addition, you can always pass format flags as an optional last argument.

Both `regex_match()` and `regex_search()` return `true` if a match was found. They also allow you to optionally pass an argument `matchRet` that returns details of the (sub)matches found. These arguments of type `std::match_results<>` (introduced in Section 14.2, page 721) must be instantiated for an iterator type that corresponds with the character type:

+   • For C++ strings, it is the corresponding const iterator. For types `string` and `wstring`, the corresponding types `smatch` and `wsmatch` are defined:
+     `typedef match_results<string::const_iterator> smatch;`
+     `typedef match_results<wstring::const_iterator> wsmatch;`

+   • For C-strings including string literals, it is the corresponding pointer type. For C-strings of `char` and `wchar_t` characters, the corresponding types `cmatch` and `wcmatch` are defined:
+     `typedef match_results<const char*> cmatch;`
+     `typedef match_results<const wchar_t*> wcmatch;`

For `regex_replace()`, you have to pass the replacement specification `repl` as a string (again, it is overloaded for both objects of class `basic_string<>` and ordinary C-strings, such as string literals). The string version returns a new string with the corresponding replacements. The iterator