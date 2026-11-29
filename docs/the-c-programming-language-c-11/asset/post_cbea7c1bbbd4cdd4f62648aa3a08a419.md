
For example, given real() and imag(), we can simplify simple, common, and useful operations, such as ==, as nonmember functions (without compromising performance):

```cpp
inline bool operator==(complex a, complex b)
{
 return a.real()==b.real() && a.imag()==b.imag();
}
```

### 18.3.6 Helper Functions

If we put all the bits and pieces together, the complex class becomes:

```cpp
class complex {
 double re, im;
 public:
 constexpr complex(double r=0, double i=0) : re(r), im(i) { }

 constexpr double real() const { return re; }
 constexpr double imag() const { return im; }

 void real(double r) { re = r; }
 void imag(double i) { im = i; }

 complex& operator+=(complex);
 complex& operator-=(double);

 // ==, -=, and /=
};
```

In addition, we must provide a number of helper functions:

```cpp
complex operator+(complex,complex);
complex operator+(complex,double);
complex operator+(double,complex);

// binary -, *, and /

complex operator-(complex); // unary minus
complex operator+(complex); // unary plus

bool operator==(complex,complex);
bool operator!=(complex,complex);

istream& operator>>(istream&,complex&); // input
ostream& operator<<(ostream&,complex&); // output
```

Note that the members real() and imag() are essential for defining the comparisons. The definitions of most of the following helper functions similarly rely on real() and imag().

We might provide functions to allow users to think in terms of polar coordinates:

```cpp
complex polar(double rho, double theta);
complex conj(complex);

double abs(complex);
double arg(complex);
double norm(complex);

double real(complex); // for notational convenience
double imag(complex); // for notational convenience
```

Finally, we must provide an appropriate set of standard mathematical functions:

```cpp
complex acos(complex);
complex asin(complex);
complex atan(complex);
// ...
```

From a user's point of view, the complex type presented here is almost identical to the complex<double> found in <complex> in the standard library (§5.6.2, §40.4).

## 18.4 Type Conversion

Type conversion can be accomplished by

- A constructor taking a single argument (§16.2.5)
- A conversion operator (§18.4.1)

In either case the conversion can be

- explicit; that is, the conversion is only performed in a direct initialization (§16.2.6), i.e., as an initializer not using =.
- Implicit; that is, it will be applied wherever it can be used unambiguously (§18.4.3), e.g., as a function argument.

### 18.4.1 Conversion Operators

Using a constructor taking a single argument to specify type conversion is convenient but has implications that can be undesirable. Also, a constructor cannot specify

- [1] an implicit conversion from a user-defined type to a built-in type (because the built-in types are not classes), or
- [2] a conversion from a new class to a previously defined class (without modifying the declaration for the old class).

These problems can be handled by defining a conversion operator for the source type. A member function X::operator T(), where T is a type name, defines a conversion from X to T. For example, we could define a 64-bit non-negative integer, Tiny, that can mix freely with integers in arithmetic operations. Tiny throws Bad_range if its operations overflow or underflow:

```cpp
class Tiny {
char v;
void assign(int i) { if (i < 0 || i > 255) throw Bad_range(); v = i; }
public:
class Bad_range {};
Tiny(int i) {assign(i); }
Tiny& operator=(int i) { assign(i); return *this; }
operator int() const { return v; } // conversion to int function
};
```

The range is checked whenever a Tiny is initialized by an int and whenever an int is assigned to one. No range check is needed when we copy a Tiny, so the default copy constructor and assignment are just right.

To enable the usual integer operations on Tiny variables, we define the implicit conversion from Tiny to int, Tiny::operator int(). Note that the type being converted to is part of the name of the operator and cannot be repeated as the return value of the conversion function:

```cpp
Tiny::operator int() const { return v; } // right
int Tiny::operator int() const { return v; } // error
```

In this respect also, a conversion operator resembles a constructor.

Whenever a Tiny appears where an int is needed, the appropriate int is used. For example:

```cpp
int main()
{
Tiny c1 = 2;
Tiny c2 = 62;
Tiny c3 = c2-c1; // c3 = 60
Tiny c4 = c3; // no range check (not necessary)
int i = c1+c2; // i = 64
c1 = c1+c2; // range error: c1 can't be 64
i = c3-64; // i = -4
c2 = c3-64; // range error: c2 can't be -4
c3 = c4; // no range check (not necessary)
}
```

