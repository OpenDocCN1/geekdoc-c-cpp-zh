
- Arrays: §7.3.1, §7.3.2
- Constants: §10.4
- Classes: §17.3.1 (not using constructors), §17.3.2 (using constructors), §17.3.3 (default), §17.4 (member and base), §17.5 (copy and move)
- User-defined containers: §17.3.4

## 6.3.5.1 Missing Initializers

For many types, including all built-in types, it is possible to leave out the initializer. If you do that – and that has unfortunately been common – the situation is more complicated. If you don’t like the complications, just initialize consistently. The only really good case for an uninitialized variable is a large input buffer. For example:

```
constexpr int max = 1024+1024;
char buf[max];
some_stream.get(buf, max);    // read at most max characters into buf
```

We could easily have initialized `buf`:

```
char buf[max] {};    // initialize every char to 0
```

By redundantly initializing, we would have suffered a performance hit which just might have been significant. Avoid such low-level use of buffers where you can, and don’t leave such buffers uninitialized unless you know (e.g., from measurement) that the optimization compared to using an initialized array is significant.

If no initializer is specified, a global (§6.3.4), namespace (§14.3.1), local `static` (§12.1.8), or `static` member (§16.2.12) (collectively called *static objects*) is initialized to {} of the appropriate type. For example:

```
int a;              // means "int a{};" so that a becomes 0
double d;          // means "double d{};" so that d becomes 0.0
```

Local variables and objects created on the free store (sometimes called *dynamic objects* or *heap objects*; §11.2) are not initialized by default unless they are of user-defined types with a default constructor (§17.3.3). For example:

```
void f()   
{
    int x;                    // x does not have a well-defined value
    char buf[1024];          // buf[i] does not have a well-defined value

    int* p (new int);        // *p does not have a well-defined value
    char* q (new char[1024]); // q[j] does not have a well-defined value

    string s;                // s=="" because of string’s default constructor
    vector<char> v;         // v=={} because of vector’s default constructor

    string* ps (new string); // *ps is "" because of string’s default constructor
    // ...
}
```

If you want initialization of local variables of built-in type or objects of built-in type created with **new**, use {}. For example:

```
void f() {
    int x {};              // x becomes 0
    char buf[1024]{};      // buf[i] becomes 0 for all i

    int* p (new int{10});  // *p becomes 10
    char* q (new char[1024]{}); // q[i] becomes 0 for all i
    // ...
}
```

A member of an array or a class is default initialized if the array or structure is.

## 6.3.5.2 Initializer Lists

So far, we have considered the cases of no initializer and one initializer value. More complicated objects can require more than one value as an initializer. This is primarily handled by initializer lists delimited by { and }. For example:

```
int a[] = { 1, 2 };                  // array initializer
struct S { int x, string s };
S s = { 1, "Helios" };              // struct initializer
complex<double> z = { 0, pi };
vector<double> v = { 0.0, 1.1, 2.2, 3.3 }; // use list constructor
```

For C-style initialization of arrays, see §7.3.1. For C-style structures, see §8.2. For user-defined types with constructors, see §2.3.2 or §16.2.5. For initializer-list constructors, see §17.3.4.

In the cases above, the = is redundant. However, some prefer to add it to emphasize that a set of values are used to initialize a set of member variables.

In some cases, function-style argument lists can also be used (§2.3, §16.2.5). For example:

```
complex<double> z(10,pi);           // use constructor
vector<double> v (10,3.3);          // use constructor: v gets 10 elements initialized to 3.3
```

In a declaration, an empty pair of parentheses, (), always means “function” (§12.1). So, if you want to be explicit about “use default initialization” you need {}. For example:

```
complex<double> z1(1,2);           // function-style initializer (initialization by constructor)
complex<double> w(){};              // function declaration
```

```
complex<double> z2 (1,2);          // initialization by constructor to (1,2)
complex<double> z2 {};             // initialization by constructor to the default value (0,0)
```

Note that initialization using the () notation does not narrow (§6.3.5).

