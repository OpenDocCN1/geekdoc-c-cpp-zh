
There are several benefits to be obtained from restricting access to a data structure to an explicitly declared list of functions. For example, any error causing a `Date` to take on an illegal value (for example, December 36, 2016) must be caused by code in a member function. This implies that the first stage of debugging – localization – is completed before the program is even run. This is a special case of the general observation that any change to the behavior of the type `Date` can and must be effected by changes to its members. In particular, if we change the representation of a class, we need only change the member functions to take advantage of the new representation. User code directly depends only on the public interface and need not be rewritten (although it may need to be recompiled). Another advantage is that a potential user need examine only the definitions of the member functions in order to learn to use a class. A more subtle, but most significant, advantage is that focusing on the design of a good interface simply leads to better code because thoughts and time otherwise devoted to debugging are expended on concerns related to proper use.

The protection of private data relies on restriction of the use of the class member names. It can therefore be circumvented by address manipulation (§7.4.1) and explicit type conversion (§11.5). But this, of course, is cheating. C++ protects against accident rather than deliberate circumvention (fraud). Only hardware can offer perfect protection against malicious use of a general-purpose language, and even that is hard to do in realistic systems.

## 16.2.4 class and struct

The construct

```cpp
class X { ... };
```

is called a *class definition*; it defines a type called `X`. For historical reasons, a class definition is often referred to as a *class declaration*. Also, like declarations that are not definitions, a class definition can be replicated in different source files using `#include` without violating the one-definition rule (§15.2.3).

By definition, a `struct` is a class in which members are by default public; that is,

```cpp
struct S { /* ... */ };
```

is simply shorthand for

```cpp
class S { public: /* ... */ };
```

These two definitions of `S` are interchangeable, though it is usually wise to stick to one style. Which style you use depends on circumstances and taste. I tend to use `struct` for classes that I think of as “just simple data structures.” If I think of a class as “a proper type with an invariant,” I use `class`. Constructors and access functions can be quite useful even for `structs`, but as a shorthand rather than guarantors of invariants (§2.4.3.2, §13.4).

By default, members of a `class` are private:

```cpp
class Date {
    int d, m, y;        // private by default
public:
    Date(int dd, int mm, int yy);
    void add_year(int n);   // add n years
};
```

However, we can also use the access specifier `private:` to say that the members following are private, just as `public:` says that the members following are public:

```cpp
struct Date2 {
private:
    int d, m, y;
public:
    Date2(int dd, int mm, int yy);
    void add_year(int n); // add n years
};
```

Except for the different name, `Date` and `Date2` are equivalent.

It is not a requirement to declare data first in a class. In fact, it often makes sense to place data members last to emphasize the functions providing the public user interface. For example:

```cpp
class Date3 {
public:
    Date3(int dd, int mm, int yy);
    void add_year(int n); // add n years
private:
    int d, m, y;
};
```

In real code, where both the public interface and the implementation details typically are more extensive than in tutorial examples, I usually prefer the style used for Date3.

Access specifiers can be used many times in a single class declaration. For example:

```cpp
class Date4 {
public:
    Date4(int dd, int mm, int yy);
private:
    int d, m, y;
public:
    void add_year(int n); // add n years
};
```

Having more than one public section, as in Date4, tends to be messy, though, and might affect the object layout (§20.5). So does having more than one private section. However, allowing many access specifiers in a class is useful for machine-generated code.

## 16.2.5 Constructors

The use of functions such as init() to provide initialization for class objects is inelegant and error-prone. Because it is nowhere stated that an object must be initialized, a programmer can forget to do so – or to do so twice (often with equally disastrous results). A better approach is to allow the programmer to declare a function with the explicit purpose of initializing objects. Because such a function constructs values of a given type, it is called a constructor. A constructor is recognized by having the same name as the class itself. For example:

```cpp
class Date {
  int d, m, y;
public:
  Date(int dd, int mm, int yy);    // constructor
  // ...
};
```

When a class has a constructor, all objects of that class will be initialized by a constructor call. If the constructor requires arguments, these arguments must be supplied:

```cpp
Date today = Date(23,6,1983);
Date xmas(25,12,1990);            // abbreviated form
Date my_birthdate;                // error: initializer missing
Date release1_0(10,12);          // error: third argument missing
```

Since a constructor defines initialization for a class, we can use the () initializer notation:

```cpp
Date today = Date (23,6,1983);
Date xmas (25,12,1990);          // abbreviated form
Date release1_0 (10,12);          // error: third argument missing
```

I recommend the () notation over the {} notation for initialization because it is explicit about what is being done (initialization), avoids some potential mistakes, and can be used consistently (§2.2.2, §6.3.5). There are cases where {} notation must be used (§4.4.1, §17.3.2.1), but they are rare.

By providing several constructors, we can provide a variety of ways of initializing objects of a type. For example:

```cpp
class Date {
  int d, m, y;
public:
  // ...

  Date(int, int, int);         // day, month, year
  Date(int, int);             // day, month, today's year
  Date(int);                  // day, today's month and year
  Date();                     // default Date: today
  Date(const char*);          // date in string representation
};
```

Constructors obey the same overloading rules as do ordinary functions (§12.3). As long as the constructors differ sufficiently in their argument types, the compiler can select the correct one for a use:

```cpp
Date today {};
Date today_m, today_y;
Date july4 ("July 4, 1983");
Date guy (5,11);              // 5, November, today's year
Date now;                      // default initialized as today
Date start {};
```

The proliferation of constructors in the Date example is typical. When designing a class, a programmer is always tempted to add features just because somebody might want them. It takes more thought to carefully decide what features are really needed and to include only those. However, that extra thought typically leads to smaller and more comprehensible programs. One way of reducing the number of related functions is to use default arguments (§12.2.5). For Date, each argument can be given a default value interpreted as “pick the default: today.”

```cpp
class Date {
    int d, m, y;
public:
    Date(int dd = 0, int mm = 0, int yy = 0);
    // ...
};

Date::Date(int dd, int mm, int yy)
{
    d = dd ? dd : today.d;
    m = mm ? mm : today.m;
    y = yy ? yy : today.y;

    // check that the Date is valid
}
```

When an argument value is used to indicate “pick the default,” the value chosen must be outside the set of possible values for the argument. For day and month, this is clearly so, but for year, zero may not be an obvious choice. Fortunately, there is no year zero on the European calendar; 1 AD (year == 1) comes immediately after 1 BC (year == -1).

Alternatively, we could use the default values directly as default arguments:

```cpp
class Date {
    int d, m, y;
public:
    Date(int dd = today.d, int mm = today.m, int yy = today.y);
    // ...
};

Date::Date(int dd, int mm, int yy)
{
    // check that the Date is valid
}
```

However, I chose to use 0 to avoid building actual values into Date’s interface. That way, we have the option to later improve the implementation of the default.

Note that by guaranteeing proper initialization of objects, the constructors greatly simplify the implementation of member functions. Given constructors, other member functions no longer have to deal with the possibility of uninitialized data (§16.3.1).

## 16.2.6 explicit Constructors

By default, a constructor invoked by a single argument acts as an implicit conversion from its argument type to its type. For example:

```cpp
complex<double> d {1};      // d=={1,0} (§5.6.2)
```
