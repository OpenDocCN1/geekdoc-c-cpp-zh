
## 6.3.4 Scope

A declaration introduces a name into a scope; that is, a name can be used only in a specific part of the program text.

- Local scope: A name declared in a function (Chapter 12) or lambda (§11.4) is called a local name. Its scope extends from its point of declaration to the end of the block in which its declaration occurs. A block is a section of code delimited by a {} pair. Function and lambda parameter names are considered local names in the outermost block of their function or lambda.

- Class scope: A name is called a member name (or a class member name) if it is defined in a class outside any function, class (Chapter 16), enum class (§8.4.1), or other namespace. Its scope extends from the opening {} of the class declaration to the end of the class declaration.

- Namespace scope: A name is called a namespace member name if it is defined in a namespace (§14.3.1) outside any function, lambda (§11.4), class (Chapter 16), enum class (§8.4.1), or other namespace. Its scope extends from the point of declaration to the end of its namespace. A namespace name may also be accessible from other translation units (§15.2).

- Global scope: A name is called a global name if it is defined outside any function, class (Chapter 16), enum class (§8.4.1), or namespace (§14.3.1). The scope of a global name extends from the point of declaration to the end of the file in which its declaration occurs. A global name may also be accessible from other translation units (§15.2). Technically, the global namespace is considered a namespace, so a global name is an example of a namespace member name.

- Statement scope: A name is in a statement scope if it is defined within the () part of for-, while-, if-, or switch-statement. Its scope extends from its point of declaration to the end of its statement. All names in statement scope are local names.

- Function scope: A label (§9.6) is in scope from its point of declaration until the end of the function.

A declaration of a name in a block can hide a declaration in an enclosing block or a global name. That is, a name can be redefined to refer to a different entity within a block. After exit from the block, the name resumes its previous meaning. For example:

```cpp
int x;                    // global x

void f()
{
    int x;                // local x hides global x
    x = 1;                // assign to local x
    {
        int x;            // hides first local x
        x = 2;            // assign to second local x
    }
    x = 3;                // assign to first local x
}

int* p = &x;              // take address of global x
```

Hiding names is unavoidable when writing large programs. However, a human reader can easily fail to notice that a name has been hidden (also known as _shadowed_). Because such errors are relatively rare, they can be very difficult to find. Consequently, name hiding should be minimized. Using names such as `i` and `x` for global variables or for local variables in a large function is asking for trouble.

A hidden global name can be referred to using the scope resolution operator, `::`. For example:

```cpp
int x;

void f2()
{
    int x = 1; // hide global x
    ::x = 2; // assign to global x
    x = 2; // assign to local x
    // ...
}
```

There is no way to use a hidden local name.

The scope of a name that is not a class member starts at its point of declaration, that is, after the complete declarator and before the initializer. This implies that a name can be used even to specify its own initial value. For example:

```cpp
int x = 97;

void f3()
{
    int x = x; // perverse: initialize x with its own (uninitialized) value
}
```

A good compiler warns if a variable is used before it has been initialized.

It is possible to use a single name to refer to two different objects in a block without using the `::` operator. For example:

```cpp
int x = 11;

void f4() // perverse: use of two different objects both called x in a single scope
{
    int y = x; // use global x: y = 11
    int x = 22;
    y = x; // use local x: y = 22
}
```

Again, such subtleties are best avoided.

The names of function arguments are considered declared in the outermost block of a function.

For example:

```cpp
void f5(int x)
{
    int x; // error
}
```

This is an error because x is defined twice in the same scope.

Names introduced in a for-statement are local to that statement (in statement scope). This allows us to use conventional names for loop variables repeatedly in a function. For example:

```cpp
void f(vector<string>& v, list<int>& lst)
{
    for (const auto& x : v) cout << x << '\n';
    for (auto x : lst) cout << x << '\n';
    for (int i = 0; i != v.size(); ++i) cout << v[i] << '\n';
    for (auto i : {1, 2, 3, 4, 5, 6, 7}) cout << i << '\n';
}
```

This contains no name clashes.

A declaration is not allowed as the only statement on the branch of an if-statement (§9.4.1).

## 6.3.5 Initialization

If an initializer is specified for an object, that initializer determines the initial value of an object. An initializer can use one of four syntactic styles:

```cpp
X a1 {v};
X a2 = {v};
X a3 = v;
X a4(v);
```

Of these, only the first can be used in every context, and I strongly recommend its use. It is clearer and less error-prone than the alternatives. However, the first form (used for a1) is new in C++11, so the other three forms are what you find in older code. The two forms using = are what you use in C. Old habits die hard, so I sometimes (inconsistently) use = when initializing a simple variable with a simple value. For example:

```cpp
int x1 = 0;
char c1 = 'x';
```

However, anything much more complicated than that is better done using {}. Initialization using {}, list initialization, does not allow narrowing (§8.5.4). That:

- An integer cannot be converted to another integer that cannot hold its value. For example, char to int is allowed, but not int to char.
- A floating-point value cannot be converted to another floating-point type that cannot hold its value. For example, float to double is allowed, but not double to float.
- A floating-point value cannot be converted to an integer type.
- An integer value cannot be converted to a floating-point type.

For example:

```cpp
void f(double val, int val2)
{
    int x2 = val; // if val==7.9, x2 becomes 7
    char c2 = val2; // if val2==1025, c2 becomes 1
}
```

```cpp
int x3 {val};                // error: possible truncation
double c3 {val2};           // error: possible narrowing

char c4 {24};               // OK: 24 can be represented exactly as a char
char c5 {264};              // error (assuming 8-bit chars): 264 cannot be represented as a char

int x4 {2.0};               // error: no double to int value conversion
```

See §10.5 for the conversion rules for built-in types.

There is no advantage to using {} initialization, and one trap, when using auto to get the type determined by the initializer. The trap is that if the initializer is a {}-list, we may not want its type deduced (§6.3.6.2). For example:

```cpp
auto z1 {99};               // z1 is an initializer_list<int>
auto z2 = 99;                // z2 is an int
```

So prefer = when using auto.

It is possible to define a class so that an object can be initialized by a list of values and alternatively be constructed given a couple of arguments that are not simply values to be stored. The classical example is a vector of integers:

```cpp
vector<int> v1 {99};        // v1 is a vector of 1 element with the value 99
vector<int> v2{99};         // v2 is a vector of 99 elements each with the default value 0
```

I use the explicit invocation of a constructor, {99}, to get the second meaning. Most types do not offer such confusing alternatives – even most vectors do not; for example:

```cpp
vector<string> v1{"hello"}; // v1 is a vector of 1 element with the value "hello"
vector<string> v2{"hello"}; // error: no vector constructor takes a string literal
```

So, prefer {} initialization over alternatives unless you have a strong reason not to.

The empty initializer list, {}, is used to indicate that a default value is desired. For example:

```cpp
int x4 {};                  // x4 becomes 0
double d4 {};               // d4 becomes 0.0
char* p {};                 // p becomes nullptr
vector<int> v4{};           // v4 becomes the empty vector
string s4 {};              // s4 becomes ""
```

Most types have a default value. For integral types, the default value is a suitable representation of zero. For pointers, the default value is nullptr (§7.2.2). For user-defined types, the default value (if any) is determined by the type’s constructor (§17.3.3).

For user-defined types, there can be a distinction between direct initialization (where implicit conversions are allowed) and copy initialization (where they are not); see §16.2.6.
Initialization of particular kinds of objects is discussed where appropriate:
- Pointers: §7.2.2, §7.3.2, §7.4
- References: §7.7.1 (lvalues), §7.7.2 (rvalues)
