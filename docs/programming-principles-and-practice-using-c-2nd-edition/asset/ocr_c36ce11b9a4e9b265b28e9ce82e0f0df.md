So this call of expression() gets its own activation record, different from the first call of expression(). That’s good or else we’d be in a terrible mess, since left and t will be different in the two calls. A function that directly or (as here) indirectly calls itself is called *recursive*. As we see, recursive functions follow naturally from the implementation technique we use for function call and return (and vice versa).

So, each time we call a function the *stack of activation records*, usually just called the *stack*, grows by one record. Conversely, when the function returns, its record is no longer used. For example, when that last call of expression() returns to primary(), the stack will revert to this:

| | |
|---|---|
| Call of expression(): | ts |
| | left |
| | t |
| | Implementation stuff |
| Call of term(): | ts |
| | left |
| | t |
| | d |
| | Implementation stuff |
| Call of primary(): | ts |
| | t |
| | d |
| | Implementation stuff |

And when that call of primary() returns to term(), we get back to

| | |
|---|---|
| Call of expression(): | ts |
| | left |
| | t |
| | Implementation stuff |
| Call of term(): | ts |
| | left |
| | t |
| | d |
| | Implementation stuff |