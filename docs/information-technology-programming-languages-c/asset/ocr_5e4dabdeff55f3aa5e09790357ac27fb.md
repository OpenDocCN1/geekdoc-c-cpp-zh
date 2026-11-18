+   (1.20) — ptr_fun,
+   (1.21) — random_shuffle,
+   (1.22) — set_unexpected,
+   (1.23) — unary_function,
+   (1.24) — unexpected, and
+   (1.25) — unexpected_handler.

# ## 20.5.4.3.2 Macro names [macro.names]

+   1 A translation unit that includes a standard library header shall not #define or #undef names declared in any standard library header.
+   2 A translation unit shall not #define or #undef names lexically identical to keywords, to the identifiers listed in Table 4, or to the attribute-tokens described in 10.6.

# ## 20.5.4.3.3 External linkage [extern.names]

+   1 Each name declared as an object with external linkage in a header is reserved to the implementation to designate that library object with external linkage,177 both in namespace std and in the global namespace.
+   2 Each global function signature declared with external linkage in a header is reserved to the implementation to designate that function signature with external linkage.178
+   3 Each name from the C standard library declared with external linkage is reserved to the implementation for use as a name with extern "C" linkage, both in namespace std and in the global namespace.
+   4 Each function signature from the C standard library declared with external linkage is reserved to the implementation for use as a function signature with both extern "C" and extern "C++" linkage,179 or as a name of namespace scope in the global namespace.

# ## 20.5.4.3.4 Types [extern.types]

+   1 For each type T from the C standard library,180 the types :T and std::T are reserved to the implementation and, when defined, :T shall be identical to std::T.

# ## 20.5.4.3.5 User-defined literal suffixes [usrlit.suffix]

+   1 Literal suffix identifiers (16.5.8) that do not start with an underscore are reserved for future standardization.

# ## 20.5.4.4 Headers [alt.headers]

+   1 If a file with a name equivalent to the derived file name for one of the C++ standard library headers is not provided as part of the implementation, and a file with that name is placed in any of the standard places for a source file to be included (19.2), the behavior is undefined.

# ## 20.5.4.5 Derived classes [derived.classes]

+   1 Virtual member function signatures defined for a base class in the C++ standard library may be overridden in a derived class defined in the program (13.3).

177) The list of such reserved names includes errno, declared or defined in <cerrno>.
178) The list of such reserved function signatures with external linkage includes setjmp(jmp_buf), declared or defined in <csetjmp>, and va_end(va_list), declared or defined in <cstdarg>.
179) The function signatures declared in <cuchar>, <cwchar>, and <cwctype> are always reserved, notwithstanding the restrictions imposed in subclause 4.5.1 of the C standard for these headers.
180) The types wchar_t, char8_t, char16_t, char32_t, wint_t, ct_rune_t, idiv_t, lldiv_t, size_t, sig_atomic_t, size_t, time_t, tm, va_list, wctrans_t, wctype_t, and wint_t.