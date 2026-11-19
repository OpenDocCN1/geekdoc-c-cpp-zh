
method also uses a while loop in order to simulate the recursive calls, where its condition is the negated expression used to detect the base case in the recursive function. The `if` statement distinguishes the two scenarios related to the two recursive cases. In both situations only one parameter needs to be updated. Finally, the variable `z` is initialized and updated in every iteration, and stores the final result. Given the practical equivalence of both algorithms, the decision to use one or another can be based on which is more readable. In this example, both algorithms are easy to understand given the problem they are designed to solve. However, tail-recursive methods generally provide a greater emphasis on problem decomposition.

Finally, in order to improve efficiency, many modern compilers are able to detect tail-recursive methods and transform them into iterative versions automatically. Nevertheless, Python does not support this feature, which is often referred to as “tail recursion elimination.” One of the arguments of Guido van Rossum, who created the Python language, is that it would make debugging harder. In addition, he recommends using iteration over tail recursion. The opinion of the author of the present book is that, if efficiency and the limitation on the size of the program stack are relevant issues, then clearly iterative methods should be used over tail-recursive ones. However, if those aspects are not problematic, then programmers should consider the implementation that better reflects the thinking process involved in solving the problem. In other words, the decision should depend on which version is more readable and maintainable.

## 11.2 TAIL RECURSION BY THINKING ITERATIVELY

Tail recursive algorithms can obviously be derived by thinking recursively, as illustrated in Chapter 5. However, it is possible to develop them by thinking iteratively. This section examines this idea through the factorial function and the base conversion problem.

### 11.2.1 Factorial

Consider the iterative version of the factorial function in Listing 11.3. The method computes the final value progressively by repeating the operations inside the while loop. In this algorithm, the initial parameter `n` controls the number of iterations of the loop, while `p` can be regarded as an accumulator variable that stores an intermediate product, and will end up holding the final factorial. Table 11.1 shows the values of the variables and parameters (i.e., the program state) of the method before every iteration of the loop when computing 4! (in other words, each entry in the table shows the values of n and p when the program evaluates the condition in line 3).

### Listing 11.3 Iterative factorial function.

```
def factorial_iterative(n):
    p = 1
    while n > 0:
        p = p * n
        n = n - 1
    return p
```

### Listing 11.4 Tail-recursive factorial function and wrapper method.

```
def factorial_tail(n, p):
    if n == 0:
        return p
    else:
        return factorial_tail(n - 1, p * n)

def factorial_tail_recursive_wrapper(n):
    return factorial_tail(n, 1)
```

It is possible to build an equivalent tail-recursive factorial function that performs the same operations as the iterative algorithm. In particular, the method (say, f) would require both parameters n and p, and would need to perform function calls in which the arguments take

### Table 11.1 Program state related to the iterative factorial function when computing 4!.

| n | p |
|---|---|
| 4 | 1 |
| 3 | 4 |
| 2 | 12 |
| 1 | 24 |
| 0 | 24 |

![](img/b600ed831cda07dfedb629b85747f559_379_0.png)

Figure 11.2 Similarities between the iterative and tail-recursive codes that compute the factorial function.

the values in the rows of Table 11.1. In other words, the tail-recursive method would need to generate the following recursive calls:

```
f(4, 1)
= f(3, 4)
= f(2, 12)
= f(1, 24)
= f(0, 24) = 24.
```

This generates a correspondence between a tail-recursive call and an iteration of the iterative algorithm. Specifically, the recursive rule is clearly f(n,p) = f(n - 1, p * n), which essentially carries out (the variable update) operations inside the loop of the iterative version. Observe that n controls the number of function calls, while p will contain the intermediate and final results. The last call corresponds to the base case (when n = 0), where the method must return its second argument. Finally, the factorial of n is achieved by calling f(n, 1), where the parameters n and p take the values of the corresponding variables in the iterative version before running the loop. Listing 11.4 shows a possible implementation, where a wrapper function is in charge of calling the recursive method with its second argument set to one. The iterative and tail-recursive functions are essentially equivalent. Figure 11.2 points out the similarities between both methods (the recursive case appears before the base case in order to use the condition n > 0 in the recursive method).

### Listing 11.5 Iterative conversion of a nonnegative integer n into its representation in base b.

```
def decimal_to_base_iterative(n, b):
    s = 0
    p = 1
    while n > 0:
        s = s + (n % b) * p
        p = p * 10
        n = n // b
    return s
```

### Table 11.2 Program state related to the iterative base conversion function in Listing 11.5, when obtaining the base-5 representation of 142, which is 1032.

| n | b | p | s |
|---|---|---|---|
| 142 | 5 | 1 | 0 |
| 28 | 5 | 10 | 2 |
| 5 | 5 | 100 | 32 |
| 1 | 5 | 1000 | 32 |
| 0 | 5 | 10000 | 1032 |

### 11.2.2 Decimal to base b conversion

This iterative way of thinking can be applied in order to build tail-recursive algorithms for many problems. Consider the more complex base conversion problem addressed in Section 4.2.2. We could envision an iterative algorithm that takes the steps shown in Table 11.2 in order to compute the base-5 representation of 142 (which is 1032). Besides the parameters, the method requires a variable s that will hold intermediate results and will end up storing the final value. In addition, an extra variable p contains a power of 10 needed to update s. In each step n is modified by performing an integer division by the base (n//b), p is multiplied by 10, and s is an accumulator variable that is updated by adding (n%b) * p. Listing 11.5 implements this iterative algorithm, where initially p = 1 and s = 0. Finally, when n reaches 0 the result is stored in s and the method can return it.

### Listing 11.6 Tail-recursive base conversion function and wrapper method.

```
1 def decimal_to_base_tail(n, b, p, s):
2     if n == 0:
3         return s
4     else:
5         return decimal_to_base_tail(n // b, b, 10 * p,
6             s + (n % b) * p)
7
8 def decimal_to_base_tail_wrapper(n, b):
9     return decimal_to_base_tail(n, b, 1, 0)
```

### Listing 11.7 The Ackermann function implemented in Python.

```
1 def ack(m, n):
2     if m == 0:
3         return n + 1
4     elif n == 0:
5         return ack(m - 1, 1)
6     else:
7         return ack(m - 1, ack(m, n - 1))
```

An analogous tail-recursive function would have to simulate the iterations of the while loop by using function calls. The variables (and parameters) of the iterative version would be parameters in the recursive algorithm, and the recursive function call would need to capture how they are updated inside the iterative loop (lines 5–7). Finally, the base case is reached when n = 0, where the method can return s, since it will hold the final result. Listing 11.6 contains the tail-recursive function, together with a wrapper method in order to initialize p to one and s to zero. Note how the arguments in the recursive call reflect the variable updates of the iterative algorithm inside the loop.

Although the tail-recursive functions in Listings 11.4 and 11.6 are obviously recursive, this way of constructing them is in accordance with the imperative programming paradigm, which focuses on the variables and parameters that determine the state of the program. Observe that the approach does not rely on problem decomposition or induction in order to develop the methods. Instead, the recursive algorithms simply mimic the iterative versions. The resulting algorithms can therefore be confusing to other programmers who might try to understand the code from a problem decomposition perspective. In addition, due to the disad-
