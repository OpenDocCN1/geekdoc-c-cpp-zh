
```cpp
template<class Target, class Source>
Target narrow_cast(Source v)
{
  auto r = static_cast<Target>(v);    // convert the value to the target type
  if (static_cast<Source>(r) == v)
    throw runtime_error("narrow_cast<> failed");
  return r;
}
```

That is, if I can convert a value to the target type, convert the result back to the source type, and get back the original value, I’m happy with the result. That is a generalization of the rule the language applies to values in {} initialization (§6.3.5.2). For example:

```cpp
void test(double d, int i, char* p)
{
  auto c1 = narrow_cast<char>(64);
  auto c2 = narrow_cast<char>(-64);    // will throw if chars are unsigned
  auto c3 = narrow_cast<char>(264);    // will throw if chars are 8-bit and signed

  auto d1 = narrow_cast<double>(1/3.0F); // OK
  auto u1 = narrow_cast<float>(1/3.0);   // will probably throw

  auto c4 = narrow_cast<char>(i);        // may throw
  auto f2 = narrow_cast<float>(d);       // may throw

  auto p1 = narrow_cast<char*>(i);       // compile-time error
  auto i1 = narrow_cast<int>(p);         // compile-time error

  auto d2 = narrow_cast<double>(i);      // may throw (but probably will not)
  auto i2 = narrow_cast<int>(d);         // may throw
}
```

Depending on your use of floating-point numbers, it may be worthwhile to use a range test for floating-point conversions, rather than it. That is easily done using specializations (§25.3.4.1) or type traits (§35.4.1).

### 11.5.1 Construction

The construction of a value of type T from a value e can be expressed by the notation T(e) (§iso.8.5.4). For example:

```cpp
auto d1 = double{2};    // d1==2.0
double d2 {double{2}/4};  // d1==0.5
```

Part of the attraction of the T(v) notation is that it will perform only “well-behaved” conversions. For example:

```cpp
void f(int);
void f(double);
void g(int i, double d)
{
    f(i);            // call f(int)
    f((double)i);    // error: {} doesn't do int to floating conversion

    f(d);            // call f(double)
    f(int(d));       // error: {} doesn't truncate
    f(static_cast<int>(d)); // call f(int) with a truncated value

    f(round(d));     // call f(double) with a rounded value
    f(static_cast<int>(round(d))); // call f(int) with a rounded value
    // if d overflows the int, this still truncates
}
```

I don't consider truncation of floating-point numbers (e.g., 7.9 to 7) “well behaved,” so having to be explicit when you want it is a good thing. If rounding is desirable, we can use the standard-library function round(); it performs “conventional 4/5 rounding,” such as 7.9 to 8 and 7.4 to 7.

It sometimes comes as a surprise that {}-construction doesn't allow int to double conversion, but if (as is not uncommon) the size of an int is the same as the size of a double, then some such conversions must lose information. Consider:

```cpp
static_assert(sizeof(int)==sizeof(double),"unexpected sizes");
```

```cpp
int x = numeric_limits<int>::max(); // largest possible integer
double d = x;
int y = x;
```

We will not get x==y. However, we can still initialize a double with an integer literal that can be represented exactly. For example:

```cpp
double d { 1234 }; // fine
```

Explicit qualification with the desired type does not enable ill-behaved conversions. For example:

```cpp
void g2(char* p)
{
    int x = int(p);    // error: no char* to int conversion
    using Pint = int*;
    int* p2 = Pint(p); // error: no char* to int conversion
    ...
}
```

For T{v}, “reasonably well behaved” is defined as having a “non-narrowing” (§10.5) conversion from v to T or having an appropriate constructor for T (§17.3).

The constructor notation T{} is used to express the default value of type T. For example:

```cpp
template<class T> void f(const T&);
void g3()
{
    f(int()); // default int value
    f(complex<double>()); // default complex value
    // ...
}
```

The value of an explicit use of the constructor for a built-in type is 0 converted to that type (§6.3.5). Thus, `int()` is another way of writing `0`. For a user-defined type `T`, `T()` is defined by the default constructor (§3.2.1.1, §17.6), if any, otherwise by default construction, `M{}`, of each member.

