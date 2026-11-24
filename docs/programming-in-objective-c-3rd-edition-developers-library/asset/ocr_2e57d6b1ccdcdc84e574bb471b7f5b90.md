When it comes to the evaluation of expressions, structure members follow the same rules as ordinary variables in the Objective-C language. Division of an integer structure member by another integer is performed as an integer division, as shown here:

```
century = today.year / 100 + 1;
```

Suppose you wanted to write a simple program that accepted today’s date as input and displayed tomorrow’s date to the user. At first glance, this seems a perfectly simple task to perform. You can ask the user to enter today’s date and then calculate tomorrow’s date by a series of statements, like so:

```
tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;
```

Of course, the previous statements would work fine for most dates, but the following two cases would not be properly handled:

+   - If today’s date fell at the end of a month
+   - If today’s date fell at the end of a year (that is, if today’s date were December 31)

One way to easily determine whether today’s date falls at the end of a month is to set up an array of integers that corresponds to the number of days in each month. A lookup inside the array for a particular month would then give the number of days in that month.

# Initializing Structures

Initializing structures is similar to initializing arrays—the elements are simply listed inside a pair of braces, with commas separating each element.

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