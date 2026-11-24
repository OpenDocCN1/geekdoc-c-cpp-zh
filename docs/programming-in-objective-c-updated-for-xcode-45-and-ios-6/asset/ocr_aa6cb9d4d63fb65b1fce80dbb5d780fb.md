# Structures

The Objective-C language provides another tool besides arrays for grouping elements. You can also use structures, which form the basis for the discussions in this section.

Suppose you wanted to store a date—say, 7/18/09—inside a program, perhaps to be used for the heading of some program output or even for computational purposes. A natural method for storing the date is to simply assign the month to an integer variable called month, the day to an integer variable day, and the year to an integer variable year. So the statements

```
int month = 7, day = 18, year = 2009;
```

would work just fine. This is a totally acceptable approach. But what if your program also needed to store several dates? It would be much better to somehow group these sets of three variables.

You can define a structure called date in the Objective-C language that consists of three components that represent the month, day, and year. The syntax for such a definition is rather straightforward:

```
struct date
{
   int month;
   int day;
   int year;
};
```

The date structure just defined contains three integer members, called month, day, and year. Essentially, the definition of date defines a new type in the language, in that variables can subsequently be declared to be of type struct date, as in the following definition:

```
struct date today;
```

You can also define a variable called purchaseDate to be of the same type with a separate definition:

```
struct date purchaseDate;
```

Or you can simply include the two definitions on the same line:

```
struct date today, purchaseDate;
```

Unlike variables of type int, float, or char, a special syntax is needed when dealing with structure variables. A member of a structure is accessed by specifying the variable name, followed by a period (called the dot operator) and then the member name. For example, to set the value of day in the variable today to 21, you would write this:

```
today.day = 21;
```

Note that no spaces are permitted between the variable name, the period, and the member name.