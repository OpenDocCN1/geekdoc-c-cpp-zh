
| Position | Operator | Description |
|---|---|---|
| prefix | & | lvalue reference (§7.7.1) |
| prefix | && | rvalue reference (§7.7.2) |
| prefix | auto | function (using suffix return type) |
| postfix | [] | array |
| postfix | () | function |
| postfix | -> | returns from function |

Their use would be simple if they were all either prefix or postfix. However, *, [], and () were designed to mirror their use in expressions (§10.3). Thus, * is prefix and [] and () are postfix. The postfix declarator operators bind tighter than the prefix ones. Consequently, char* kings[] is an array of pointers to char, whereas char(*kings)[] is a pointer to an array of char. We have to use parentheses to express types such as “pointer to array” and “pointer to function”; see the examples in §7.2.

Note that the type cannot be left out of a declaration. For example:

```
const c = 7; // error: no type
gt(int a, int b) // error: no return type
{
    return (a>b) ? a : b;
}
unsigned ui; // OK: “unsigned” means “unsigned int”
long li; // OK: “long” means “long int”
```

In this, standard C++ differs from early versions of C and C++ that allowed the first two examples by considering int to be the type when none was specified (§44.3). This “implicit int” rule was a source of subtle errors and much confusion.

Some types have names composed out of multiple keywords, such as long long and volatile int.

Some type names don’t even look much like names, such as decltype(f(x)) (the return type of a call f(x); §6.3.6.3).

The volatile specifier is described in §41.4.

The alignas() specifier is described in §6.2.9.

## 6.3.2 Declaring Multiple Names

It is possible to declare several names in a single declaration. The declaration simply contains a list of comma-separated declarators. For example, we can declare two integers like this: int x, y;

```
// int x; int y;
```

Operators apply to individual names only – and not to any subsequent names in the same declaration. For example:

```
int* p, y;
```

```
// int* p; int y;
```

NOT int* y;

```
int x, *q; // int x; int* q;
```

```
int v[10], *pv; // int v[10]; int* pv;
```

Such declarations with multiple names and nontrivial declarators make a program harder to read and should be avoided.

### 6.3.3 Names

A name (identifier) consists of a sequence of letters and digits. The first character must be a letter.

The underscore character, _, is considered a letter. C++ imposes no limit on the number of characters in a name. However, some parts of an implementation are not under the control of the compiler writer (in particular, the linker), and those parts, unfortunately, sometimes do impose limits. Some run-time environments also make it necessary to extend or restrict the set of characters accepted in an identifier. Extensions (e.g., allowing the character $ in a name) yield nonportable programs. A C++ keyword (§6.3.3.1), such as new or int, cannot be used as a name of a user-defined entity.

Examples of names are:

- hello this_is_a_most_unusually_long_identifier_that_is_better_avoided
- DEFINED foo bAr
- u_name HorseSense
- var0 var1
- CLASS
- __class
- ____

Examples of character sequences that cannot be used as identifiers are:

- 012 a fool
- $sys
- class
- 3var
- pay.due foo'bar .name
- if

Nonlocal names starting with an underscore are reserved for special facilities in the implementation and the run-time environment, so such names should not be used in application programs. Similarly, names starting with a double underscore (__) or an underscore followed by an uppercase letter (e.g., __Foo) are reserved (§iso.17.6.4.3).

When reading a program, the compiler always looks for the longest string of characters that could make up a name. Hence, var10 is a single name, not the name var followed by the number 10.

Also, elseif is a single name, not the keyword else followed by the keyword if.

Uppercase and lowercase letters are distinct, so Count and count are different names, but it is often unwise to choose names that differ only by capitalization. In general, it is best to avoid names that differ only in subtle ways. For example, in some fonts, the uppercase “o” (O) and zero (0) can be hard to tell apart, as can the lowercase “l” (l), uppercase “i” (I), and one (1). Consequently, l0, lO, ll, lI, and III are poor choices for identifier names. Not all fonts have the same problems, but most have some.

Names from a large scope ought to have relatively long and reasonably obvious names, such as vector, Window_with_border, and Department_number. However, code is clearer if names used only in a small scope have short, conventional names such as x, i, and p. Functions (Chapter 12), classes (Chapter 16), and namespaces (§14.3.1) can be used to keep scopes small. It is often useful to keep frequently used names relatively short and reserve really long names for infrequently used entities.

Choose names to reflect the meaning of an entity rather than its implementation. For example, phone_book is better than number_vector even if the phone numbers happen to be stored in a vector (§4.4). Do not encode type information in a name (e.g., pcname for a name that’s a char* or icount for a count that’s an int) as is sometimes done in languages with dynamic or weak type systems:

- Encoding types in names lowers the abstraction level of the program; in particular, it prevents generic programming (which relies on a name being able to refer to entities of different types).
- The compiler is better at keeping track of types than you are.
- If you want to change the type of a name (e.g., use a std::string to hold the name), you’ll have to change every use of the name (or the type encoding becomes a lie).
- Any system of type abbreviations you can come up with will become overelaborate and cryptic as the variety of types you use increases.

Choosing good names is an art.

Try to maintain a consistent naming style. For example, capitalize names of user-defined types and start names of non-type entities with a lowercase letter (for example, Shape and current_token).

Also, use all capitals for macros (if you must use macros (§12.6); for example, HACK) and never for non-macros (not even for non-macro constants). Use underscores to separate words in an identifier. number_of_elements is more readable than numberOfElements. However, consistency is hard to achieve because programs are typically composed of fragments from different sources and several different reasonable styles are in use. Be consistent in your use of abbreviations and acronyms.

Note that the language and the standard library use lowercase for types; this can be seen as a hint that they are part of the standard.

### 6.3.3.1 Keywords

The C++ keywords are:

- alignas alignof
- and and_eq
- asm
- auto
- bitand bitor
- bool break
- case
- catch
- char char16_t
- char32_t
- class
- compl
- const
- constexpr const_cast
- continue decltype
- default
- delete
- do double
- dynamic_cast
- else
- enum
- explicit
- extern false
- float for
- friend
- goto
- if inline
- int
- long
- mutable
- namespace
- new
- noexcept not
- not_eq nullptr operator
- or or_eq
- private
- protected
- public
- register
- reinterpret_cast return
- short
- signed sizeof static
- static_assert
- static_cast struct
- switch
- template this
- thread_local throw true
- try
- typedef
- typeid
- typename union
- unsigned using
- virtual
- void
- volatile wchar_t
- while
- xor
- xor_eq

In addition, the word export is reserved for future use.

### 6.3.4 Scope

A declaration introduces a name into a scope; that is, a name can be used only in a specific part of the program text.

- Local scope: A name declared in a function (Chapter 12) or lambda (§11.4) is called a local name. Its scope extends from its point of declaration to the end of the block in which its declaration occurs. A block is a section of code delimited by a {} pair. Function and lambda parameter names are considered local names in the outermost block of their function or lambda.
- Class scope: A name is called a member name (or a class member name) if it is defined in a class outside any function, class (Chapter 16), enum class (§8.4.1), or other namespace. Its scope extends from the opening { of the class declaration to the end of the class declaration.
