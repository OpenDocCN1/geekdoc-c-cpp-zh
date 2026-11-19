# Listing 10.5 Recursive algorithm for computing Fibonacci numbers in linear time, by using memoization.

```
def fib_memoization(n, a):
    if n == 1 or n == 2:
        return 1
    elif a[n] > 0:
        return a[n]
    else:
        a[n] = fib_memoization(
            n - 1, a) + fib_memoization(n - 2, a)
        return a[n]

n = 100
print(fib_memoization(n, [0] * (n + 1)))
```

function `fibonacci` also requires on the order of $n$ units of storage space on the program stack, as described in Section 10.3.3.

Section 7.4 described two recursive algorithms for solving the longest palindrome substring problem, whose runtime is exponential with respect to the length of the input string. We will now see a solution based on memoization that runs in quadratic time. In particular, Listing 10.6 contains a memoized version of Listing 7.7. Besides the initial string `s` of length $n$, the method incorporates three additional parameters. Firstly, it uses lower ($i$) and upper ($j$) indices in order to specify the substring where the function will search for a longest palindrome substring. In addition, it will use an $n \times n$-dimensional matrix $\mathbf{L}$ of strings that will contain the longest palindrome substrings found by the method (naturally, it is possible to implement a more efficient version that, instead of using that entire matrix, only stores the longest palindrome substring found by the method at any given time). In particular, the element $l_{i,j}$ will be the longest palindrome substring found within the substring `s`$_{i,j}$, where $i \le j$. Initially, the method is called with the string `s`, matrix $\mathbf{L}$ where every entry is initialized to the empty string, and $0$ and $n-1$ as the lower and upper indices, respectively.

The method starts by checking whether the problem has already been solved. In that case the element $l_{i,j}$ will contain a nonempty string, which the method can directly return (lines 2 and 3). The next condition checks $i > j$, returning an empty string if the condition is `True`. In lines 6–8 the algorithm checks if the substring determined by the indices