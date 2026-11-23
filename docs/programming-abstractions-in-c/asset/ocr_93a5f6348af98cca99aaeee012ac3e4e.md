```
int fact(int n);
```

that takes an integer n and returns its factorial.

As you probably know from your programming experience, it is easy to code the fact function using a for loop, as illustrated by the following implementation:

```
int fact(int n) {
    int result = 1;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}
```

This implementation uses a for loop to cycle through each of the integers between 1 and n. In the recursive implementation, this loop does not exist. The same effect is generated instead by the cascading recursive calls.

Implementations that use looping (typically by using for and while statements) are said to be iterative. Iterative and recursive strategies are often seen as opposites because they can be used to solve the same problem in rather different ways. These strategies, however, are not mutually exclusive. Recursive functions sometimes employ iteration internally, and you will see examples of this technique in Chapter 8.

# The recursive formulation of fact

The iterative implementation of fact, however, does not take advantage of an important mathematical property of factorials. Each factorial is related to the factorial of the next smaller integer in the following way:

n! = n x (n - 1)!

Thus, 4! is 4 x 3!, 3! is 3 x 2!, and so on. To make sure that this process stops at some point, mathematicians define 0! to be 1. Thus, the conventional mathematical definition of the factorial function looks like this:

n! = \begin{cases} 1 & \text{if } n = 0 \\ n \times (n - 1)! & \text{otherwise} \end{cases}

This definition is recursive, because it defines the factorial of n in terms of the factorial of n - 1. The new problem—finding the factorial of n - 1—has the same form as the original problem, which is the fundamental characteristic of recursion.