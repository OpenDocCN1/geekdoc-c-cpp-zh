The identifiers in Table 4 have a special meaning when appearing in a certain context. When referred to in the grammar, these identifiers are used explicitly rather than using the identifier grammar production. Unless otherwise specified, any ambiguity as to whether a given identifier has a special meaning is resolved to interpret the token as a regular identifier.

# Table 4 — Identifiers with special meaning

| override | final |
|---|---|

In addition, some identifiers are reserved for use by C++ implementations and shall not be used otherwise; no diagnostic is required.

+   Each identifier that contains a double underscore `__` or begins with an underscore followed by an uppercase letter is reserved to the implementation for any use.

+   Each identifier that begins with an underscore is reserved to the implementation for use as a name in the global namespace.

# 2.11 Keywords

The identifiers shown in Table 5 are reserved for use as keywords (that is, they are unconditionally treated as keywords in phase 7) except in an `attribute-token` (7.6.1):

# Table 5 — Keywords

| alignas | continue | friend | register | true |
|---|---|---|---|---|
| alignof | decltype | goto | reinterpret_cast | try |
| asm | default | if | return | typedef |
| auto | delete | inline | short | typeid |
| bool | do | int | signed | typename |
| break | double | long | sizeof | union |
| case | dynamic_cast | mutable | static | unsigned |
| catch | else | namespace | static_assert | using |
| char | enum | new | static_cast | virtual |
| char16_t | explicit | noexcept | struct | void |
| char32_t | export | nullptr | switch | volatile |
| class | extern | operator | template | wchar_t |
| const | false | private | this | while |
| constexpr | float | protected | thread_local | |
| const_cast | for | public | throw | |

> [ Note: The export and register keywords are unused but are reserved for future use. — end note ]

Furthermore, the alternative representations shown in Table 6 for certain operators and punctuators (2.5) are reserved and shall not be used otherwise:

# Table 6 — Alternative representations

| and | and_eq | bitand | bitor | compl | not |
|---|---|---|---|---|---|
| not_eq | or | or_eq | xor | xor_eq | |