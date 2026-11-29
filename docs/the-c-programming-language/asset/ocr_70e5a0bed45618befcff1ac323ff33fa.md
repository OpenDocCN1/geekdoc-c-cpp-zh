```
~~~cpp
// nonmodifying functions for examining the Date:
    int day() const;
    Month month() const;
    int year() const;

    string string_rep() const;                // string representation
    void char_rep(char s[], int max) const;    // C-style string representation

// (modifying) functions for changing the Date:
    Date& add_year(int n);                    // add n years
    Date& add_month(int n);                   // add n months
    Date& add_day(int n);                     // add n days
private:
    bool is_valid();                          // check if this Date represents a date
    int d, m, y;                              // representation
};

bool is_date(int d, Month m, int y);          // true for valid date
bool is_leapyear(int y);                      // true if y is a leap year

bool operator==(const Date& a, const Date& b);
bool operator!=(const Date& a, const Date& b);

const Date& default_date();                   // the default date

ostream& operator<<(ostream& os, const Date& d); // print d to os
istream& operator>>(istream& is, Date& d);       // read Date from is into d
} // Chrono
~~~
```

This set of operations is fairly typical for a user-defined type:

+   1. A constructor specifying how objects/variables of the type are to be initialized (§16.2.5).
+   2. A set of functions allowing a user to examine a **Date**. These functions are marked **const** to indicate that they don't modify the state of the object/variable for which they are called.
+   3. A set of functions allowing the user to modify **Dates** without actually having to know the details of the representation or fiddle with the intricacies of the semantics.
+   4. Implicitly defined operations that allow **Dates** to be freely copied (§16.2.2).
+   5. A class, **Bad_date**, to be used for reporting errors as exceptions.
+   6. A set of useful helper functions. The helper functions are not members and have no direct access to the representation of a **Date**, but they are identified as related by the use of the namespace **Chrono**.

I defined a **Month** type to cope with the problem of remembering the month/day order, for example, to avoid confusion about whether the 7th of June is written (6.7) (American style) or (7.6) (European style).

I considered introducing separate types **Day** and **Year** to cope with possible confusion of **Date(1995,Month::jul,27)** and **Date(27,Month::jul,1995)**. However, these types would not be as useful as the **Month** type. Almost all such errors are caught at run time anyway – the 26th of July year 27