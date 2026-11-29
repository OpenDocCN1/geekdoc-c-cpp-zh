+   __FILE__ : name of current source file.

+   __LINE__ : source line number within the current source file.

+   __FUNC__ : an implementation-defined C-style string naming the current function.

+   __STDC_HOSTED__ : 1 if the implementation is hosted (§6.1.1); otherwise 0.

In addition, a few macros are conditionally defined by the implementation:

+   __STDC__ : defined in a C compilation (and not in a C++ compilation)

+   __STDC_MB_MIGHT_NEQ_WC__ : 1 if, in the encoding for wchar_t, a member of the basic character set (§6.1) might have a code value that differs from its value as an ordinary character literal

+   __STDCPP_STRICT_POINTER_SAFETY__ : 1 if the implementation has strict pointer safety (§34.5); otherwise undefined.

+   __STDCPP_THREADS__ : 1 if a program can have more than one thread of execution; otherwise undefined.