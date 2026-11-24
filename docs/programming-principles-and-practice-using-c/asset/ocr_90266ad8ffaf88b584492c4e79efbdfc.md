Note that the member function `add_day()` is called for a particular `Date` using the dot member-access notation. We’ll show how to define member functions in §9.4.4.

# 9.4.3 Keep details private

We still have a problem: What if someone forgets to use the member function `add_day()`? What if someone decides to change the month directly? After all, we “forgot” to provide a facility for that:

```
Date birthday(1960,12,31); // December 31, 1960
++birthday.d; // ouch! invalid date

Date today(1970,2,3);
today.m = 14; // ouch! invalid date
```

As long as we leave the representation of `Date` accessible to everybody, somebody will – by accident or design – mess it up; that is, someone will do something that produces an invalid value. In this case, we created a `Date` with a value that doesn’t correspond to a day on the calendar. Such invalid objects are time bombs; it is just a matter of time before someone innocently uses the invalid value and gets a run-time error or – usually worse – produces a bad result.
Such concerns lead us to conclude that the representation of `Date` should be inaccessible to users except through the public member functions that we supply. Here is a first cut:

```
// simple Date (control access)
class Date {
    int y, m, d; // year, month, day
public:
    Date(int y, int m, int d); // check for valid date and initialize
    void add_day(int n); // increase the Date by n days
    int month() { return m; }
    int day() { return d; }
    int year() { return y; }
};
```

We can use it like this:

```
Date birthday(1970, 12, 30); // OK
birthday.m = 14; // error: Date::m is private
cout << birthday.month() << endl; // we provided a way to read m
```