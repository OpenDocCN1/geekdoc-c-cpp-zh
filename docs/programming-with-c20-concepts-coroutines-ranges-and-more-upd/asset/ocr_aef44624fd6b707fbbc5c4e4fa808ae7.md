# Chapter 1

# Concepts:

# Predicates for strongly typed generic code

Templates have been with C++ since the early beginnings. Recent standard updates have added new facilities, such as variadic templates. Templates enable Generic Programming (GP), the idea of abstracting concrete algorithms to get generic algorithms. They can then be combined and used with different types to produce a wide variety of software without providing a dedicated algorithm for each type. GP or Template Meta-Programming (TMP) are powerful tools. For example, the Standard Template Library (STL) heavily uses them.

However, template code has always been a bit, well, clumsy. When we write a generic function, we only need to write the function once; then it can be applied to various different types. Sadly, when using the template with an unsupported type, finding any error requires a good understanding of the compiler's error message. All we needed to face such a compiler error message was a missing `operator<` that wasn't defined for the type. The issue was that we had no way of specifying the requirements to prevent the misuse, and at the same time, give a clear error message.