The character traits have type `char_traits<>`. This type is defined in `<string>` and is parametrized on the standard character type:

```
namespace std {
  template <typename charT>
  struct char_traits {
    ...
  };
}
```

The traits classes define all fundamental properties of the character type and the corresponding operations necessary for the implementation of strings and streams as static components. Table 16.1 lists the members of `char_traits`.

| Expression | Meaning |
| :--- | :--- |
| `char_type` | The character type (the template argument for `char_traits`) |
| `int_type` | A type large enough to represent an additional, otherwise unused value for end-of-file |
| `pos_type` | A type used to represent positions in streams |
| `off_type` | A type used to represent offsets between positions in streams |
| `state_type` | A type used to represent the current state in multibyte streams |
| `assign(c1, c2)` | Assigns character `c2` to `c1` |
| `eq(c1, c2)` | Returns whether the characters `c1` and `c2` are equal |
| `lt(c1, c2)` | Returns whether character `c1` is less than character `c2` |
| `length(s)` | Returns the length of the string `s` |
| `compare(s1, s2, n)` | Compares up to `n` characters of strings `s1` and `s2` |
| `copy(s1, s2, n)` | Copies `n` characters of string `s2` to string `s1` |
| `move(s1, s2, n)` | Copies `n` characters of string `s2` to string `s1`, where `s1` and `s2` may overlap |
| `assign(s, n, c)` | Assigns the character `c` to `n` characters of string `s` |
| `find(s, n, c)` | Returns a pointer to the first character in string `s` that is equal to `c` or `nullptr` if no such character is among the first `n` characters |
| `eof()` | Returns the value of end-of-file |
| `to_int_type(c)` | Converts the character `c` into the corresponding representation as `int_type` |
| `to_char_type(i)` | Converts the representation `i` as `int_type` to a character (the result of converting EOF is undefined) |
| `not_eof(i)` | Returns the value `i` unless `i` is the value for EOF; in this case, an implementation-dependent value different from EOF is returned |
| `eq_int_type(i1, i2)` | Tests the equality of the two characters `i1` and `i2` represented as `int_type` (the characters may be EOF) |

Table 16.1. Character Traits Members