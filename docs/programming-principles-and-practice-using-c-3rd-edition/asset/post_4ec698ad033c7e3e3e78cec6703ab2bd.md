

holiday = Date{Year(1978), Month::dec, 24}; // assignment
d3 = holiday;

This will all work as expected. The Date{Year(1978), Month::dec, 24} notation makes the appropriate unnamed Date object, which you can then use appropriately. For example:

```cpp
cout << Date{Year(1978), Month::dec, 24};
```

This is use of a constructor that acts much as a literal for a class type. It often comes in as a handy alternative to first defining a variable or const and then using it once.

What if we don't want the default meaning of copying? We can either define our own (§17.4) or delete the copy constructor and copy assignment (§12.4.1).

### 8.7.3 Default constructors

Uninitialized variables can be a serious source of errors. To counter that problem, we have the notion of a constructor to guarantee that every object of a class is initialized. For example, we declared the constructor Date::Date(int,Month,int) to ensure that every Date is properly initialized. In the case of Date, that means that the programmer must supply three arguments of the right types. For example:

```cpp
Date d0; // error: no initializer
Date d1 {}; // error: empty initializer
Date d2 {Year(1998)}; // error: too few arguments
Date d3 {Year(1),2,3,4}; // error: too many arguments
Date d4 {Year(1), "jan", 2}; // error: wrong argument type
Date d5 {Year(1),Month::jan,2}; // OK: use the three-argument constructor
Date d6 {d5}; // OK: use the copy constructor
```

Note that even though we defined a constructor for Date, we can still copy Dates.

Many classes have a good notion of a default value; that is, there is an obvious answer to the question "What value should it have if I didn't give it an initializer?" For example:

```cpp
string s1; // default value: the empty string ""
vector<string> v1; // default value: the empty vector; no elements
```

This looks reasonable. It even works the way the comments indicate. That is achieved by giving vector and string each a default constructor that implicitly provide the desired initialization. A constructor that can be called with no arguments is called a default constructor.

Using a default constructor is not just a matter of looks. Just imagine the errors we could get if we could have an uninitialized string or vector:

```cpp
string s; // imagine that s could be uninitialized
for (int i = 0; i<s.size(); ++i) // oops: loop an undefined number of times
s[i] = toupper(s[i]); // oops: read and write a random memory location
```

```cpp
vector<string> v; // imagine that v could be uninitialized
v.push_back("bad"); // oops: write to random address
```

If the values of `s` and `v` were genuinely undefined, `s` and `v` would have no notion of how many elements they contained or (using the common implementation techniques; see Chapter 17) where those elements were supposed to be stored. The results would be use of random addresses – and that can lead to the worst kind of errors. Basically, without a constructor, we cannot establish an invariant – we cannot ensure that the values in those variables are valid (§8.4.3). We must insist that such variables are initialized. We could insist on an initializer and then write

```cpp
string s2 = "";
vector<string> v2 {};
```

That's not particularly pretty and a bit verbose. However, “empty” is a reasonable and useful default for `string` and `vector`, so the standard provides it.

However, for many types, it is not easy to find a reasonable notation for a default value. For many types, it is better to define a constructor that gives meaning to the creation of an object without an explicit initializer.

There isn't an obvious default value for dates. That's why we haven't defined a default constructor for `Date` so far, but let's provide one (just to show we can). We have to pick a default date. The first date of the 21st century might be a reasonable choice:

```cpp
class Date {
public:
    Date() :y{Year(2001)}, m{Month::jan}, d{1} // default constructor (takes no arguments)
    { ... }
    // ...
}
```

Now we can write:

```cpp
Date d; // d = {Year(2001),Month::jan,1}
```

Instead of placing the default values for members in the constructor, we could place them on the members themselves:

```cpp
class Date {
public:
    // ...
    Date() {}
    Date(Year y, Month m, int d);
    Date(Year y); // January 1 of year y
    // ...
    bool is_valid();
private:
    Year y {2001};
    Month m {Month::jan};
    int d = 1;
};
```

That way, the default values are available to every constructor. For example:

```cpp
Date::Date(Year yy)     // January 1 of year y
    : y{yy}
{
}
```

Because Date(int) does not explicitly initialize the month (m) or the day (d), the specified initializers (Month::jan and 1) are implicitly used. Because we didn’t place any constraints on the value of Date::y, we don’t need to call is_valid().

For a type T, T{} is the notation for the default value, as defined by the default constructor, so we could write

```cpp
string s1;              // default value: the empty string ""
vector<string> v1;      // default value: the empty vector; no elements
```

However, in initializations, we prefer the colloquial

```cpp
string s1;              // default value: the empty string ""
vector<string> v1 = vector<string>();  // default value: the empty vector; no elements
```

For built-in types, such as int and double, the default constructor notation means 0, so int() is a complicated way of saying 0, and double() a long-winded way of saying 0.0. However, {} can be used to shorten initialization of variables:

```cpp
void test()
{
    double x0;          // uninitialized; don't do that
    double x1 = 0;      // initialize to 0
    double x2 = 0;      // initialize to 0
    double x3 {};       // initialize to 0
}
```

### 8.7.4 const member functions

Some variables are meant to be changed – that’s why we call them “variables” – but some are not; that is, we have “variables” representing immutable values. Those, we typically call constant variables (sic), constants or just consts. Consider:

```cpp
Date d;
const Date start_of_term;     // OK

int a = d.day();              // OK
int b = start_of_term.day();  // should be OK (why?), but isn't

d.add_day(3);                 // OK
start_of_term.add_day(3);     // error
```

Here, d is mutable, but start_of_term is const. It is not acceptable to change the value of start_of_term. So far, so good, but then why is it OK to read the day of start_of_term using day()? As the definition of Date stands so far, start_of_term.day() is an error because the compiler does not know that day() doesn't change its Date. We never told it, so the compiler assumes that day() may modify its Date, just like add_day() does, and reports an error.

We deal with this problem by classifying operations on a class as modifying and nonmodifying. That's a fundamental distinction that helps us understand a class. It also has practical importance: operations that do not modify the object can be invoked for const objects. For example:

```cpp
class Date {
public:
    // ...
    int day() const;     // const member: can't modify the object
    Month month() const; // const member: can't modify the object
    Year year() const;   // const member: can't modify the object

    void add_day(int n); // non-const member: can modify the object
    void add_month(int n); // non-const member: can modify the object
    void add_year(int n); // non-const member: can modify the object

private:
    Year y;
    Month m;
    int d;     // day of month
};
```

```cpp
Date d (2000, Month::jan, 20);
const Date cd (2001, Month::feb, 21);
cout << d.day() << " -- " << cd.day() << "\n"; // OK
d.add_day(1);     // OK
cd.add_day(1);    // error: cd is a const
```

We use const right after the argument list in a member function declaration to indicate that the member function can be called for a const object. Once we have declared a member function const, the compiler holds us to our promise not to modify the object. For example:

```cpp
int Date::day() const
{
    ++d;    // error: attempt to change object from const member function
    return d;
}
```

Naturally, we don't deliberately try to “cheat” in this way. However, the compiler helps the class implementer by protecting against accidental violations.

### 8.7.5 Member functions and helper functions

When we design our interfaces to be minimal (though complete), we have to leave out lots of operations that are merely useful. A function that can be simply, elegantly, and efficiently implemented as a freestanding function (that is, as a nonmember function) should be implemented outside the class. That way, a bug in that function cannot directly corrupt the data in a class object. Not accessing the representation is important because the usual debug technique is “Round up the usual suspects”; that is, when something goes wrong with a class, we first look at the functions that

