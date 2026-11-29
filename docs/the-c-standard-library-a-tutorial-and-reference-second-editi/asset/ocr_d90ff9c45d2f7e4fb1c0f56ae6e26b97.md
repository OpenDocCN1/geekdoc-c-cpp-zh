```
For example, the raw string literal
```c
R"nc(a\
b\\n\nc)"
```
is equivalent to the following ordinary string literal:
```c
"a\\\n      b\\\n\\\n"
```
```

Thus, the string contains an a, a backslash, a newline character, some spaces, a b, a backslash, an n, a c, a double quote character, a newline character, and some spaces.

Raw string literals are especially useful when defining regular expressions. See Chapter 14 for details.

# Encoded String Literals

By using an *encoding prefix*, you can define a special character encoding for string literals. The following encoding prefixes are defined:

+   * **u8** defines a UTF-8 encoding. A UTF-8 string literal is initialized with the given characters as encoded in UTF-8. The characters have type `const char`.
+   * **u** defines a string literal with characters of type `char16_t`.
+   * **U** defines a string literal with characters of type `char32_t`.
+   * **L** defines a wide string literal with characters of type `wchar_t`.

For example:

```
```c
L"hello"    // defines 'hello' as wchar_t string literal
```
```

The initial R of a raw string can be preceded by an encoding prefix.

See Chapter 16 for details about using different encodings for internationalization.

# 3.1.7 Keyword noexcept

C++11 provides the keyword `noexcept`. It can be used to specify that a function cannot throw — or is not prepared to throw. For example:

```
```c
void foo () noexcept;
```
```

declares that `foo()` won't throw. If an exception is not handled locally inside `foo()` — thus, if `foo()` throws — the program is terminated, calling `std::terminate()`, which by default calls `std::abort()` (*see Section 5.8.2, page 162*).*

`noexcept` targets a lot of problems (empty) exception specifications have. To quote from [*N3051: DeprExpSpec*] (with friendly permission by Doug Gregor):

+   * ***Runtime checking:*** C++ exception specifications are checked at runtime rather than at compile time, so they offer no programmer guarantees that all exceptions have been handled. The runtime failure mode (calling `std::unexpected()`) does not lend itself to recovery.
+   * ***Runtime overhead:*** Runtime checking requires the compiler to produce additional code that also hampers optimizations.