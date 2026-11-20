```
int factorial(int x)
{
    while ( 1 )
    {
        if ( x == 1 )
        {
            return 1;
        }
        // what to put here??
        // return x * factorial( x - 1 );
    }
}
```

We need to do something with the result of `factorial( x - 1 )`, so we can't just loop here. We really need the sub-problem solved (the rest of the loop to complete) before we can figure this out.

However, factorial turns out to be easy to translate into a loop if you re-think the problem! Consider the original definition

Factorial( x ) = x * ( x - 1 ) * ( x - 2 )...*1

If we keep track of the current value, we could compute factorial but storing the running result of multiplying x * ( x - 1 ) * ( x - 2 ) ...

```
int factorial(int x)
{
    int cur = x;
    while ( x > 1 )
    {
        x--;
        cur *= x;
    }
    return x;
}
```

Notice that rather than solving this by taking the result of a sub-problem (a smaller factorial) we're actually doing the multiplications in the opposite way. For example, if we computed the factorial of five, then the recursive solution would do multiplication in this order:

1 * 2 * 3 * 4 * 5

On the other hand, the iterative solution would do multiplication in the opposite order:

5 * 4 * 3 * 2 * 1

In this case, both recursive and iterative solutions are possible—but they're structured differently. By rethinking the structure of the algorithm, we were able to write factorial as a very simple loop. In some cases, it can be much harder to come up with a loop than in this example. Whether or not you choose to use recursion will depend on how easy it is to discover the iterative algorithm. In the case of factorial, it isn't very difficult—but in some cases, it can be very hard. We'll see some examples of that soon.