```
int main() {
    int flag = std::ios_base::hex;
    std::cout.setf(flag); // error: setf does not take argument of type int
    return 0;
}
```

# C.3 C standard library [diff.library]

1 This subclause summarizes the contents of the C++ standard library included from the Standard C library: It also summarizes the explicit changes in definitions, declarations, or behavior from the Standard C library noted in other subclauses (17.6.1.2, 18.2, 21.7).

2 The C++ standard library provides 57 standard macros from the C library, as shown in Table 149.

3 The header names (enclosed in < and >) indicate that the macro may be defined in more than one header. All such definitions are equivalent (3.2).

| assert | HUGE_VAL | NULL <cstring> | SIGINT | va_end |
| BUFSIZ | LC_ALL | NULL <ctime> | SIGSEGV | va_start |
| CLOCKS_PER_SEC | LC_COLLATE | NULL <cwchar> | SIGTERM | WCHAR_MAX |
| EDOM | LC_CTYPE | offsetof | SIG_DFL | WCHAR_MIN |
| EILSEQ | LC_MONETARY | RAND_MAX | SIG_ERR | WEOF <cwchar> |
| EOF | LC_NUMERIC | SEEK_CUR | SIG_IGN | WEOF <cwctype> |
| ERANGE | LC_TIME | SEEK_END | stderr | _IOFBF |
| errno | L_tmpnam | SEEK_SET | stdin | _IOLBF |
| EXIT_FAILURE | MB_CUR_MAX | setjmp | stdout | _IONBF |
| EXIT_SUCCESS | NULL <locale> | SIGABRT | TMP_MAX | |
| FILENAME_MAX | NULL <stddef> | SIGFPE | va_arg | |
| FOPEN_MAX | NULL <cstdint> | SIGILL | va_copy | |

4 The C++ standard library provides 57 standard values from the C library, as shown in Table 150.

| CHAR_BIT | FLT_DIG | INT_MIN | MB_LEN_MAX |
| CHAR_MAX | FLT_EPSILON | LDBL_DIG | SCHAR_MAX |
| CHAR_MIN | FLT_MANT_DIG | LDBL_EPSILON | SCHAR_MIN |
| DBL_DIG | FLT_MAX | LDBL_MANT_DIG | SHRT_MAX |
| DBL_EPSILON | FLT_MAX_10_EXP | LDBL_MAX | SHRT_MIN |
| DBL_MANT_DIG | FLT_MAX_EXP | LDBL_MAX_10_EXP | UCHAR_MAX |
| DBL_MAX | FLT_MIN | LDBL_MAX_EXP | UINT_MAX |
| DBL_MAX_10_EXP | FLT_MIN_10_EXP | LDBL_MIN | ULONG_MAX |
| DBL_MAX_EXP | FLT_MIN_EXP | LDBL_MIN_10_EXP | USRT_MAX |
| DBL_MIN | FLT_RADIX | LDBL_MIN_EXP | |
| DBL_MIN_10_EXP | FLT_ROUNDS | LONG_MAX | |
| DBL_MIN_EXP | INT_MAX | LONG_MIN | |

5 The C++ standard library provides 20 standard types from the C library, as shown in Table 151.

6 The C++ standard library provides 2 standard structs from the C library, as shown in Table 152.

7 The C++ standard library provides 209 standard functions from the C library, as shown in Table 153.

§ C.3