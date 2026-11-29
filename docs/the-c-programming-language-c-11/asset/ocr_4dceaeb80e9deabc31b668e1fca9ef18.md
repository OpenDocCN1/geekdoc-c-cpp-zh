| Header | Contents | Section | ISO |
| :--- | :--- | :--- | :--- |
| `<map>` | `map, multimap` | `§31.4.3` | `§iso.23.4.4` |
| `<memory>` | `unique_ptr, shared_ptr, allocator` | `§5.2.1` | `§iso.20.6` |
| `<random>` | `default_random_engine, normal_distribution` | `§40.7` | `§iso.26.5` |
| `<regex>` | `regex, match` | `Chapter 37` | `§iso.28.8` |
| `<set>` | `set, basic_string` | `Chapter 36` | `§iso.21.3` |
| `<sstream>` | `istringstream, ostringstream` | `§38.2.2` | `§iso.27.8` |
| `<thread>` | `thread` | `§5.3.1` | `§iso.30.3` |
| `<unordered_map>` | `unordered_map, unordered_multimap` | `§31.4.3.2` | `§iso.23.5.4` |
| `<utility>` | `move(), swap(), pair` | `§35.5` | `§iso.20.1` |
| `<vector>` | `vector` | `§31.4` | `§iso.23.3.6` |

This listing is far from complete; see §30.2 for more information.

# ## 4.2 Strings

The standard library provides a `string` type to complement the string literals. The `string` type provides a variety of useful string operations, such as concatenation. For example:

```
```cpp
string compose(const string& name, const string& domain)
{
    return name + '@' + domain;
}
```
```

`auto addr = compose("dmr","bell-labs.com");`

Here, `addr` is initialized to the character sequence `dmr@bell-labs.com`. “Addition” of strings means concatenation. You can concatenate a `string`, a string literal, a C-style string, or a character to a `string`. The standard `string` has a move constructor so returning even long `string`s by value is efficient (§3.3.2).

In many applications, the most common form of concatenation is adding something to the end of a string. This is directly supported by the `+=` operation. For example:

```
```cpp
void m2(string& s1, string& s2)
{
    s1 = s1 + '\n'; // append newline
    s2 += '\n'; // append newline
}
```
```

The two ways of adding to the end of a `string` are semantically equivalent, but I prefer the latter because it is more explicit about what it does, more concise, and possibly more efficient.

A `string` is mutable. In addition to `=` and `+=`, subscribing (using `[]`) and substring operations are supported. The standard library `string` is described in Chapter 36. Among other useful features, it provides the ability to manipulate substrings. For example: