Here, FloatT can be any floating-point type, e.g., float, double, or long double. Formatting can be specified with a combination of chars_format flags.

```
enum class chars_format {
    scientific, // Style: (-)d.ddddEdd
    fixed, // Style: (-)ddd.ddd
    hex, // Style: (-)0xhhhhhhpdd (Note: no 0x1)
    general = fixed | scientific // See next paragraph.
};
```

The default format is chars_format::general, which causes to_chars() to convert the floating-point value to a decimal notation in the style of (-)ddd.ddd or to a decimal exponent notation in the style of (-)d.ddddEdd, whichever results in the shortest representation with at least one digit before the decimal point (if present). If a format but no precision is specified, the precision is automatically determined to result in the shortest possible representation for the given format, with a maximum precision of six digits. Here is an example:

```
double value1 { 0.314 };
string out(BufferSize, ' '); // A string of BufferSize space characters.
auto [ptr, error] { to_chars(out.data(), out.data() + out.size(), value) };
if (error == errc{}) { println("{}", out); /* Conversion successful. */ }
```

# Converting from Strings

For the opposite conversion—that is, converting character sequences into numerical values—the following set of functions is available:

```
from_chars_result from_chars(const char* first, const char* last, IntegerT& value,
                             int base = 10);
from_chars_result from_chars(const char* first, const char* last, FloatT& value,
                             chars_format format = chars_format::general);
```

Here, from_chars_result is a type defined as follows:

```
struct from_chars_result {
    const char* ptr;
    errc ec;
};
```

The ptr member of the result type is a pointer to the first character that was not converted, or it equals last if all characters were successfully converted. If none of the characters could be converted, ptr equals first, and the value of the error code will be errc::invalid_argument. If the parsed value is too large to be representable by the given type, the value of the error code will be errc::result_out_of_range. Note that from_chars() does not skip any leading whitespace.

The perfect round-tripping feature of to_chars() and from_chars() can be demonstrated as follows:

```
double value1 { 0.314 };
string out(BufferSize, ' '); // A string of BufferSize space characters.
auto [ptr, error] { to_chars(out.data(), out.data() + out.size(), value1) };
if (error == errc{}) { println("{}", out); /* Conversion successful. */ }
```