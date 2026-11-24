```
for (int i = 0; i<100; ++i)
 cout << i << ' ' << square(i) << '\n';
}
```

This means “Execute the body with i starting at 0 incrementing i after each execution of the body until we reach 100.” A for-statement is always equivalent to some while-statement. In this case

```
for (int i = 0; i<100; ++i)
 cout << i << ' ' << square(i) << '\n';
```

means

```
{
 int = 0; // the for-statement initializer
 while (i<100) { // the for-statement condition
 cout << i << ' ' << square(i) << '\n'; // the for-statement body
 ++i; // the for-statement increment
 }
}
```

Some novices prefer while-statements and some novices prefer for-statements. However, using a for-statement yields more easily understood and more maintainable code whenever a loop can be defined as a for-statement with a simple initializer, condition, and increment operation. Use a while-statement only when that’s not the case.

Never modify the loop variable inside the body of a for-statement. That would violate every reader’s reasonable assumption about what a loop is doing. Consider:

```
int main()
{
 for (int i = 0; i<100; ++i) { // for i in the [0:100) range
 cout << i << ' ' << square(i) << '\n';
 ++i; // what’s going on here? It smells like an error!
 }
}
```

Anyone looking at this loop would reasonably assume that the body would be executed 100 times. However, it isn’t. The ++i in the body ensures that i is incremented twice each time around the loop so that we get an output only for the 50 even values of i. If we saw such code, we would assume it to be an error, probably caused by a sloppy conversion from a while-loop. If you want to increment by 2, say so: