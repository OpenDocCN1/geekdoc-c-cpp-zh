There is no “magic” relying on hidden data structures anywhere related to a Date – and that will be the case for every version of Date in this chapter.

So, we now have Dates; what can we do with them? We can do everything in the sense that we can access the members of today (and any other Date) and read and write them as we like. The snag is that nothing is really convenient, just about anything that we want to do with a Date has to be written in terms of reads and writes of those members. For example:

```
// set today to December 24, 2005
today.y = 2005;
today.m = 24;
today.d = 12;
```

This is tedious and error-prone. Did you spot the error? Everything that’s tedious is error-prone! For example, does this make sense?

```
Date x;
x.y = -3;
x.m = 13;
x.d = 32;
```

Probably not, and nobody would write that – or would they? How about

```
Date y;
y.y = 2000;
y.m = 2;
y.d = 29;
```

Was year 2000 a leap year? Are you sure?

What do we then is to provide some helper functions to do the most common operations for us. That way, we don’t have to repeat the same code over and over again and we won’t make, find, and fix the same mistakes over and over again.

For just about every type, initialization and assignment are among the most common operations.

For Date, increasing the value of the Date is another common operation, so we write

```
// helper functions:
void init_day(Date& dd, int y, int m, int d)
{
    // check that (y,m,d) is a valid date
    // If it is, use it to initialize dd
}
```