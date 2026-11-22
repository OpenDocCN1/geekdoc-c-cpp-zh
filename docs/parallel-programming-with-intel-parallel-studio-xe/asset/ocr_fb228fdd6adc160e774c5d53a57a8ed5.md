```
return (x*y);
}

int main()
{
// work out the 40th value in fibonacci series
long fib = fibonacci(40);
// display the results
printf("Fibonacci 50: %d\n", fib);
}
```

The lines following the `cilk_spawn` statement (that is, starting with `y = . .`) up to the `cilk_sync` statement are known as the **continuation**. The `cilk_spawn` keyword gives permission to the run time to run `fibonacci(n-1)` in parallel with the continuation code. At run time, if a spare worker is available, the scheduler steals the **continuation code** from the first worker and assigns it to a second worker. At the same time, the first worker continues executing the call to `fibonacci(n-2)`.

Cilk Plus reducers are used to prevent data races by using them in place of nonlocal variables. In Listing 2-2, the variable `j`, which was originally an integer, has been changed into a reducer. This change prevents a data race from occurring. At run time, each worker is given its own **view** of the reducer.

![](bbox=[0.1, 0.51, 0.15, 0.58])

# LISTING 2-2: An example of using a Cilk Plus reducer

```
#include <cilk/cilk.h>
#include <cilk/reducer_opadd.h>
#include <stdio.h>

int main()
{
cilk::reducer_opadd<int> j;
cilk_for(int i = 0; i < 100; i++)
{
j += i;
}
printf("%J is %d\n", j.get_value());
}
```

The values of the individual views are combined back together when the parallel strands come back together. You retrieve the combined value in the `printf` statement by calling the reducer function `get_value()`. The operation used to combine the values is specific to the type of reducer that is being used. In this example the reducer type is a `reducer_opadd`, so the views are combined by adding the values together. Table 2-3 lists other available Cilk Plus reducers. You can also write your own reducers.