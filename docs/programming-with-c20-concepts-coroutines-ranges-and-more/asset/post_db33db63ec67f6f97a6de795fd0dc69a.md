
![](img/bbaff37bce544830ce49dff9e08d5e59_155_0.png)

Figure 5.1: Standard format specifiers of std::format.

### 5.2.2 Escaping

With a format string, we look at a situation where we want the format string to contain a character that is the marker of a format specifier. For example, with printf, we have to escape % by doubling it. This is of course an advantage of system with no format string like iostream. As std::format uses curly braces to mark a format specifier we need to escape them, as soon as we like to have such a character in the format string. The way this is done is similar to printf, the start and end marker is just duplicated.

```
std::format("Having the }} in a {}.", "string");
```

### 5.2.3 Localization

By default, all formatting of std::format is locale-independent. That means that the digit separator of a float does not change by changing the system's locale. The same is true for the thousands separator.

Should we want a certain argument to be printed in a localized format, we have to add L to the format specifier before the type. That way, the system's current locale is used to format the format argument. Should we need to change the locale only for one formatting and this should be a certain locale, we can use one of the std::format overloads, which takes a std::locale as the first argument.

Below we have a short program that uses the different ways to apply localization to the double π and the integer 1024.

```
const double pi = 3.14;
const int i = 1'024;
```

```
// A Create a German locale
const auto locDE = std::locale("de_DE.UTF-8"s);
// B Create a US locale
const auto locUS = std::locale("en_US.UTF-8"s);

std::cout << "double with format(loc, ...)\n";
std::cout << std::format(locUS, " in US: {:L}\n", pi);
std::cout << std::format(locDE, " in DE: {:L}\n", pi);

std::cout << "\nint with format(loc, ...)\n";
std::cout << std::format(locUS, "1'024 in US: {:L}\n", 1);
std::cout << std::format(locDE, "1'024 in DE: {:L}\n", 1);

// C Simulate a different system locale
std::locale::global(locUS);
std::cout
<< "\nint with format(...) after setting global loc\n";
std::cout << std::format("1'024 in US: {:L}\n", 1);
```

In [A] and [B], we create two locales, one for German and one for US. These two locales are then used together with std::format and :L to format π and the integer. After that, in [C] a different system locale is simulated, and the integer is printed again. This time with std::format without a dedicated locale. The resulting output of this program as the following:

```
$ ./a.out
double with format(loc, ...)
in US: 3.14
in DE: 3,14

int with format(loc, ...)
1'024 in US: 1,024
1'024 in DE: 1024

int with format(...) after setting global loc
1'024 in US: 1,024
```

To summarize, without L, the output of std::format is locale-independent. With L plain, std::format uses the system locale. For creating a specific localized format, we can set up a locale with std::locale and pass this locale as the first argument to std::format.

Table 5.1: Supported std::format specifiers

| Type | Prefix | Meaning | Optional |
| :--- | :--- | :--- | :--- |
| b | 0b | Binary representation | |
| B | 0B | Binary representation | |
| c | | Single character | ✓ |
| d | | Integer or char | ✓ |
| o | 0 | Octal representation | |
| x | 0x | Hexadecimal representation | |
| X | 0X | Same as x, but with upper case letters | |
| s | | Copy string to output, or true/false for a bool | ✓ |
| a | 0x | Print float as hexadecimal representation | |
| A | 0X | Same as a, but with upper case letters | |
| e | | Print float in scientific format with precision of 6 as default | |
| E | | Same as e, just the exponent is indicated with E | |
| f | | Fixed formatting of a float with precision of 6 | |
| F | | Same as f, just the exponent is indicated with E | |
| g | | Standard formatting of a float with precision of 6 | ✓ |
| G | | Same as g, just the exponent is indicated with E | |
| p | 0x | Pointer address as hexadecimal representation | ✓ |

### 5.2.4 Formatting floating-point numbers

The default formatting for floating-point numbers with std::format is interesting. The idea is to keep the provided value, but show only the required parts. What does that mean? For example, if you have a floating-point number that has trailing zeros after the decimal separator, they get cut. However, if there is only one after the decimal point, the following zero is kept. Here is some code that illustrates my words:

```
const double pi = 3.1400;
const double num = 2.0;

std::string s = std::format("pi {}, num {}", pi, num);
```

Below you see the full output:

```
$ ./a.out
pi 3.14, num 2.0
```

As we can see, the output of the numbers is then 3.14 and 2.0. Exactly what we provided with no additional zeros added after the separator.

## 5.3 Formatting a custom type

Let's explore the power of std::format further. The std::format example lacks reusability. For iostream, we can provide an overload for our type of operator<<. printf does allow to register custom convert functions in the GNU libc, but that is somewhat clumsy. What does std::format provide for us there?

The good news is, std::format has a well-defined API for custom formatters, much like iostream. As std::format has no stream operator, there is a struct template std::formatter<T> which we need to specialize for our type. This type provides two methods we must provide:

- constexpr auto parse(format_parse_context& ctx)
- auto format(const T& t, format_context& ctx)

### 5.3.1 Writing a custom formatter

The first one, parse, allows us to parse the format specifier. For now, let's say that we don't like to do anything special there.

The second method, format, does the actual formatting of the data. For a first attempt, we simply move our existing std::format line into this method. In format, we then use std::format_to to format the data into the existing format_context ctx. In code, we have this:

```
template<>
struct std::formatter<StockIndex> {
    constexpr auto parse(format_parse_context& ctx)
    {
        return ctx.begin();
    }

    auto format(const StockIndex& index, format_context& ctx)
    {
        return std::format_to(ctx.out(),
            "{{:10}} {:8.2f} {:>6.2f} {:.2f}%",
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent());
    }
};
```

All we have to do now is to pass empty curly braces and a StockIndex object to std::format. Very much like iostream before, we have now a reusable and consistent way of formatting our stock-index data:

```
for(const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}
```

Now, are you curious whether we can do better than with iostream? As an observant reader, you have spotted the parse method I did not get into so far.

### 5.3.2 Parsing a custom format specifier

The parse method gives us great fine control of the desired output. For this exercise, suppose we want more than just printing all the information in a stock index. We like to have the following options:

- Printing the entire information as before, using empty curly braces.
- Printing the entire information as before, but with a plus sign in front of the points and percentage difference, using p as a format specifier.
- Printing the name of the index and the current points, using s as a format specifier.

By parsing the format specifier provided as format_parse_context in parse, we can change the behavior of std::format based on this information.

```
template<>
struct std::formatter<StockIndex> {
    enum class IndexFormat { Normal, Short, WithPlus };
    IndexFormat indexFormat{IndexFormat::Normal};
    constexpr auto parse(format_parse_context& ctx)
    {
        auto it = ctx.begin();
        auto end = ctx.end();
        if((it != end) && (*it == 's')) {
            indexFormat = IndexFormat::Short;
            ++it;
        }
```
