Choose names to reflect the meaning of an entity rather than its implementation. For example, `phone_book` is better than `number_vector` even if the phone numbers happen to be stored in a `vector` (§4.4). Do not encode type information in a name (e.g., `pcname` for a name that’s a `char*` or `icount` for a count that’s an `int`) as is sometimes done in languages with dynamic or weak type systems:

+   - Encoding types in names lowers the abstraction level of the program; in particular, it prevents generic programming (which relies on a name being able to refer to entities of different types).
+   - The compiler is better at keeping track of types than you are.
+   - If you want to change the type of a name (e.g., use a `std::string` to hold the name), you’ll have to change every use of the name (or the type encoding becomes a lie).
+   - Any system of type abbreviations you can come up with will become overelaborate and cryptic as the variety of types you use increases.

Choosing good names is an art.

Try to maintain a consistent naming style. For example, capitalize names of user-defined types and try names of non-entity types with a lowercase letter (for example, `Shape` and `current_token`). Also, use all capitals for macros (if you must use macros (§12.6); for example, `HACK`) and never for non-macros (not even for macro-constants). Use underscores to separate words in an identifier; `number_of_elements` is more readable than `numberOfElements`. However, consistency is hard to achieve because programs are typically composed of fragments from different sources and several different reasonable styles are in use. Be consistent in your use of abbreviations and acronyms. Note that the language and the standard library use lowercase for types; this can be seen as a hint that they are part of the standard.

# 6.3.3.1 Keywords

The C++ keywords are:

| alignas | alignof | and | and_eq | asm | auto |
| :--- | :--- | :--- | :--- | :--- | :--- |
| bitand | bitor | bool | break | case | catch |
| char | char16_t | char32_t | class | compl | const |
| constexpr | const_cast | continue | decltype | default | delete |
| do | double | dynamic_cast | else | enum | explicit |
| extern | false | float | for | friend | goto |
| if | inline | int | long | mutable | namespace |
| new | noexcept | not | not_eq | nullptr | operator |
| or | or_eq | private | protected | public | register |
| reinterpret_cast | return | short | signed | sizeof | static |
| static_assert | static_cast | struct | switch | template | this |
| thread_local | throw | true | try | typedef | typeid |
| typename | union | unsigned | using | virtual | void |
| volatile | wchar_t | while | xor | xor_eq | |

In addition, the word `export` is reserved for future use.