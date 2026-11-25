# 9.7.1 Argument types

When we defined the constructor for Date in §9.4.3, we used three ints as the arguments. That caused some problems:

```
Date d1 (4,5,2005);        // oops: year 4, day 2005
Date d2 (2005,4,5);        // April 5 or May 4?
```

The first problem (an illegal day of the month) is easily dealt with by a test in the constructor. However, the second (a month vs. day-of-the-month confusion) can't be caught by code written by the user. The second problem is simply that the conventions for writing month and day-in-month differ; for example, 4/5 is April 5 in the United States and May 4 in England. Since we can't calculate our way out of this, we must do something else. The obvious solution is to use a Month type:

```
enum class Month {
    jan=1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec
};

// simple Date (use Month type)
class Date {
public:
    Date(int y, Month m, int d);    // check for valid date and initialize
    ...
private:
    int y;                          // year
    Month m;
    int d;                          // day
};
```

When we use a Month type, the compiler will catch us if we swap month and day, and using an enumeration as the Month type also gives us symbolic names to use. It is usually easier to read and write symbolic names than to play around with numbers, and therefore less error-prone:

```
Date dx1 (1998, 4, 3);              // error: 2nd argument not a Month
Date dx2 (1998, 4, Month::mar);     // error: 2nd argument not a Month
Date dx2 (4, Month::mar, 1998);     // oops: run-time error: day 1998
Date dx2 (Month::mar, 4, 1998);     // error: 2nd argument not a Month
Date dx3 (1998, Month::mar, 30);    // OK
```

This takes care of most “accidents.” Note the use of the qualification of the enumerator mar with the enumeration name: Month::mar. We don't say Month::mar.