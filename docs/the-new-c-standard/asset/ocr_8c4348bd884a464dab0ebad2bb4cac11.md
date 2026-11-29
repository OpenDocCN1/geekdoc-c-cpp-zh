```
if (x == 2)
{
/* Frequently executed code. */
}
else
{
/* Infrequently executed code. */
}
/* other code */
```

If it is known (for instance, through dynamic profiling information[1003]) that one of the arms is executed more frequently than the other, it may be worthwhile reordering basic blocks in the program image. One technique is to print infrequently executed blocks in an area of storage reserved for such cases. The generated code being rewritten to jump to the infrequent block, and back again (the rewritten form of the above example is in C form below). This reorganization is likely to result in a higher percentage of the instructions contained in a cache line being executed.

```
if (x == 2)
goto INFREQ_15_s;
{
} /* Frequently executed code. */
INFREQ_15_e:
/* other code */
...
goto INFREQ_14_e;
INFREQ_15_s:
{
/* Infrequently executed code. */
goto INFREQ_15_e;
INFREQ_16_s:
{
/* Infrequently executed code. */
goto INFREQ_15_e;
INFREQ_16_s:
/* ... */
```

The major problem associated with optimizing code layout at translation time is that information on frequency of basic block execution usage is needed. Developers may be unwilling or unable to gather this information, or it may be very difficult to obtain reliable information because of different end user usage patterns.

One solution to this problem is to perform what has been called just in time code layout.[222] The usage patterns of an executing program were monitored to decide when it is worthwhile moving code within the executing program image, to improve the instruction cache hit rate. Performance results comparable to those obtained for profile based methods have been obtained for programs running under Unix, but results for programs running under Windows NT were mixed (as they were for profile based code layout).

As processor power and available storage capacity has increased, the ability to consider code layout from more global perspectives has become possible. At first researchers built translators that reordered statements within basic blocks, and then moved on to reordering basic blocks within individual functions.[110] The break has now been made with source level constructs and the latest code layout algorithms are based purely on frequency of basic block execution over the entire program.[599] (the function definitions to which the basic blocks might be said to belong have become irrelevant).

# Usage

Usage information on block nesting is discussed elsewhere.