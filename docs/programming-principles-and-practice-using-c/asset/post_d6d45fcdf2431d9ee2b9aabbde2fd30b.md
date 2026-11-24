
nonmember function) should be implemented outside the class. That way, a bug in that function cannot directly corrupt the data in a class object. Not accessing the representation is important because the usual debug technique is “round up the usual suspects”; that is, when something goes wrong with a class, we first look at the functions that directly access the representation: one of those almost certainly did it. If there are a dozen such functions we will be much happier than if there were 50.

Fifty functions for a Date class! You must wonder if we are kidding. We are not: a few years ago I surveyed a number of commercially used Date libraries and found them full of functions like next_Sunday(), next_weekday(), etc. Fifty is not an unreasonable number for a class designed for the convenience of the users rather than for ease of comprehension, implementation, and maintenance.

Note also that if the representation changes, only the functions that directly access the representation need to be rewritten. That’s another strong practical reason for keeping interfaces minimal. In our Date example, we might decide that an integer representing the number of days since January 1, 1900, is a much better representation for our uses than (year,month,day). Only the member functions would have to be changed.

Here are some examples of helper functions:

```cpp
Date next_Sunday(const Date& d)
{
    // access d using d.day(), d.month(), and d.year()
    // make new Date to return
}

Date next_weekday(const Date& d) { /* ... */ }

bool leapyear(int y) { /* ... */ }

bool operator==(const Date& a, const Date& b)
{
    return a.year()==b.year()
        && a.month()==b.month()
        && a.day()==b.day();
}

bool operator!=(const Date& a, const Date& b)
{
    return !(a==b);
}
```

Helper functions are also called convenience functions, auxiliary functions, and many other things. The distinction between these functions and other nonmember functions is logical; that is, “helper function” is a design concept, not a programming language concept. The helper functions often take arguments of the classes that they are helpers of. There are exceptions, though: note leapyear(). Often, we use namespaces to identify a group of helper functions; see §8.7:

```cpp
namespace Chrono {
    class Date { /* ... */ };
    bool is_date(int y, Month m, int d); // true for valid date
    Date next_Sunday(const Date& d) { /* ... */ }
    Date next_weekday(const Date& d) { /* ... */ }
    bool leap_year(int y) { /* ... */ } // see exercise 10
    bool operator==(const Date& a, const Date& b) { /* ... */ }
    // ...
}
```

Note the == and != functions. They are typical helpers. For many classes, == and != make obvious sense, but since they don’t make sense for all classes, the compiler can’t write them for you the way it writes the copy constructor and copy assignment.

Note also that we introduced a helper function is_date(). That function replaces Date::check() because checking whether a date is valid is largely independent of the representation of a Date. For example, we don’t need to know how Date objects are represented to know that “January 30, 2008” is a valid date and “February 30, 2008” is not. There still may be aspects of a date that might depend on the representation (e.g., we can represent “January 30, 1066”), but (if necessary) Date’s constructor can take care of that.

## 9.8 The Date class

So, let’s just put it all together and see what that Date class might look like when we combine all of the ideas/concerns. Where a function’s body is just a ... comment, the actual implementation is tricky (please don’t try to write those just yet). First we place the declarations in a header Chrono.h:

```cpp
// file Chrono.h

namespace Chrono {

class Date {
public:
    enum Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
    };

    class Invalid { };    // to throw as exception

    Date(int y, Month m, int d);    // check for valid date and initialize
    Date();                         // default constructor
    // the default copy operations are fine

    // nonmodifying operations:
    int day() const { return d; }
    Month month() const { return m; }
    int year() const { return y; }

    // modifying operations:
    void add_day(int n);
    void add_month(int n);
    void add_year(int n);

    private:
    int y;
    Month m;
    int d;
};

    bool is_date(int y, Date::Month m, int d);    // true for valid date

    bool leapyear(int y);    // true if y is a leap year

    bool operator==(const Date& a, const Date& b);
    bool operator!=(const Date& a, const Date& b);

    ostream& operator<<(ostream& os, const Date& d);

    istream& operator>>(istream& is, Date& dd);

} // Chrono
```

The definitions go into Chrono.cpp:

