+   18.1.2 What is a recursive definition? (p. 961)
+   18.1.3 What is a recursive algorithm? (p. 961)
+   18.1.4 What happens if a recursive function does not have a base case?
+   (p. 962)

# 18.2 Recursive Algorithms with Simple Variables

Let's look at another example: calculating a factorial. The factorial of a number N (written N!) is N multiplied by N - 1, N - 2, N - 3, and so on. Another way of expressing factorial is

N! = N x (N - 1)!

This expression looks like a recursive definition. (N - 1)! is a smaller instance of N!—that is, it takes one less multiplication to calculate (N - 1)! than it does to calculate N! If we can find a base case, we can write a recursive algorithm. Fortunately, we don't have to look too far: 0! is defined in mathematics to be 1.

```
Factorial (In: n)

IF n is 0
    Return 1
ELSE
    Return n * Factorial (n-1)
```

This algorithm can be coded directly as follows:

```
int Factorial(int n)
// Returns the factorial of n.
// Pre: n >= 0
{
    if (n == 0)
        return 1;      <-- // Base case
    else
        return n * Factorial(n - 1); <-- // General case
}
```

Let's trace this function with an original n of 4.

Call 1: n is 4. Because n is not 0, the else branch is taken. The Return