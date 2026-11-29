
- The container's initializer-list constructor can be **explicit** or not.
- The constructor of the element type of the initializer list can be **explicit** or not.

For a `vector<vector<double>>`, we can see the direct initialization vs. copy initialization distinction applied to elements. For example:

```cpp
vector<vector<double>> vs = {
    {10,11,12,13,14},       // OK: vector of five elements
    {10},                   // OK: vector of one element
    10,                     // error: vector<double>(int) is explicit
    vector<double>{10,11,12,13}, // OK: vector of five elements
    vector<double>{10},          // OK: vector of one element with value 10.0
    vector<double>(10),          // OK: vector of 10 elements with value 0.0
};
```

A container can have some constructors explicit and some not. The standard-library `vector` is an example of that. For example, `std::vector<int>` is **explicit**, but `std::vector<int>{initializer_list<int>}` is not.

```cpp
vector<double> v1 (7);       // OK: v1 has 7 elements; note: uses () rather than {}
vector<double> v2 = 9;       // error: no conversion from int to vector

void f(const vector<double>&);
void g()
{
    v1 = 9;                  // error: no conversion from int to vector
    f(9);                    // error: no conversion from int to vector
}
```

By replacing `()` with `{}` we get:

```cpp
vector<double> v1 {7};       // OK: v1 has one element (with the value 7)
vector<double> v2 = {9};     // OK: v2 has one element (with the value 9)

void f(const vector<double>&);
void g()
{
    v1 = {9};                // OK: v1 now has one element (with the value 9)
    f({9});                  // OK: f is called with the list {9}
}
```

Obviously, the results are dramatically different. This example was carefully crafted to give an example of the most confusing cases. Note that the apparent ambiguities (in the eyes of the human reader but not the compiler) do not emerge for longer lists. For example:

```cpp
vector<double> v1 {7,8,9};       // OK: v1 has three elements with values {7,8,9}
vector<double> v2 = {9,8,7};     // OK: v2 has three elements with values {9,8,7}

void f(const vector<double>&);
void g()
{
    v1 = {9,10,11};        // OK: v1 now has three elements with values {9,10,11}
    f({9,8,7,6,5,4});      // OK: f is called with the list {9,8,7,6,5,4}
}
```

Similarly, the potential ambiguities do not occur for lists of elements of nonintegral types:

```cpp
vector<string> v1 { "Anya" };        // OK: v1 has one element (with the value "Anya")
vector<string> v2 = { "Courtney" };  // OK: v2 has one element (with the value "Courtney")

void f(const vector<string>&);
void g()
{
    v1 = {"Gavin"};        // OK: v1 now has one element (with the value "Gavin")
    f({"Norah"});          // OK: f is called with the list {"Norah"}
}
```

## 17.4 Member and Base Initialization

Constructors can establish invariants and acquire resources. Generally, they do that by initializing class members and base classes.

### 17.4.1 Member Initialization

Consider a class that might be used to hold information for a small organization:

```cpp
class Club {
    string name;
    vector<string> members;
    vector<string> officers;
    Date founded;
    // ...
    Club(const string& n, Date fd);
};
```

The `Club`'s constructor takes the name of the club and its founding date as arguments. Arguments for a member's constructor are specified in a *member initializer list* in the definition of the constructor of the containing class. For example:

```cpp
Club::Club(const string& n, Date fd)
    : name(n), members(), officers(), founded(fd)
{
    // ...
}
```

The member initializer list starts with a colon, and the individual member initializers are separated by commas.

The members' constructors are called before the body of the containing class's own constructor is executed (§17.2.3). The constructors are called in the order in which the members are declared in the class rather than the order in which the members appear in the initializer list. To avoid confusion, it is best to specify the initializers in the member declaration order. Hope for a compiler warning if you don't get the order right. The member destructors are called in the reverse order of construction after the body of the class's own destructor has been executed.

If a member constructor needs no arguments, the member need not be mentioned in the member initializer list. For example:

```cpp
Club::Club(const string& n, Date fd)
    : name(n), founded(fd)
{
    // ...
}
```

