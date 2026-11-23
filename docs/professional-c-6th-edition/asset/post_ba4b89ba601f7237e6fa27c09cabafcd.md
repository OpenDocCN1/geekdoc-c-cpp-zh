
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
auto [ptr, error] { to_chars(out.data(), out.data() + out.size(), value1) };
if (error == errc{}) { println("{}", out); /* Conversion successful. */ }
```

## Converting from Strings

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

```
double value2;
auto [ptr2, error2] { from_chars(out.data(), out.data() + out.size(), value2) };
if (error2 == errc()) {
 if (value1 == value2) {
 println("Perfect roundtrip");
 } else {
 println("No perfect roundtrip!?");
 }
}
```

## The std::string_view Class

Before C++17, there was always a dilemma of choosing the parameter type for a function that accepted a read-only string. Should it be a const char*? In that case, if a client had an std::string available, they had to call c_str() or data() on it to get a const char*. Even worse, the function would lose the nice object-oriented aspects of string and all its nice helper member functions. Maybe the parameter could instead be a const string&? In that case, you always needed a string. If you passed a string literal, for example, the compiler silently created a temporary string object that contained a copy of your string literal and passed a reference to that object to your function, so there was a bit of overhead. Sometimes people would write multiple overloads of the same function—one that accepted a const char* and another that accepted a const string&—but that was obviously a less-than-elegant solution.

Since C++17, all those problems are solved with the introduction of the std::string_view class, which is an instantiation of the std::basic_string_view class template, and defined in string_view. A string_view is basically a drop-in replacement for const string& but without the overhead. It never copies strings! A string_view provides a read-only view of a string and supports an interface similar to string, including the contains() member function introduced in C++23. One exception is the absence of c_str(), but data() is available. On the other hand, string_view does add the member functions remove_prefix(size_t) and remove_suffix(size_t), which shrink a string by advancing the starting pointer by a given offset or by moving the end pointer backward by a given offset. Just like for string, starting with C++23, constructing a string_view from nullptr results in a compilation error.

If you know how to use std::string, then using a string_view is straightforward, as the following example code demonstrates. The extractExtension() function extracts and returns from a given filename the extension including the dot character. Note that string_views are usually passed by value because they are extremely cheap to copy. They just contain a pointer to, and the length of, a string. The rfind() member function searches a string for another given string or character starting from the back. The substr() member function called on a string_view returns a string_view, which is passed to a string constructor to convert it to a string and then returned from the function.

```
string extractExtension(string_view filename)
{
 // Return a copy of the extension.
 return string { filename.substr(filename.rfind('.')) };
 }
```

This function can be used with all kinds of different strings:

```
string filename { R"*(c:\temp\my file.ext)*" };
println("C++ string: {}", extractExtension(filename));

const char* cstring { R"*(c:\temp\my file.ext)*" };
println("C string: {}", extractExtension(cstring));

println("Literal: {}", extractExtension(R"*(c:\temp\my file.ext)*"));
```

There is not a single copy of the argument being made in all these calls to extractExtension(). The filename parameter of the extractExtension() function is just a pointer and a length. This is all very efficient.

There is also a string_view constructor that accepts any raw buffer and a length. This can be used to construct a string_view out of a string buffer that is not NUL (\0) terminated. It is also useful when you do have a NUL-terminated string buffer, but you already know the length of the string, so the string_view constructor does not need to count the number of characters again. Here is an example:

```
const char* raw { /* ... */ };
size_t length { /* ... */ };
println("Raw: {}", extractExtension({raw, length}));
```

The last line can also be written more explicitly as follows:

```
println("Raw: {}", extractExtension(string_view{raw, length}));
```

Finally, you can also construct a string_view from a common range, which is a range based on iterators and, since C++23, from a modern range. Iterators, common ranges, and modern ranges are discussed in Chapter 17, “Understanding Iterators and the Ranges Library.”

> NOTE Use an std::string_view instead of const string& or const char* whenever a function requires a read-only string as one of its parameters.

You cannot implicitly construct a string from a string_view. This is prohibited to prevent accidentally copying the string in a string_view, as constructing a string from a string_view always involves copying the data. To convert a string_view to a string, use an explicit string constructor. That is exactly what the return statement in extractExtension() does:

```
return string{filename.substr(filename.rfind('.'))};
```

For the same reason, you cannot concatenate a string and a string_view. The following code does not compile:

```
string str {"Hello"};
string_view sv {"world"};
auto result {str + sv}; // Error, does not compile!
```

Instead, convert the string_view to a string using a string constructor:

```
auto result1 { str + string { sv } };
```

Or, use append():

```
string result2 { str };
result2.append(sv.data(), sv.size());
```

> WARNING Functions returning a string should return a const string& or a string, but not a string_view. Returning a string_view would introduce the risk of invalidating the returned string_view if, for example, the string to which it refers needs to reallocate.

> WARNING Storing a const string& or a string_view as a data member of a class requires you to make sure the string to which they refer stays alive for the duration of the object's lifetime. It's strongly recommended to store an std::string instead.

## std::string_view and Temporary Strings

A string_view should not be used to store a view of a temporary string. Take the following example:

```
string s { "Hello" };
string_view sv { s + " World!" };
println("{}", sv);
```

This code snippet has undefined behavior, i.e., what happens when running this code depends on your compiler and compiler settings. It might crash, it might print "ello World" (without the letter H), and so on. Why is this undefined behavior? The initializer expression for the string_view results in a temporary string with the "Hello World!" contents. The string_view then stores a pointer to this temporary string. At the end of the second line of code, this temporary string is destroyed, leaving the string_view with a dangling pointer.

> WARNING Never use std::string_view to store a view of temporary strings.

## std::string_view Literals

You can use the standard literal sv to interpret a string literal as an std::string_view. Here's an example:

```
auto sv { "My string_view"sv };
```
