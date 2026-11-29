
A more selective, and often better, approach is to supply these operations for a specific class. This class might be the base for many derived classes. For example, we might like to have a class **Employee** provide a specialized allocator and deallocator for itself and all of its derived classes:

```cpp
class Employee {
 public:
  // ...

  void* operator new(size_t);
  void operator delete(void*, size_t);

  void* operator new[](size_t);
  void operator delete[](void*, size_t);
};
```

Member **operator new()**s and **operator delete()**s are implicitly **static** members. Consequently, they don't have a **this** pointer and do not modify an object. They provide storage that a constructor can initialize and a destructor can clean up.

```cpp
void* Employee::operator new(size_t s)
{
  // allocate s bytes of memory and return a pointer to it
}

void Employee::operator delete(void* p, size_t s)
{
  if (p) {   // delete only if p!=0; see §11.2, §11.2.3
    // assume p points to s bytes of memory allocated by Employee::operator new()
    // and free that memory for reuse
  }
}
```

The use of the hitherto mysterious **size_t** argument now becomes obvious. It is the size of the object being **deleted**. Deleting a “plain” **Employee** gives an argument value of **sizeof(Employee)**; deleting a **Manager** derived from **Employee** that does not have its own **operator delete()** gives an argument value of **sizeof(Manager)**. This allows a class-specific allocator to avoid storing size information with each allocation. Naturally, a class-specific allocator can store such information (as a general-purpose allocator must) and ignore the **size_t** argument to **operator delete()**. However, doing so makes it harder to improve significantly on the speed and memory consumption of a general-purpose allocator.

How does a compiler know how to supply the right size to **operator delete()**? The type specified in the **delete** operation matches the type of the object being **deleted**. If we **delete** an object through a pointer to a base class, that base class must have a **virtual** destructor (§17.2.5) for the correct size to be given:

```cpp
Employee* p = new Manager;  // potential trouble (the exact type is lost)
// ...
delete p;                     // hope Employee has a virtual destructor
```

In principle, deallocation is then done by the destructor (which knows the size of its class).

### 19.2.6 User-defined Literals

C++ provides literals for a variety of built-in types (§6.2.6):

```cpp
123    // int
1.2    // double
1.2F   // float
'a'    // char
1ULL   // unsigned long long
0xDEAD // hexadecimal unsigned
"as"   // C-style string (const char[3])
```

In addition, we can define literals for user-defined types and new forms of literals for built-in types. For example:

```cpp
"Hi!"s          // string, not "zero-terminated array of char"
1.2i            // imaginary
101010111000101b // binary
123s            // seconds
123.56km        // not miles! (units)
1234567890123456789012345678901234567890x // extended-precision
```

Such user-defined literals are supported through the notion of literal operators that map literals with a given suffix into a desired type. The name of a literal operator is operator"" followed by the suffix. For example:

```cpp
constexpr complex<double> operator""i(long double d)   // imaginary literal
{
    return {0,d};    // complex is a literal type
}

std::string operator""s(const char* p, size_t n)       // std::string literal
{
    return string{p,n};    // requires free-store allocation
}
```

These two operators define suffixes i and s, respectively. I use constexpr to enable compile-time evaluation. Given those, we can write:

```cpp
template<typename T> void f(const T&);

void g()
{
    f("Hello");    // pass pointer to char*
    f("Hello"s);   // pass (five-character) string object
    f("Hello\n"s); // pass (six-character) string object

    auto z = 2+1i; // complex{2,1}
}
```

The basic (implementation) idea is that after parsing what could be a literal, the compiler always checks for a suffix. The user-defined literal mechanism simply allows the user to specify a new suffix and define what is to be done with the literal before it. It is not possible to redefine the meaning of a built-in literal suffix or to augment the syntax of literals.

There are four kinds of literals that can be suffixed to make a user-defined literal (§iso.2.14.8):

- An integer literal (§6.2.4): accepted by a literal operator taking a **unsigned long long** or a **const char\*** argument or by a template literal operator, for example, `123m` or `123456789012345678901234567890X`
- A floating-point literal (§6.2.5): accepted by a literal operator taking a **long double** or a **const char\*** argument or by a template literal operator, for example, `12345678901234567890.976543210X` or `3.99s`
- A string literal (§7.3.2): accepted by a literal operator taking a `(const char*, size_t)` pair of arguments, for example, `"string"s` and `R"(FooBar)"_path`
- A character literal (§6.2.3): accepted by a literal operator taking a character argument of type `char`, `wchar_t`, `char16_t`, or `char32_t`, for example, `'f'_runic` or `u'BEEF'_w`.

For example, we could define a literal operator to collect digits for integer values that cannot be represented in any of the built-in integer types:

```cpp
Bignum operator"" x(const char* p)
{
    return Bignum(p);
}

void f(Bignum);

f(12345678901234567890123456789012345);
```

Here, the C-style string `"12345678901234567890123456789012345"` is passed to `operator"" x()`. Note that I did not put those digits in double quotes. I requested a C-style string for my operator, and the compiler delivered it from the digits provided.

To get a C-style string from the program source text into a literal operator, we request both the string and its number of characters. For example:

```cpp
string operator"" s(const char* p, size_t n);

string s12 = "one two"s;      // calls operator""("one two", 7)
string s22 = "two\0two"s;     // calls operator""("two\0two", 7)
string sxx = R"(two\0two)"s;  // calls operator""("two\0two", 8)
```

In the raw string (§7.3.2.1), `\n` represents the two characters `\` and `n`.

The rationale for requiring the number of characters is that if we want to have “a different kind of string,” we almost always want to know the number of characters anyway.

A literal operator that takes just a `const char*` argument (and no size) can be applied to integer and floating-point literals. For example:

```cpp
string operator"" SS(const char* p);        // warning: this will not work as expected

string s12 = "one two"SS;                   // error: no applicable literal operator
string s13 = 13SS;                          // OK, but why would anyone do that?
```

A literal operator converting numerical values to strings could be quite confusing.

A template literal operator is a literal operator that takes its argument as a template parameter pack, rather than as a function argument. For example:

```cpp
template<char...>
constexpr int operator"" _b3();      // base 3, i.e., ternary
```

Given that, we get:

```cpp
201_b3   // means operator"" b3<2, 0, 1>(); so 2*3*0 + 1 = 19
241_b3   // means operator"" b3<2, 4, 1>(); so error: 4 isn't a ternary digit
```

The variadic template techniques (§28.6) can be disconcerting, but it is the only way of assigning nonstandard meanings to digits at compile time.

To define operator"" _b3(), we need some helper functions:

```cpp
constexpr int ipow(int x, int n) // x to the nth power for n>=0
{
    return (n>0) ? x*ipow(x, n-1) : 1;
}

template<char c>           // handle the single ternary digit case
constexpr int b3_helper()
{
    static_assert(c<'3', "not a ternary digit");
    return c;
}

template<char c, char... tail>     // peel off one ternary digit
constexpr int b3_helper()
{
    static_assert(c<'3', "not a ternary digit");
    return ipow(3, sizeof...(tail))*(c-'0') + b3_helper(tail...);
}
```

Given that, we can define our base 3 literal operator:

```cpp
template<char... chars>
constexpr int operator"" _b3()      // base 3, i.e., ternary
{
    return b3_helper(chars...);
}
```

Many suffixes will be short (e.g., s for std::string, i for imaginary, m for meter (§28.7.3), and x for extended), so different uses could easily clash. Use namespaces to prevent clashes:

```cpp
namespace Numerics {
    // ...

    class Bignum { /* ... */ };

    namespace literals {
        Bignum operator"" x(char const*);
    }
}
```