When using auto, a {}-list has its type deduced to std::initializer_list<T>. For example:

```
auto x1 {1,2,3,4};                  // x1 is an initializer_list<int>
auto x2 {1.0, 2.25, 3.5 };         // x2 is an initializer_list<double>
auto x3 {1.0,2};                   // error: cannot deduce the type of {1.0,2} (§6.3.6.2)
```

## 6.3.6 Deducing a Type: auto and decltype()

The language provides two mechanisms for deducing a type from an expression:

- auto for deducing a type of an object from its initializer; the type can be the type of a variable, a const, or a constexpr.
- decltype(expr) for deducing the type of something that is not a simple initializer, such as the return type for a function or the type of a class member.

The deduction done here is very simple: auto and decltype() simply report the type of an expression already known to the compiler.

### 6.3.6.1 The auto Type Specifier

When a declaration of a variable has an initializer, we don't need to explicitly specify a type. Instead, we can let the variable have the type of its initializer. Consider:

```
int a1 = 123;
char a2 = 123;
auto a3 = 123; // if the type of a3 is "int"
```

The type of the integer literal 123 is int, so a3 is an int. That is, auto is a placeholder for the type of the initializer.

There is not much advantage in using auto instead of int for an expression as simple as 123. The harder the type is to write and the harder the type is to know, the more useful auto becomes. For example:

```
template<class T> void f1(vector<T>& arg)
{
    for (vector<T>::iterator p = arg.begin(); p!=arg.end(); ++p)
        *p = 7;

    for (auto p = arg.begin(); p!=arg.end(); ++p)
        *p = 7;
}
```

The loop using auto is the more convenient to write and the easier to read. Also, it is more resilient to code changes. For example, if I changed arg to be a list, the loop using auto would still work correctly whereas the first loop would need to be rewritten. So, unless there is a good reason not to, use auto in small scopes.

If a scope is large, mentioning a type explicitly can help localize errors. That is, compared to using a specific type, using auto can delay the detection of type errors. For example:

```
void f(double d)
{
    constexpr auto max = d*7;
    int ia[max]; // error: array bound not an integer
    // ...
}
```

If auto causes surprises, the best cure is typically to make functions smaller, which most often is a good idea anyway (§12.1).

We can decorate a deduced type with specifiers and modifiers (§6.3.1), such as `const` and `&` (reference; §7.7). For example:

```cpp
void f(vector<int>& v)
{
    for (const auto& x : v) {  // x is a const int&
        // ...
    }
}
```

Here, `auto` is determined by the element type of `v`, that is, `int`.

Note that the type of an expression is never a reference because references are implicitly dereferenced in expressions (§7.7). For example:

```cpp
void g(int& v)
{
    auto x = v;    // x is an int (not an int&)
    auto& y = v;   // y is an int&
}
```

### 6.3.6.2 `auto` and `{}`-lists

When we explicitly mention the type of an object we are initializing, we have two types to consider: the type of the object and the type of the initializer. For example:

```cpp
char v1 = 12345;    // 12345 is an int
int v2 = 'c';       // 'c' is a char
T v3 = f();
```

By using the `{}`-initializer syntax for such definitions, we minimize the chances for unfortunate conversions:

```cpp
char v1 {12345};    // error: narrowing
int v2 {'c'};       // fine: implicit char->int conversion
T v3 {f()};         // works if and only if the type of f() can be implicitly converted to a T
```

When we use `auto`, there is only one type involved, the type of the initializer, and we can safely use the `=` syntax:

```cpp
auto v1 = 12345;    // v1 is an int
auto v2 = 'c';      // v2 is a char
auto v3 = f();      // v3 is of some appropriate type
```

In fact, it can be an advantage to use the `=` syntax with `auto`, because the `{}`-list syntax might surprise someone:

```cpp
auto v1 {12345};    // v1 is a list of int
auto v2 {'c'};      // v2 is a list of char
auto v3 {f()};      // v3 is a list of some appropriate type
```

This is logical. Consider:
