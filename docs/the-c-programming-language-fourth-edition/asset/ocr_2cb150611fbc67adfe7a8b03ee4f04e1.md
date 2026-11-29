```
const Date& Chrono::default_date()
{
static Date d {1,Month::jan,1970};
return d;
}
```

# 16.3.3 Overloaded Operators

It is often useful to add functions to enable conventional notation. For example, operator==() defines the equality operator, ==, to work for Dates:

```
inline bool operator==(Date a, Date b)
// equality
{
return a.day()==b.day() && a.month()==b.month() &&
a.year()==b.year();
}
```

Other obvious candidates are:

+   - bool operator!=(Date, Date);
+     // inequality
+   - bool operator<(Date, Date);
+     // less than
+   - bool operator>(Date, Date);