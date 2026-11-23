# std::string_view Literals

You can use the standard user-defined literal “sv” to interpret a string literal as an std::string_view. For example:

```
auto sv = "My string_view"sv;
```

The standard user-defined literal “sv” requires a using namespace std::string_view_literals; or using namespace std;.

# Nonstandard Strings

There are several reasons why many C++ programmers don’t use C++-style strings. Some programmers simply aren’t aware of the string type because it was not always part of the C++ specification. Others have discovered over the years that the C++ string doesn’t provide the behavior they need, and so have developed their own string type. Perhaps the most common reason is that development frameworks and operating systems tend to have their own way of representing strings, such as the CString class in Microsoft MFC. Often, this is for backward compatibility or to address legacy issues. When starting a project in C++, it is very important to decide ahead of time how your group will represent strings. Some things are for sure:

+   - You should not pick the C-style string representation.

+   - You can standardize on the string functionality available in the framework you are using, such as the built-in string features of MFC, QT, ...

+   - If you use std::string for your strings, then use std::string_view to pass read-only strings as parameters to functions; otherwise, see if your framework has support for something similar like string_views.

# SUMMARY

This chapter discussed the C++ string and string_view classes and what their benefits are compared to plain old C-style character arrays. It also explained how a number of helper functions make it easier to convert numerical values into strings and vice versa, and it introduced the concept of raw string literals.

The next chapter discusses guidelines for good coding style, including code documentation, decomposition, naming, code formatting, and other tips.