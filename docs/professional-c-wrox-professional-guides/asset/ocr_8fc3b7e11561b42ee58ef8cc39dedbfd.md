| HEADER FILE NAME | CONTENTS |
|---|---|
| `<regex>` | Defines the regular expression library. See Chapter 14. |
| `<string>` | Defines the `basic_string` class template and the `typedef` instantiations of `string` and `wstring`. |
| `<system_error>` | Defines error categories and error codes. |
| `<tuple>` | Defines the `tuple` class template as a generalization of the `pair` class template. See Chapter 16. |
| `<type_traits>` | Defines type traits for use in template metaprogramming. See Chapter 20. |
| `<typeindex>` | Defines a simple wrapper for `type_info`, which can be used as an index type in associative containers and in unordered associative containers. |
| `<typeinfo>` | Defines the `bad_cast` and `bad_typeid` exceptions. Defines the `type_info` class, objects of which are returned by the `typeid` operator. See Chapter 8 for details on `typeid`. |
| `<utility>` | Defines the `pair` class template. See Chapter 12. |

# MATHEMATICAL UTILITIES

C++ provides some facilities for numeric processing. These capabilities are not described in detail in this book; for details, consult one of the Standard Library references listed in the Annotated Bibliography.

| HEADER FILE NAME | CONTENTS |
|---|---|
| `<complex>` | Defines the `complex` class template for processing complex numbers. |
| `<valarray>` | Defines `valarray` and related classes and class templates for processing mathematical vectors and matrices. |

# EXCEPTIONS

Exceptions and exception support are covered in Chapter 10. Two header files provide most of the requisite definitions, but some exceptions for other domains are defined in the header file for that domain.

| HEADER FILE NAME | CONTENTS |
|---|---|
| `<exception>` | Defines the `exception` and `bad_exception` classes, and the `set_unexpected()`, `set_terminate()`, and `uncaught_exception()` functions. |
| `<stdexcept>` | Non-domain-specific exceptions not defined in `<exception>`. |