Explicitly constructed unnamed objects are temporary objects, and (unless bound to a reference) their lifetime is limited to the full expression in which they are used (§6.4.2). In this, they differ from unnamed objects created using `new` (§11.2).

### 11.5.2 Named Casts

Some type conversions are not well behaved or easy to type check; they are not simple constructions of values from a well-defined set of argument values. For example:

```cpp
IO_device* d1 = reinterpret_cast<IO_device*>(0xFF00); // device at 0xFF00
```

There is no way a compiler can know whether the integer `0xFF00` is a valid address (of an I/O device register). Consequently, the correctness of the conversions is completely in the hands of the programmer. Explicit type conversion, often called _casting_, is occasionally essential. However, traditionally it is seriously overused and a major source of errors.

Another classical example of the need for explicit type conversion is dealing with “raw memory,” that is, memory that holds or will hold objects of a type not known to the compiler. For example, a memory allocator (such as `operator new()`; §11.2.3) may return a `void*` pointing to newly allocated memory:

```cpp
void* my_allocator(size_t);
void f()
{
    int* p = static_cast<int*>(my_allocator(100)); // new allocation used as ints
    // ...
}
```

A compiler does not know the type of the object pointed to by the `void*`.

The fundamental idea behind the named casts is to make type conversion more visible and to allow the programmer to express the intent of a cast.

- `static_cast` converts between related types such as one pointer type to another in the same class hierarchy, an integral type to an enumeration, or a floating-point type to an integral type. It also does conversions defined by constructors (§16.2.6, §18.3.3, §iso.5.2.9) and conversion operators (§18.4).
- `reinterpret_cast` handles conversions between unrelated types such as an integer to a pointer or a pointer to an unrelated pointer type (§iso.5.2.10).
- `const_cast` converts between types that differ only in `const` and `volatile` qualifiers (§iso.5.2.11).
- `dynamic_cast` does run-time checked conversion of pointers and references into a class hierarchy (§22.2.1, §iso.5.2.7).

These distinctions among the named casts allow the compiler to apply some minimal type checking and make it easier for a programmer to find the more dangerous conversions represented as `reinterpret_cast`s. Some `static_cast`s are portable, but few `reinterpret_cast`s are. Hardly any guarantees are made for `reinterpret_cast`, but generally it produces a value of a new type that has the same bit pattern as its argument. If the target has at least as many bits as the original value, we can `reinterpret_cast` the result back to its original type and use it. The result of a `reinterpret_cast` is guaranteed to be usable only if its result is converted back to the exact original type. Note that `reinterpret_cast` is the kind of conversion that must be used for pointers to functions (§12.5). Consider:

```cpp
char x = 'a';
int* p1 = &x; // error: no implicit char* to int* conversion
int* p2 = static_cast<int*>(&x); // error: no implicit char* to int* conversion
int* p3 = reinterpret_cast<int*>(&x); // OK: on your head be it
```

```cpp
struct B { /* ... */ };
struct D : B { /* ... */ };

B* pb = new D; // OK: implicit conversion from D* to B*
D* pd = pb; // error: no implicit conversion from B* to D*
D* pd = static_cast<D*>(pb); // OK
```

Conversions among class pointers and among class reference types are discussed in §22.2.

If you feel tempted to use an explicit type conversion, take the time to consider if it is _really_ necessary. In C++, explicit type conversion is unnecessary in most cases when C needs it (§13.3) and also in many cases in which earlier versions of C++ needed it (§13.2, §44.2.3). In many programs, explicit type conversion can be completely avoided; in others, its use can be localized to a few routines.

### 11.5.3 C-Style Cast

From C, C++ inherited the notation `(T)e`, which performs any conversion that can be expressed as a combination of `static_cast`s, `reinterpret_cast`s, `const_cast`s to make a value of type `T` from the expression `e` (§44.2.3). Unfortunately, the C-style cast can also cast from a pointer to a class to a pointer to a private base of that class. Never do that, and hope for a warning from the compiler if you do it by mistake. This C-style cast is far more dangerous than the named conversion operators because the notation is hard to spot in a large program and the kind of conversion intended by the programmer is not explicit. That is, `(T)e` might be doing a portable conversion between related types, a nonportable conversion between unrelated types, or removing the `const` modifier from a pointer type. Without knowing the exact types of `T` and `e`, you cannot tell.
