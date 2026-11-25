But what do you do if you really need a global variable (or constant) with a complicated initializer? A plausible example would be that we wanted a default value for a Date type we were providing for a library supporting business transactions:

```
const Date default_date(1970,1,1); // Il the default date is January 1, 1970
```

How would we know that default_date was never used before it was initialized? Basically, we can’t know, so we shouldn’t write that definition. The technique that we use most often is to call a function that returns the value. For example:

```
const Date default_date()     // Il return the default date
{
    return Date(1970,1,1);
}
```

This constructs the Date every time we call default_date(). That is often fine, but if default_date() is called often and it is expensive to construct Date, we’d like to construct the Date once only. That is done like this:

```
const Date& default_date()
{
    static const Date dd(1970,1,1); // Il initialize dd first time we get here
    return dd;
}
```

The static local variable is initialized (constructed) only the first time its function is called. Note that we returned a reference to eliminate unnecessary copying and, in particular, we returned a const reference to prevent the calling function from accidentally changing the value. The arguments about how to pass an argument (§8.5.6) also apply to returning values.

# 8.7 Namespaces

We use blocks to organize code within a function (§8.4). We use classes to organize functions, data, and types into a type (Chapter 9). A function and a class both do two things for us:

+   - They allow us to define a number of “entities” without worrying that their names clash with other names in our program.
+   - They give us a name to refer to what we have defined.