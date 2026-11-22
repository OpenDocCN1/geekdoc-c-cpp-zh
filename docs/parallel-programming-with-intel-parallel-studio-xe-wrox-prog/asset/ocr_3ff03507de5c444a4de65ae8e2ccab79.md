# Cilk Plus Reducers

Cilk Plus reducers are objects that address the need to use shared variables in parallel code. Conceptually, a reducer can be considered to be a shared variable. However, during run time each thread has access to its own private copy, or _view_, of the variable, and works on this copy only. As the parallel strands finish, the results of their views of the variable are combined asynchronously into the single shared variable. This eliminates the possibility of data races without requiring time-consuming locks.

Listing 3-3 in Chapter 3 uses a `cilk::reducer_opadd` to overcome the data races caused by the `sum` and `total` shared variables. Each type of reducer has its own default initialization value, but you can initialize them yourself when they are declared. In Listing 3-3 the values are explicitly set to zero (which also happens to be the default value for the `reducer_opadd`):

```
// define check sum and total as reduction variables
cilk::reducer_opadd<long int> sum(0);
cilk::reducer_opadd<double> total(0.0);
```

Each type of Cilk Plus reducer has its own header file that should be included. For the `reducer_opadd` this is:

```
#include <cilk/reducer_opadd.h>
```

To obtain the final merged values of the reduction variables, use the `get_value()` method:

```
printf("Time Elapsed %10d Msecs Totals%f Check Sum = %1d\n",
(int)elapsedtime, total.get_value(), sum.get_value());
```

If none of the reducers available in the Cilk Plus reducer library fit your need, you can write your own. You can find an example of writing your own reducer in the online help that is distributed with the Intel compiler.

# Cilk Plus Holders

Holders are similar to Cilk Plus reducers in that you can use them to provide variables that can be used in parallel code. However, Cilk Plus holders do not preserve all the views beyond the parallel strands. One view will be maintained, based on the holder policy, which can be one of `holder_keep_indeterminate`, `include_holder_keep_last`, `holder_keep_last_copy`, `holder_keep_last_swap`, and `holder_keep_last_move`. For more information on these policies, refer to the Intel compiler online help. The default policy in the template definition is `holder_keep_indeterminate`:

```
template <typename Type,
holder_policy Policy = holder_keep_indeterminate,
typename Allocator = std::allocator<Type> >
class holder
{
//etc.
};
```

You can use holders to provide the equivalent of thread-local storage. You can even wrap holders with your own class to reduce the amount of code edits you have to make. Chapter 16, “Parallelizing Legacy Code,” contains an example of defining your own wrappers.