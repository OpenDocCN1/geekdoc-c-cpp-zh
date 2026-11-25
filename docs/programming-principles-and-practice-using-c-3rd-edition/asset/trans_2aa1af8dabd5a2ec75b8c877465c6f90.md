

## 8.4.5 引用当前对象

Consider a simple use of the Date class so far:

```cpp
class Date {
    // ...
    int month() { return m; }
    // ...
private:
    int y, m, d; // year, month, day
};

void f(Date d1, Date d2)
{
    cout << d1.month() << ' ' << d2.month() << '\n';
}
```

How does Date::month() know to return the value of d1.m in the first call and d2.m in the second? Look again at Date::month(): its declaration specifies no function argument! How does Date::month() know for which object it was called? A class member function, such as Date::month(), has an implicit argument which it uses to identify the object for which it is called. So in the first call, m correctly refers to d1.m and in the second call it refers to d2.m. See §15.8 for more uses of this implicit argument.

## 8.4.6 报告错误

What do we do when we find an invalid date? Where in the code do we look for invalid dates? From §4.6, we know that the answer to the first question is “Throw an exception,” and the obvious place to look is where we first construct a Date. If we don’t create invalid Dates and also write our member functions correctly, we will never have a Date with an invalid value. So, we’ll prevent users from ever creating a Date with an invalid state:

```cpp
// simple Date (prevent invalid dates)
class Date {
public:
    class Invalid {}; // to be used as exception
    Date(int y, int m, int d); // check for valid date and initialize
    // ...
    bool is_valid(); // return true if date is valid
private:
    int y, m, d; // year, month, day
};
```

We put the testing of validity into a separate is_valid() function because checking for validity is logically distinct from initialization and because we might want to have several constructors. As you can see, we can have private functions as well as private data:

```cpp
Date::Date(int yy, int mm, int dd)
    : y{yy}, m{mm}, d{dd}    // initialize data members
{
    if (!is_valid())        // check for validity
        throw Invalid{};
}
```

```cpp
bool Date::is_valid()       // return true if date is valid
{
    return 0<m && m<13;     // very incomplete check
}
```

Given that definition of Date, we can write

```cpp
void f(int x, int y)
try {
    Date dxy {2024,x,y};
    cout << --dxy << '\n';
    dxy.add_day(2);
}
catch(Invalid) {
    error("Invalid date");    // error() defined in §4.6.3
}
```

We know that << and add_day() will have a valid Date on which to operate.

Before completing the evolution of our Date class (§8.7), we take a detour to describe a couple of general language facilities that we need to do that well: enumerations and operator overloading.

## 8.5 枚举

An enum (an enumeration) is a very simple user-defined type, specifying its set of values (its enumerators) as symbolic constants. For example:

```cpp
enum class Month {
    jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

The “body” of an enumeration is simply a list of its enumerators. The class in enum class means that the enumerators are in the scope of the enumeration. That is, to refer to jan, we have to say Month::jan.

You can give a specific representation value for an enumerator, as we did for jan here, or leave it to the compiler to pick a suitable value. If you leave it to the compiler to pick, it’ll give each enumerator the value of the previous enumerator plus one. Thus, our definition of Month gave the months consecutive values starting with 1. We could equally have written

```cpp
enum class Month {
    jan, feb=2, mar=3, apr=4, may=5, jun=6, jul=7, aug=8, sep=9, oct=10, nov=11, dec=12
};
```

However, that’s tedious and opens the opportunity for errors. It is better to let the compiler do simple, repetitive “mechanical” things. The compiler is better at such tasks than we are, and it doesn’t get bored.

If we don’t initialize the first enumerator, the count starts with 0. For example:

```cpp
enum class Day {
    monday, tuesday, wednesday, thursday, friday, saturday, sunday
};
```

Here monday is represented as 0 and sunday is represented as 6. Starting with 0 is often a good choice.

We can use our Month like this:

```cpp
Month m1 = Month::feb;
Month m2 = feb;        // error: feb is not in scope
Month m3 = 7;          // error: can't assign an int to a Month
Month m4 = Month(7);   // OK: explicit conversion
Month m5(7);           // OK: explicit initialization
int x1 = m1;           // error: can't assign a Month to an int
int x2 = int(m1);      // error: narrowing conversion
int x3 = to_int(m1);   // OK: convert Month to int; see below
```

Month is a separate type from its “underlying type” int. Every Month has an equivalent integer value, but most ints do not have a Month equivalent. For example, we really do want this initialization to fail:

```cpp
Month bad = 9999;      // error: can't convert an int to a Month
```

The explicit(Month) constructor is unchecked so use it only when you are certain that the value to be converted really fits your idea of a Month. We cannot define a constructor for an enumeration to check initializer values, but it is trivial to write a simple checking function:

```cpp
Month int_to_month(int x) // checked conversion
{
    if (x<to_int(Month::jan) || to_int(Month::dec)<x)
        error("bad month");
    return Month(x);
}
```

We use the to_int(Month::jan) notation to get the int representation of Month::jan. For example:

```cpp
void f(int m)
{
    Month mm = int_to_month(m);
    // ...
}
```

The ways of converting a Month to its underlying type int are a bit messy, so in PPP_support, we define a function to do it:

```cpp
int to_int(Month m)
{
    return static_cast<int>(m);
}
```

What do we use enumerations for? Basically, an enumeration is useful whenever we need a set of related named integer constants. That happens all the time when we try to represent sets of alternatives (up, down, yes, no, maybe; on, off; n, ne, e, se, s, sw, w, nw) or distinctive values (red, blue, green, yellow, maroon, crimson, black).

## 8.5.1 “普通”枚举

In addition to the enum classes, also known as scoped enumerations, there are “plain” enumerations that differ from scoped enumerations by implicitly “exporting” their enumerators to the scope of the enumeration and allowing implicit conversions to int. For example:

```cpp
enum Month {
    // note: no “class”
    jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};
```

```cpp
Month m1 = feb;        // OK: feb in scope
Month m2 = Month::feb; // also OK
Month m3 = 7;          // error: can’t assign an int to a Month
Month m4 = Month(7);   // OK: explicit conversion
```

```cpp
int x1 = m1;           // OK: we can assign a Month to an int
```

Obviously, “plain” enums are less strict than enum classes. Their enumerators can “pollute” the scope in which their enumerator is defined. That can be a convenience, but it occasionally leads to surprises. For example, if you try to use this Month together with the iostream formatting mechanisms (§9.10.1), you will find that dec for December clashes with dec for decimal.

Similarly, having an enumeration value convert to int can be a convenience by saving us from being explicit when we want a conversion to int. However, when we don’t want such implicit conversion, it can lead to surprises and errors. For example:

```cpp
void bad_code(Month m)
{
    if (m==17)             // huh: 17th month?
        do_something();    // huh: compare month to Monday?
    if (m==monday)
        do_something_else();
}
```

If Month is an enum class, neither condition will compile. If Month is a plain enum and monday is an enumerator of a “plain” enum, rather than an enum class, both comparisons will succeed, most likely with undesirable results.

Prefer the simpler and safer enum classes to “plain” enums, but expect to find “plain” enums in older code: enum classes were new in C++11.

