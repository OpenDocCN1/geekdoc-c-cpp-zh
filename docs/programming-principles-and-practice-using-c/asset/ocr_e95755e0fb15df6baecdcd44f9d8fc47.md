```
Date::Date()
:y(default_date().year()),
m(default_date().month()),
d(default_date().day())
{
}
```

Note that the default constructor does not need to check its value; the constructor for default_date already did that. Given this default Date constructor, we can now have vectors of Dates:

```
vector<Date> birthdays(10);
```

Without the default constructor, we would have had to be explicit:

```
vector<Date> birthdays(10,default_date());
```

# 9.7.4 const member functions

Some variables are meant to be changed – that's why we call them “variables” – but some are not; that is, we have “variables” representing immutable values. Those, we typically call constants or just consts. Consider:

```
void some_function(Date& d, const Date& start_of_term)
{
    int a = d.day();        // OK
    int b = start_of_term.day(); // should be OK (why?)
    d.add_day(3);           // fine
    start_of_term.add_day(3); // error
}
```

Here we intend d to be mutable, but start_of_term to be immutable; it is not acceptable for some_function() to change start_of_term. How would the compiler know that? It knows because we told it by declaring start_of_term const. So far, so good, but then why is it OK to read the day of start_of_term using day()? As the definition of Date stands so far, start_of_term.day() is an error because the compiler does not know that day() doesn't change its Date. We never told it, so the compiler assumes that day() may modify its Date and reports an error.

We can deal with this problem by classifying operations on a class as modifying and nonmodifying. That's a pretty fundamental distinction that helps us understand a class, but it also has a very practical importance: operations that do not modify the object can be invoked for const objects. For example:

![](bbox=[0.856, 0.82, 0.902, 0.862])