Conversion functions appear to be particularly useful for handling data structures when reading (implemented by a conversion operator) is trivial, while assignment and initialization are distinctly less trivial.

The istream and ostream types rely on a conversion function to enable statements such as:

```cpp
while (cin>>x)
cout<<x;
```

The input conversion cin>>x returns an istream&. That value is implicitly converted to a value indicating the state of cin. This value can then be tested by the while (see §38.4.4). However, it is typically not a good idea to define an implicit conversion from one type to another in such a way that information is lost in the conversion.

In general, it is wise to be sparing in the introduction of conversion operators. When used in excess, they lead to ambiguities. Such ambiguities are caught by the compiler, but they can be a nuisance to resolve. Probably the best idea is initially to do conversions by named functions, such as X::make_int(). If such a function becomes popular enough to make explicit use inelegant, it can be replaced by a conversion operator X::operator int().

If both user-defined conversions and user-defined operators are defined, it is possible to get ambiguities between the user-defined operators and the built-in operators. For example:

```cpp
int operator+(Tiny, Tiny);
```

```cpp
void f(Tiny t, int i)
{
    t + i; // error, ambiguous: "operator+({Tiny,i})" or "int(t)+?"
}
```

It is therefore often best to rely on user-defined conversions or user-defined operators for a given type, but not both.

### 18.4.2 explicit Conversion Operators

Conversion operators tend to be defined so that they can be used everywhere. However, it is possible to declare a conversion operator explicit and have it apply only for direct initialization (§16.2.6), where an equivalent explicit constructor would have been used. For example, the standard-library unique_ptr (§5.2.1, §34.3.1) has an explicit conversion to bool:

```cpp
template <typename T, typename D = default_delete<T>>
class unique_ptr {
public:
    //...
    explicit operator bool() const noexcept; // does "this hold a pointer (that is not nullptr)?
    //...
};
```

The reason to declare this conversion operator explicit is to avoid its use in surprising contexts. Consider:

```cpp
void use(unique_ptr<Record> p, unique_ptr<int> q)
{
    if (p) // OK: we want this use
        throw Invalid_unique_ptr();

    bool b = p; // error: suspicious use
    int x = p+q; // error: we definitely don't want this
}
```

Had unique_ptr's conversion to bool not been explicit, the last two definitions would have compiled. The value of b would have become true and the value of x would have become 1 or 2 (depending on whether q was valid or not).

### 18.4.3 Ambiguities

An assignment of a value of type V to an object of class X is legal if there is an assignment operator X::operator=(Z) so that V is Z or there is a unique conversion of V to Z. Initialization is treated equivalently.

In some cases, a value of the desired type can be constructed by repeated use of constructors or conversion operators. This must be handled by explicit conversions; only one level of user-defined implicit conversion is legal. In some cases, a value of the desired type can be constructed in more than one way; such cases are illegal. For example:

```cpp
class X { ... X(int); X(const char *); };
class Y { ... Y(int); };
class Z { ... Y(X); };
```

```cpp
X f(X);
Y f(Y);
```

```cpp
Z g(Z);
```

```cpp
void k1()
{
    f(1);          // error: ambiguous f(X(1)) or f(Y(1))?
    f(X(1));       // OK
    f(Y(1));       // OK

    g("Mack");     // error: two user-defined conversions needed: g(Z(X("Mack"))) not tried
    g(X("Doc"));   // OK: g(Z(X("Doc")))
    g(Z("Suzy"));  // OK: g(Z(X("Suzy")))
}
```

User-defined conversions are considered only if a call cannot be resolved without them (i.e., using only built-in conversions). For example:

```cpp
class XX { ... XX(int); };
```

```cpp
void h(double);
void h(XX);
```

```cpp
void k2()
{
    h(1); // h(double(1)) or h(XX(1))? h(double(1))!
}
```

The call h(1) means h(double(1)) because that alternative uses only a standard conversion rather than a user-defined conversion (§12.3).

The rules for conversion are neither the simplest to implement, nor the simplest to document, nor the most general that could be devised. They are, however, considerably safer, and the resulting resolutions are typically less surprising than alternatives. It is far easier to manually resolve an ambiguity than to find an error caused by an unsuspected conversion.