This constructor is equivalent to the previous version. In each case, `Club::officers` and `Club::members` are initialized to a `vector` with no elements.

It is usually a good idea to be explicit about initializing members. Note that an “implicitly initialized” member of a built-in type is left uninitialized (§17.3.1).

A constructor can initialize members and bases of its class, but not members or bases of its members or bases. For example:

```cpp
struct B { B(int); B ... */};
struct BB : B { B ... */};
struct BBB : BB {
    BBB(int i) : B{i} { }; // error: trying to initialize base's base
    // ...
};
```

### 17.4.1.1 Member Initialization and Assignment

Member initializers are essential for types for which the meaning of initialization differs from that of assignment. For example:

```cpp
class X {
    const int i;
    Club ci;
    Club& rc;
    // ...
    X(int i1, const string& n, Date d, Club& c) : i{i1}, ci{n,d}, rc(c) { }
};
```

A reference member or a `const` member must be initialized (§7.5, §7.7, §17.3.3). However, for most types the programmer has a choice between using an initializer and using an assignment. In that case, I usually prefer to use the member initializer syntax to make it explicit that initialization is being done. Often, there also is an efficiency advantage to using the initializer syntax (compared to using an assignment). For example:

```cpp
class Person {
    string name;
    string address;
    // ...
    Person(const Person&);
    Person(const string& n, const string& a);
};

Person::Person(const string& n, const string& a)
    : name(n)
{
    address = a;
}
```

Here **name** is initialized with a copy of **n**. On the other hand, **address** is first initialized to the empty string and then a copy of **a** is assigned.

### 17.4.2 Base Initializers

Bases of a derived class are initialized in the same way non-data members are. That is, if a base requires an initializer, it must be provided as a base initializer in a constructor. If we want to, we can explicitly specify default construction. For example:

```cpp
class B1 { B1() {} }; // has default constructor
class B2 { B2(int); } // no default constructor

struct D1 : B1, B2 {
    D1(int i) : B1(), B2(i) {
    }
};

struct D2 : B1, B2 {
    D2(int i) : B2(i) {} // B1() is used implicitly
};

struct D3 : B1, B2 {
    D3(int i) {} // error: B2 requires an int initializer
};
```

As with members, the order of initialization is the declaration order, and it is recommended to specify base initializers in that order. Bases are initialized before members and destroyed after members (§17.2.3).

### 17.4.3 Delegating Constructors

If you want two constructors to do the same action, you can repeat yourself or define "an **init()** function" to perform the common action. Both "solutions" are common (because older versions of C++ didn't offer anything better). For example:

```cpp
class X {
    int a;
    void validate(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
public:
    X(int x) { validate(x); }
    X() { validate(42); }
    X(string s) { int x = to<int>(s); validate(x); }    // §25.2.5.1
    // ...
};
```

Verbosity hinders readability and repetition is error-prone. Both get in the way of maintainability. The alternative is to define one constructor in terms of another:

```cpp
class X {
    int a;
public:
    X(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    X() : X{42} { }
    X(string s) : X{to<int>(s)} { }        // §25.2.5.1
    // ...
};
```

That is, a member-style initializer using the class's own name (its constructor name) calls another constructor as part of the construction. Such a constructor is called a *delegating constructor* (and occasionally a *forwarding constructor*).

You cannot both delegate and explicitly initialize a member. For example:

```cpp
class X {
    int a;
public:
    X(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    X() : X{42}, a{56} { }        // error
    // ...
};
```

Delegating by calling another constructor in a constructor's member and base initializer list is very different from explicitly calling a constructor in the body of a constructor. Consider:

```cpp
class X {
    int a;
public:
    X(int x) { if (0<x && x<=max) a=x; else throw Bad_X(x); }
    X() { X{42}; }        // likely error
    // ...
};
```

The X{42} simply creates a new unnamed object (a temporary) and does nothing with it. Such use is more often than not a bug. Hope for a compiler warning.

An object is not considered constructed until its constructor completes (§6.4.2). When using a delegating constructor, the object is not considered constructed until the delegating constructor completes – just completing the delegated-to constructor is not sufficient. A destructor will not be
