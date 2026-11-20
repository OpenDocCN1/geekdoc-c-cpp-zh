
The latter only allows for left and right alignment (the default).

The example below utilizes center alignment and the character “*” as a fill character:

```
"**********centered**********"
```

```
fmt::format("{:*^30}", "centered");
```

With printf, the same formatting is difficult to obtain.

## EXTENSIBILITY

The API and the format string syntax are both designed to be extensible. Users can add parsing and formatting techniques for these types, and the mini-language can be expanded to include user-defined types.

A replacement field in a format string has the following general syntax:

```
replacement-field := '{' [arg-id] [':' format-spec] '}'
```

For built-in types, format-spec is preset; however, for user-defined types, it can be modified.

By adding a format value overload for tm:

```
void format_value(fmt::buffer& buf, const tm& tm, fmt::context& ctx);
```

The format value function parses the section of the format string that corresponds to the current argument and uses the format or the buffer API to format the value into buf.

If the ostream << insertion operator is available, the default implementation of format value uses it.

## SAFETY

Instead of using the <cstdarg> method, formatting functions use variadic templates. The type information is automatically collected and given to formatters, ensuring type safety and eliminating the need for many print specifiers. To avoid the typical printf buffer overflow problems, buffer management is automated.

## LOCALE SUPPORT

Many use cases do not necessitate internationalization but do necessitate fast throughput when delivered via a server, as mentioned in P0067R1: Elementary string conversions. Various text-based interchange formats are among them, such as JSON or XML. N4412: iostreams Shortcomings underlines the importance of locale-independent shortcuts techniques for converting integers to strings and floating-point values to strings. As a result, a user should have easy discretion over employing locales during formatting.

## POSITIONAL ARGUMENTS

Because various languages have varied word orders, the ability to alter formatting arguments is crucial for localization. Consider the following scenario:

```
printf("String '%s' has %d characters\n",
       string, length(string)));
```

POSIX positional parameters are used. These positioning specifiers, however, are not transferable. Because they are interleaved with sections of the literal text, C++ I/O streams do not enable such reordering of parameters by design:

```
cout << "String '" << string << "' has " << length(string) << " characters\n";
```

Positional and automatically numbered arguments are both allowed in the present proposal. Example:

```
fmt::format("String '{}' has {} characters\n", string, length(string));
```

## PERFORMANCE

The performance of the formatting library was taken into consideration when it was created. It aims to keep the number of virtual function calls and dynamic memory allocations per formatting operation as low as possible. It should be feasible to eliminate them entirely by using an appropriate API for formatting output that can fit within a fixed-size buffer created on the stack.

To this purpose, the fmt::basic_buffer template is used to represent a buffer abstraction. A buffer is a continuous piece of memory that may be accessed directly and can increase in size if necessary. During formatting, just one virtual function, grow, has to be called, and it's only when the buffer isn't big enough.

Locale-independent formatting is also more efficient to implement than locale-aware formatting. However, rather than improving performance, the former's primary objective is to serve certain use cases.

## BINARY FOOTPRINT

Each formatting function that utilizes variadic templates is a tiny inline wrapper over its non-variadic equivalent to reduce binary code size. This wrapper uses fmt::make_args to construct an object representing an array of argument references, then calls the non-variadic function to perform the real job. The format variadic function, for example, uses the vformat variable.

If the number of arguments is minimal, several argument-type codes can be merged and given as a single integer to a formatting function. Because the kinds of arguments are known at build time, this can be an integer constant for which no code is written except to store it according to calling conventions.

This will produce a compact per-call binary code that sets argument pointers and packed argument type codes on the stack and executes a formatting function, assuming a decent optimizing compiler.

## NULL-TERMINATED STRING VIEW

Instead of using a basic string view, the formatting library utilizes a basic cstring view, which is a null-terminated string view. The code is somewhat smaller and faster because the string size, which isn't utilized, doesn't have to be computed and provided. It's also easier to parse with a termination character.

## Header <format> synopsis

```
namespace std {
namespace fmt {

template <class Cont>
class basic_arg;

template <class Visit, class Cont>
see below vis(Visit& vis, basic_arg<Cont> arg();

template <class Cont, class ...Args>
class arg_store;

template <class Cont>
class basic_args;

template <class Char>
class basic_cont;

typedef basic_context<char> context;
typedef basic_args<Cont> args;

template <class ...Args>
arg_store<context, Args...> make_args(const Args&... args);

template <class Cont, class ...Args>
arg_store<context, Args...> make_args(const Args&... args);

template <class Char>
class basic_buffer;

typedef basic_buffer<char> buffer;

template <class Char>
class basic_cstring_view;

typedef basic_cstring_view<char>
cstring_view;

class format_error;

template <class ...Args>
string format(cstring_view format_str,
const Args&... args);

string vformat(cstring_view format_str,
args args);

template <class ...Args>
string format_to(buffer& buf, cstring_view format_str, const Args&... args);

string vformat_to(buffer& buf, cstring_view format_str, args args);

template <class Char, class T>
void format_value(basic_buffer<Char>& buf, const T& value, basic_context<Char>& ctx);
} // namespace fmt
} // namespace std
```

## FORMAT STRING SYNTAX

Replacement fields are included in curly brackets in format strings. Anything not included in brackets is considered literal text, and it is copied to the output unmodified. By doubling { and }, a brace character can be incorporated in the actual text.

### A replacement field's syntax:

```
replacement-field is '{' [arg-id] [':' format-spec] '}'
```

```
arg-id is integer
integer is digit+
digit is '0'...'9'
```

The replacement field can begin with an arg-id, which identifies the argument whose value is to be prepared and included in the output rather than the replacement field. Optionally, a format-spec is appended to the arg-id, which is preceded by a colon ":". These define a format for the replacement value that is not the default.

### Here are some examples of basic format strings:

```
"First, thou shalt count to {0}"
"Bring me a {}"
"From {} to {}"
```

The format-spec parameter determines the presentation of the value, including field width, alignment, padding, decimal precision, and other features. Each value can specify its own formatting mini-language or format-spec interpretation.

## FORMAT SPECIFICATION MINI-LANGUAGE

Format specifications are used to describe how individual values are displayed in replacement fields within a format string. Every formattable type can specify how the format specification should be interpreted.

Although some of the formatting choices are only available by numeric types, most built-in types implement the following options for format requirements.

A standard format specifier takes the following general form:

```
format-spec ::= [[fill] align] [sign]
["#"] ["0"] [width] ["." precision] [type]
fill ::= <a character other than '{' or '}'>
align ::= "<", ">", "=", "^"
sign ::= "+", "-", " "
width ::= integer. {'[' arg-id ']'}
precision ::= integer. {'[' arg-id ']'}
type ::= int-type, "a", "A", "c",
"e", "E", "f", "F", "g", "G", "p",
"s"
int-type ::= "b", "B", "d", "o",
"x", "X"
```

Any character other than '{' or '}' can be used as the fill character. The character after the fill character, which must be one of the alignment possibilities, indicates a fill character. The fill character and the alignment option are presumed to be missing if the second character of format-spec is not a valid alignment option.

The following are the definitions of the various alignment options:

| Option | Meaning |
|---|---|
| "<" | Within the remaining space, forces the field to be left-aligned. |
| ">" | Within the available space, forces the field to be right-aligned. |
