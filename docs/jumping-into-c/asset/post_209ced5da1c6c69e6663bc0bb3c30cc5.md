
} else {
    return search( list->next, value_to_find );
} }

When thinking about a recursive call, I’ve talked about the called function doing some work for us. The promise of what a particular function will do, given a particular input, is termed the **contract** of the function. A function’s contract summarizes what the function does. The contract of the search function is to find a given node in a list. The search function happens to be implemented by saying, “if the current node is the one we want, return it; otherwise, the contract of the search function is to find a node in the list—let’s use that to look through the rest of the list.”

It is important to call the search function on the remainder of the list—not the whole list again. Recursion will only work if you can:

- 1) Come up with a way to solve the problem by working with the solution to a smaller problem of the same problem.
- 2) Solve the base case.

The search function solves two possible base cases—we are either at the end of the list or we have found the node we wanted. If neither of the two current cases matches, then we use the search function to solve a smaller version of the same problem. And that’s the key—recursion works when you can recursively solve smaller versions of the same problem and use that result to solve the larger problem.

Sometimes, the value returned from the recursive call is actually used rather than being immediately returned. Let’s look at an example—we’ll use the factorial function from mathematics. (Everyone uses factorial in their recursion examples!)

```
Factorial( x ) = x * ( x - 1 ) * ( x - 2 )...*1
```

Or, said another way:

```
Factorial( x ) =
    If ( x == 1 ) 1
    Else x * Factorial( x - 1 )
```

In other words, factorial is solved by multiplying the current value times the factorial of a smaller value. This is a case where we are using the value returned by the recursive call and doing something else with it—here, multiplying it by another value.

In code:

```
int factorial( int x )
{
    if ( x == 1 )
    {
        return 1;
    }
    return x * factorial( x - 1 );
}
```

Here, we can either solve the base case where x is 1 or we solve the smaller problem of factorial( x - 1 ) and then use the result to compute the factorial of x. Again, each call to factorial makes x smaller, so eventually we will reach the base case.

Notice that we are solving the sub-problem and then taking the result and doing something with it. When searching a linked list, all we did was return the result of solving the sub-problem. Recursion can be used in two ways—either hand off full responsibility for solving a problem by making a recursive call, or get the result of solving a sub-problem and then use that result to do more computation.

## Loops and recursion

In some cases, a recursive algorithm can be easily expressed as a loop that has the same structure. For example, searching the list could be written:

```
node *search (node *list, int value_to_find)
{
    while ( 1 )
    {
        if ( list == NULL )
        {
            return NULL;
        }
        if ( list->value == value_to_find )
        {
            return list;
        }
        else
        {
            list = list->next;
        }
    }
}
```

This code uses exactly the same checks so that you can easily see the comparison with the recursive version. The only difference between the two algorithms is that instead of using recursion, this code uses a loop, and, instead of making a recursive call, it shortens list each time by setting list to point to the 'rest of the list'. This is a case where both the recursive solution and the iterative (loop-based) solution work in a similar way.

In general, it is quite easy to write a recursive algorithm as a loop, and vice versa, when you don't need to do anything with the result that comes from calling the recursive function. This is called tail recursion—when the recursive call is the last thing the function does, at the tail of the function. Because the recursive call is the last operation, it's no different from going to the next step in the loop. Nothing from the previous call is needed once the next call completes. The list search example is a situation where we have tail recursion.

On the other hand, consider factorial. There's a small problem with turning it into a loop based on the recursive implementation.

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

## The stack

It's time to talk a bit more about how function calls work and look at some nice diagrams. Once you understand how function calls work, recursion will be easier to follow and you should have some insight into why some algorithms are easier to write using recursion instead of loops.

All the information a function uses is stored internally on the **stack**. Imagine a stack of plates. You can either put a new plate on top or take off the top plate. The stack, like our stack of plates, works the same way, but instead of plates, we have something called **stack frames**. When a function is called, it gets a new stack frame at the top of the stack, and it uses the stack frame to keep all of the local variables that will be used. When it calls another function, the original stack frame space is kept around, and a new stack frame is added to the top of the stack, giving the newly called function space for its own variables. The currently executing function always uses the stack frame at the top of the stack.

In the simplest case, when just the main function is executing, the stack looks like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_176_0.png)

We have only a single function—main—and the stack has just the variables for main.

Now if main calls some other function, the new function will create a stack frame, on top of the main function. It will look like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_176_1.png)

The current function now has a place to keep its variables and work with them, without interfering with the variables that the main function was using. If this second function calls a third function, the stack will look like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_176_2.png)

The newly called function has its own stack frame. Every function call creates a new stack frame. Upon returning from the function, the stack will go back to looking like it did before:

![](img/e68e8272f74b9dde8e9c983cc672bfec_177_0.png)

And if the 2nd function returns to main, the stack goes back to having just a single stack frame:

![](img/e68e8272f74b9dde8e9c983cc672bfec_177_1.png)

The active frame is always the one associated with the current function being executed, and it is always at the top of the stack.

In addition to containing the variables that are used by the function, the stack frame also contains the arguments to the function and the line of code the function should return to when it completes. In other words, the stack frame stores where a function is and all the data a function is using. Recursively calling a function will create a new stack frame for the new call, even if it is the same function. This is why recursion works—every function call has its own unique stack frame, arguments and variables. This allows each function call to have its own information, and therefore each function can work on a smaller version of the original problem as represented by its own variables.

When a function completes, as we saw in the diagram, the function removes its stack frame from the top of the stack, and it returns to the point of execution in its caller. By removing its stack frame, it restores the stack frame for its caller to use.

It is critical that the stack frame both store the place to return to and that the stack frame be removed from the stack after the function completes. Without the right stack frame, the calling function cannot continue to execute correctly after the called function returns—for example, it won’t have the correct values for its local variables.

Think of it this way: when a new function is called, everything the previous function needs to continue executing is kept around. It would be as if you were working on a project, and you decided to get dinner; you’d write down some notes for yourself to help you remember where you were in the project so that after dinner you could come back and finish up. The stack allows the computer to keep extremely detailed notes about what it was doing at any time—far more detailed than you or I could write ourselves.

Here’s a stack that demonstrates three recursive calls to buildWall, starting at a height of 2. You can see that each stack frame holds the new height value that was passed into buildWall. (Notice that the call with a value of 0 is at the top of the stack, which happens to be the bottom of the physical wall.)
