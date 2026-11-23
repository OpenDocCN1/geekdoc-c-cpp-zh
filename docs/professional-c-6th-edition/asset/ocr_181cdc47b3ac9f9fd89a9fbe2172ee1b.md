use std::make_format_args() to do so. Here's an example:

```
```cpp
enum class Language { English, Dutch };

string_view GetLocalizedFormat(Language language)
{
    switch (language) {
    case Language::English: return "Numbers: {0} and {1}.";
    case Language::Dutch: return "Getallen: {0} en {1}.";
    }
}

int main()
{
    Language language { Language::English };
    vprint_unicode(GetLocalizedFormat(language), make_format_args(1, 2));
    printIn("");
    language = Language::Dutch;
    vprint_unicode(GetLocalizedFormat(language), make_format_args(1, 2));
}
```
```

The output is:

+   - Numbers: 1 and 2.
+   - Getallen: 1 en 2.

The following call using `print()` does not compile as it requires a compile-time constant format string:

```
```cpp
print(GetLocalizedFormat(Language), 1, 2);
```
```

# ## Handling Errors in Non-Compile-Time Constant Format Strings

When format strings are verified at run time, instead of at compile time, `std::format_error` exceptions are thrown for any format string error. As explained earlier, functions such as `std::format()`, `print()`, and `println()` never throw such exceptions as the format strings are all verified at compile time. However, functions such as `std::vformat()` and `vprint_unicode()` (see the previous section) don't require the format string to be constant and hence don't verify them at compile time but at run time. These functions might throw `format_error` exceptions. Here is an example:

```
```cpp
try {
    vprint_unicode("An integer: {5}", make_format_args(42));
} catch (const format_error& caught_exception) {
    printIn("{}", caught_exception.what()); // "Argument not found."
}
```
```

Now, let's investigate how powerful format specifiers really are.

# ## Format Specifiers

As mentioned earlier, a format string can contain replacement fields delimited by curly brackets. Inside those curly brackets can be a string in the format `[index]:[specifier]`. This section discusses the format specifier part of the replacement field. `index` is discussed earlier.