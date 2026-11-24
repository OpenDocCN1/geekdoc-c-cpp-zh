specifies that the structure today is to be passed as an argument to the numberOfDays function. Inside that function, the appropriate declaration must be made to inform the system that a structure is expected as an argument, like so:

```
int numberOfDays (struct date d);
```

The numberOfDays function begins by determining whether it is a leap year and whether the month is February. The former determination is made by calling another function called isLeapYear.

The isLeapYear function is straightforward enough; it simply tests the year contained in the date structure given as its argument and returns YES if it is a leap year and NO if it is not.

Make sure that you understand the hierarchy of function calls in Program 13.7: The main function calls dateUpdate, which calls numberOfDays, which itself calls the function isLeapYear.

# Initializing Structures

Initializing structures is similar to initializing arrays—the elements are simply listed inside a pair of braces, with a comma separating each element.

To initialize the date structure variable today to July 2, 2011, you can use this statement:

```
struct date today = { 7, 2, 2011 };
```

As with the initialization of an array, fewer values can be listed than the structure contains. So the statement

```
struct date today = { 7 };
```

sets today.month to 7 but gives no initial value to today.day or today.year. In such a case, their default initial values are undefined.

Specific members can be designated for initialization in any order with the notation

```
.member = value
```

in the initialization list, as in

```
struct date today = { .month = 7, .day = 2, .year = 2011 };
```

and

```
struct date today = { .year = 2011 };
```

The last statement just sets the year in the structure to 2011. As you know, the other two members are undefined.