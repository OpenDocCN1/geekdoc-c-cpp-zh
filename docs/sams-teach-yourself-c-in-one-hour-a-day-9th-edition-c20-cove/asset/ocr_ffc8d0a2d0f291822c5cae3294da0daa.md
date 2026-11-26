malfunction.

String classes solve these problems for you. The STL string classes `std::string`, which models a character string, and `std::wstring`, which models a wide character string, help you in the following ways:

+   - Reduce the effort of string creation and manipulation
+   - Increase the stability of the application being programmed by internally managing memory allocation details
+   - Feature copy constructor and assignment operators that automatically ensure that member strings get correctly copied
+   - Supply useful utility functions that help in truncating, finding, and erasing
+   - Provide operators that help in comparisons
+   - Let you focus on your application's primary requirements rather than on string manipulation details

> **Note**
> 
> Both `std::string` and `std::wstring` are actually template specializations of the same class—namely `std::basic_string<>` for types `char` and `wchar_t`, respectively. When you have learned how to use one, you can use the same methods and operators on the other.

You will soon learn some useful helper functions that STL string classes supply, using `std::string` as an example.

# Working with the STL String Class

The most commonly used string functions are

+   - Copying
+   - Concatenating
+   - Finding characters and substrings
+   - Truncating
+   - String reversal and case conversions, which are achieved using algorithms provided by the standard library

> **Tip**
> 
> To use the class `std::string`, include the header:
> 
> ```cpp
> #include <string>
> ```