know that day() doesn't change its Date. We never told it, so the compiler assumes that day() may modify its Date, just like add_day() does, and reports an error.

We deal with this problem by classifying operations on a class as modifying and nonmodifying. That's a fundamental distinction that helps us understand a class. It also has practical importance: operations that do not modify the object can be invoked for const objects. For example:

```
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

```
Date d (2000, Month::jan, 20);
const Date cd (2001, Month::feb, 21);
cout << d.day() << " -- " << cd.day() << "\n"; // OK
d.add_day(1);     // OK
cd.add_day(1);    // error: cd is a const
```

We use const right after the argument list in a member function declaration to indicate that the member function can be called for a const object. Once we have declared a member function const, the compiler holds us to our promise not to modify the object. For example:

```
int Date::day() const
{
    ++d;    // error: attempt to change object from const member function
    return d;
}
```

Naturally, we don't deliberately try to “cheat” in this way. However, the compiler helps the class implementer by protecting against accidental violations.

# 8.7.5 Member functions and helper functions

When we design our interfaces to be minimal (though complete), we have to leave out lots of operations that are merely useful. A function that can be simply, elegantly, and efficiently implemented as a freestanding function (that is, as a nonmember function) should be implemented outside the class. That way, a bug in that function cannot directly corrupt the data in a class object. Not accessing the representation is important because the usual debug technique is “Round up the usual suspects”; that is, when something goes wrong with a class, we first look at the functions that