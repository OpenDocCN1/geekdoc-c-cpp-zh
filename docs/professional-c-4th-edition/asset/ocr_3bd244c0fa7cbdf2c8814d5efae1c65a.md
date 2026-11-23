When you override a virtual method in a derived class, you are allowed to mark the overridden method as noexcept, even if the version in the base class is not noexcept. The opposite is not allowed.

# # Throw Lists (Deprecated/Removed)

Older versions of C++ allowed you to specify the exceptions a function or method intended to throw. This specification was called the throw list or the exception specification.

> > WARNING C++11 has deprecated, and C++17 has removed support for, exception specifications, except for noexcept and throw() which is equivalent to noexcept.

Because C++17 has officially removed support for exception specifications, this book does not use them, and does not explain them in detail. Even while exception specifications were still supported, they were used rarely. Still, this section briefly mentions them, so you will at least get an idea of what the syntax looked like in the unlikely event you encounter them in legacy code. Here is a simple example of the syntax, the readIntegerFile() function from earlier, with an exception specification:

```
vector<int> readIntegerFile(string_view fileName)
    throw(invalid_argument, runtime_error)
{
    // Remainder of the function is the same as before
}
```

If a function threw an exception that was not in its exception specification, the C++ runtime called std::unexpected() which by default called std::terminate() to terminate the application.

# # EXCEPTIONS AND POLYMORPHISM

As described earlier, you can actually throw any type of exception. However, classes are the most useful types of exceptions. In fact, exception classes are usually written in a hierarchy, so that you can employ polymorphism when you catch the exceptions.

# # The Standard Exception Hierarchy

You've already seen several exceptions from the C++ standard exception hierarchy: exception, runtime_error, and invalid_argument. Figure 14-3 shows the full hierarchy. For completeness, all standard exceptions are shown, including those thrown by parts of the Standard Library, which are discussed in later chapters.