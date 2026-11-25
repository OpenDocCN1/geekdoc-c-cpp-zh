# 8.4 Evolving a class: Date

Let's illustrate the language facilities supporting classes and the basic techniques for using them by showing how – and why – we might evolve a simple data structure into a class with private implementation details supporting operations. We use the apparently trivial problem of how to represent a date (such as August 14, 1954) in a program. The need for transactions in many programs is obvious (commercial transactions, weather data, calendar programs, work records, inventory management, etc.). The only question is how we might represent them.

# 8.4.1 struct and functions

How would we represent a date? When asked, most people answer, “Well, how about the year, the month, and the day of the month?” That’s not the only answer and not always the best answer, but it’s good enough for our use here, so that’s what we’ll do. Our first attempt is a simple struct.

```
// simple Date (too simple?)
struct Date {
    int y; // year
    int m; // month in year
    int d; // day of month
};
```

```
Date today; // a Date variable (a named object)
```

A Date object, such as today, will simply be three ints:

| Date: |
|---|
| y: 2025 |
| m: 12 |
| d: 24 |

There is no “magic” relying on hidden data structures anywhere related to a Date – and that will be the case for every version of Date in this chapter.

So, we now have Dates; what can we do with them? We can do everything in the sense that we can access the members of today (and any other Date) and read and write them as we like. The snag is that nothing is really convenient. Just about anything that we want to do with a Date has to be written in terms of reads and writes of those members. For example:

```
today.y = 2025; // set today to December 24, 2025
today.m = 24;
today.d = 12;
```

This is tedious and error prone. Did you spot the error? Everything that’s tedious is error-prone! Some errors are harder to spot. How about

```
Date y; // set today to December 24, 2025:
y.y = 2000;
y.m = 2;
y.d = 29;
```