```
```cpp
void f2(initializer_list<int> lst)
{
    for (auto x : lst)
        cout << x << '\n';
}
```
```

# 30.3.2 Range-for Support

A `range-for` statement is mapped to a `for`-statement using an iterator as described in §9.5.1.

In `<iterator>`, the standard library provides `std::begin()` and `std::end()` functions for built-in arrays and for every type that provides member `begin()` and `end()`; see §33.3.

All standard-library containers (e.g., `vector` and `unordered_map`) and strings support iteration using `range-for`; container adaptors (such as `stack` and `priority_queue`) do not. The container headers, such as `<vector>`, include `<initializer_list>`, so the user rarely has to do so directly.

# 30.4 Error Handling

The standard library consists of components developed over a period of almost 40 years. Thus, their style and approaches to error handling are not consistent:

+   - C-style libraries consist of functions, many of which set `errno` to indicate that an error happened; see §13.1.2 and §40.3.
+   - Many algorithms operating on a sequence of elements return an iterator to the one-past-the-last element to indicate “not found” or “failure”; see §33.1.1.
+   - The I/O streams library relies on a state in each stream to reflect errors and may (if the user requests it) throw exceptions to indicate errors; see §38.3.
+   - Some standard-library components, such as `vector`, `string`, and `bitset`, throw exceptions to indicate errors.

The standard library is designed so that all facilities obey “the basic guarantee” (§13.2); that is, even if an exception is thrown, no resource (such as memory) is leaked and no invariant for a standard-library class is broken.

# 30.4.1 Exceptions

Some standard-library facilities report errors by throwing exceptions:

| | Standard-Library Exceptions (continues) |
|---|---|
| `bitset` | Throws `invalid_argument`, `out_of_range`, `overflow_error` |
| `iostream` | Throws `ios_base::failure` if exceptions are enabled |
| `regex` | Throws `regex_error` |
| `string` | Throws `length_error`, `out_of_range` |
| `vector` | Throws `out_of_range` |