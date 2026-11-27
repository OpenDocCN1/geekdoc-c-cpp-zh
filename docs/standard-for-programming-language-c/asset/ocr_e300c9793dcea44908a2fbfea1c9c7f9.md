# # 21 Strings library

# ## 21.1 General

1 This Clause describes components for manipulating sequences of any non-array POD (3.9) type. Such types are called *char-like types*, and objects of char-like types are called *char-like objects* or simply *characters*.

2 The following subclauses describe a character traits class, a string class, and null-terminated sequence utilities, as summarized in Table 53.

Table 53 — Strings library summary

| Subclause | Header(s) |
| :--- | :--- |
| 21.2 Character traits | `<string>` |
| 21.3 String classes | `<string>` |
| 21.4 String view classes | `<string_view>` |
| 21.5 Null-terminated sequence utilities | `<cctype>`<br>`<cwctype>`<br>`<cstring>`<br>`<cwchar>`<br>`<cstdlib>`<br>`<cuchar>` |

# ## 21.2 Character traits

1 This subclause defines requirements on classes representing *character traits*, and defines a class template `char_traits<charT>`, along with four specializations, `char_traits<char>`, `char_traits<char16_t>`, `char_traits<char32_t>`, and `char_traits<wchar_t>`, that satisfy those requirements.

2 Most classes specified in Clauses 21.3 and 27 need a set of related types and functions to complete the definition of their semantics. These types and functions are provided as a set of member *typedef-names* and functions in the template parameter *traits* used by each such template. This subclause defines the semantics of these members.

3 To specialize those templates to generate a string or iostream class to handle a particular character container type CharT, that and its related character class Traits are passed as a pair of parameters to the string or iostream template as parameters `charT` and `traits`. Traits::`char_type` shall be the same as CharT.

4 This subclause specifies a class template, `char_traits<charT>`, and four explicit specializations of it, `char_traits<char>`, `char_traits<char16_t>`, `char_traits<char32_t>`, and `char_traits<wchar_t>`, all of which appear in the header `<string>` and satisfy the requirements below.

# ## 21.2.1 Character traits requirements

1 In Table 54, X denotes a Traits class defining types and functions for the character container type CharT; c and d denote values of type CharT; p and q denote values of type `const CharT*`; s denotes a value of type `CharT*`; n, i and j denote values of type `size_t`; e and f denote values of type `X::int_type`; pos denotes a value of type `X::pos_type`; state denotes a value of type `X::state_type`; and r denotes an lvalue of type CharT. Operations on Traits shall not throw exceptions.