```cpp
// Chrono.cpp

namespace Chrono {

// member function definitions:

Date::Date(int yy, Month mm, int dd)
    : y(yy), m(mm), d(dd)
{
    if (!is_date(yy,mm,dd)) throw Invalid();
}

Date& default_date()
{
    static Date dd(2001,Date::jan,1); // start of 21st century
    return dd;
}

Date::Date()
    :y(default_date().year()),
    m(default_date().month()),
    d(default_date().day())
{
}

void Date::add_day(int n)
{
    // ...
}

void Date::add_month(int n)
{
    // ...
}

void Date::add_year(int n)
{
    if (m==feb && d==29 && !leapyear(y+n)) { // beware of leap years!
        m = mar;         // use March 1 instead of February 29
        d = 1;
    }
    y+=n;
}

// helper functions:

bool is_date(int y, Date::Month m, int d)
{
    // assume that y is valid

    if (d<=0) return false;     // d must be positive

    int days_in_month = 31;     // most months have 31 days

    switch (m) {
    case Date::feb:             // the length of February varies
        days_in_month = (leapyear(y) ? 29 : 28);
        break;
    case Date::apr: case Date::jun: case Date::sep: case Date::nov:
        days_in_month = 30;     // the rest have 30 days
        break;
    }

    if (days_in_month<d) return false;

    return true;
}

bool leapyear(int y)
{
    // see exercise 10
}

bool operator==(const Date& a, const Date& b)
{
    return a.year()==b.year()
        && a.month()==b.month()
        && a.day()==b.day();
}

bool operator!=(const Date& a, const Date& b)
{
    return !(a==b);
}

ostream& operator<<(ostream& os, const Date& d)
{
    return os << '<' << d.year()
        << '<' << d.month()
        << '<' << d.day() << '>';
}

istream& operator>>(istream& is, Date& dd)
{
    int y, m, d;
    char ch1, ch2, ch3, ch4;
    is >> ch1 >> y >> ch2 >> m >> ch3 >> d >> ch4;
    if (!is) return is;
    if (ch1!='(' || ch2!=';' || ch3!=';' || ch4!=')') { // oops: format error
        is.clear(ios_base::failbit); // set the fail bit
        return is;
    }
    return is;
}

enum Day {
    sunday, monday, tuesday, wednesday, thursday, friday, saturday
};

Day day_of_week(const Date& d)
{
    // ...
}

Date next_Sunday(const Date& d)
{
    // ...
}

Date next_weekday(const Date& d)
{
    // ...
}

} // Chrono
```

The functions implementing >> and << for Date will be explained in detail in §10.7 and 10.8.

## Drill

This drill simply involves getting the sequence of versions of Date to work. For each version define a Date called today initialized to June 25, 1978. Then, define a Date called tomorrow and give it a value by copying today into it and increasing its day by one using add_day(). Finally, output today and tomorrow using a << defined in §9.8.

Your check for a valid date may be very simple. However, don't accept a month that is not in the [1,12] range or day of the month that is not in the [1,31] range. Test each version with at least one invalid date (e.g., 2004, 13, -5).

- 1. The version from §9.4.1
- 2. The version from §9.4.2
- 3. The version from §9.4.3
- 4. The version from §9.7.1
- 5. The version from §9.7.4

## Review

- 1. What are the two parts of a class, as described in the chapter?
- 2. What is the difference between the interface and the implementation in a class?
- 3. What are the limitations and problems of the original Date struct that is created in the chapter?
- 4. Why is a constructor used for the Date type instead of an init_day() function?
- 5. What is an invariant? Give examples.
- 6. When should functions be put in the class definition, and when should they be defined outside the class? Why?
- 7. When should operator overloading be used in a program? Give a list of operators that you might want to overload (each with a reason).
- 8. Why should the public interface to a class be as small as possible?
- 9. What does adding const to a member function do?
- 10. Why are "helper functions" best placed outside the class definition?

## Terms

| built-in types | enumeration | invariant |
| class | enumerator | representation |
| const | helper function | struct |
| constructor | implementation | structure |
| destructor | inlining | user-defined types |
| enum | interface | valid state |
