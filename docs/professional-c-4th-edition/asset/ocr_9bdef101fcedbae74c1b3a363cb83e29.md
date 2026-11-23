A raw-mode literal operator requires one parameter of type const char*, a zero-terminated C-style string. The following example defines the literal _i, but using a raw literal operator:

```
std::complex<long double> operator"" _i(const char* p)
{
    // Implementation omitted; it requires parsing the C-style
    // string and converting it to a complex number.
}
```

Using this raw-mode literal operator is exactly the same as using the cooked version.

# Standard User-Defined Literals

C++ defines the following standard user-defined literals. Note that these standard user-defined literals do not start with an underscore.

+   "> "s" for creating std::strings
+   For example: auto myString = "Hello World"s;
+   Requires a using namespace std::string_literals;

+   "> "sv" for creating std::string_views
+   For example: auto myStringView = "Hello World"sv;
+   Requires a using namespace std::string_view_literals;

+   "> "h", "min", "s", "ms", "us", "ns", for creating std::chrono::duration time intervals, discussed in Chapter 20
+   For example: auto myDuration = 42min;
+   Requires a using namespace std::chrono_literals;

+   "> "i", "il", "if" for creating complex numbers, complex<double>, complex<long double>, and complex<float>, respectively
+   For example: auto myComplexNumber = 1.3i;
+   Requires a using namespace std::complex_literals;

A using namespace std; also makes these standard user-defined literals available.

# HEADER FILES

Header files are a mechanism for providing an abstract interface to a subsystem or piece of code. One of the trickier parts of using headers is avoiding multiple includes of the same header file and circular references.

For example, suppose A.h includes Logger.h, defining a Logger class, and B.h also includes Logger.h. If you have a source file called App.cpp, which includes both A.h and B.h, you end up with duplicate definitions of the Logger class because the Logger.h header is included through A.h and B.h.

This problem of duplicate definitions can be avoided with a mechanism known as include guards. The following code snippet shows the Logger.h header with include guards. At the beginning of each header file, the #ifndef directive checks to see if a certain key has not been defined. If the end key has been defined, the compiler skips to the matching #endif, which is usually placed at the end