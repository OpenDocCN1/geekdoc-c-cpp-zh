# # Event-Controlled Loops

Several kinds of event-controlled loops exist: sentinel controlled, end-of-file controlled, and flag controlled. In all of these loops, the termination condition depends on some event occurring while the loop body is executing.

# ## Sentinel-Controlled Loops

Loops are often used to read in and process long lists of data. Each time the loop body is executed, a new piece of data is read and processed. Often a special data value, called a *sentinel* or *trailer value*, is used to signal the program that no more data remains to be processed. Looping continues as long as the data value read is *not* the sentinel; the loop stops when the program recognizes the sentinel. In other words, reading the sentinel value is the event that controls the looping process.

A sentinel value must be something that never shows up in the normal input to a program. For example, if a program reads calendar dates, we could use February 31 as a sentinel value:

```
// This code is incorrect:
while ( !(month == 2 && day == 31) )
{
cin >> month >> day; // Get a date
} // Process it
```

There is a problem in the loop in this example. The values of **month** and **day** are not defined before the first pass through the loop. Somehow we have to initialize these variables. We could assign them arbitrary values, but then we would run the risk that the first values input are the sentinel values, which we would then be processed as data. Also, it's inefficient to initialize variables with values that are never used.

We can solve this problem by reading the first set of data values *before* entering the loop. This practice is called a *priming read*. (The idea is similar to priming a pump by pouring a bucket of water into the mechanism before starting it.) Let's add the priming read to the loop: