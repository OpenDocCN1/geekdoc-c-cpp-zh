
| 0 | 0 | 0 | 1 |
|---|---|---|---|
| 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 |

Figure 3.11 An algorithm processes the shaded bits of numbers from 1 to 2^n - 1 (for n = 4).

**Exercise 3.9** — Specify recurrence relations that describe the runtime of algorithms that implement functions (1.14), (1.15), (1.16), and (1.19).

**Exercise 3.10** — Solve the following recurrences, but without computing multiplicative constants ($C_i$). Thus, in this exercise the base cases are not needed.

- a) $T(n) = 4T(n-1) - 5T(n-2) + 2T(n-3) + n - 3 + 5n^2 \cdot 2^n$
- b) $T(n) = T(n-1) + 3n - 3 + n^3 \cdot 3^n$
- c) $T(n) = 5T(n-1) - 8T(n-2) + 4T(n-3) + 3 + n^2 + n2^n$

**Exercise 3.11** — Define a recurrence relation for the runtime of Listing 2.6, then solve it through the expansion method and the general method for difference equations. Finally, determine its order of growth.

**Exercise 3.12** — Solve the following recurrence relation through the expansion method:

```
T(n) = \begin{cases} 1 & \text{if } n = 0, \\ 1 + \sum_{j=0}^{n-1} T(j) & \text{if } n > 0. \end{cases}
```

**Exercise 3.13** — Solve the following recurrence relation through the expansion method:

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2T(n/4) + \log_2 n & \text{if } n > 1. \end{cases} \)

**Exercise 3.14** — Solve the recurrence relation in (3.18) through the general method for difference equations.

**Exercise 3.15** — Define a recurrence relation for the runtime of Listing 2.9, solve it through the master theorem, the expansion method, and the general method for difference equations. Finally, determine its order of growth.

**Exercise 3.16** — Solve the following recurrence relation through the master theorem, the expansion method, and the general method for difference equations. Finally, determine its order of growth.

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 3T(n/2) + n & \text{if } n > 1, \end{cases} \)

where \( n \) is a power of 2.

**Exercise 3.17** — Solve the recurrence relation in (3.32) through the general method for difference equations.

**Exercise 3.18** — Solve the following recurrence relations:

- a) \( T(n) = 2T(n - 1) + 3n - 2 \), with \( T(0) = 0 \).
- b) \( T(n) = T(n/2) + n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- c) \( T(n) = T(n/\alpha) + n \), with \( T(1) = 0 \), and where \( \alpha \ge 2 \) is an integer.
- d) \( T(n) = T(n/3) + n^2 \), with \( T(1) = 1 \), and \( n \) is a power of 3.
- e) \( T(n) = 3T(n/3) + n^2 \), with \( T(1) = 0 \), and \( n \) is a power of 3.
- f) \( T(n) = 2T(n/4) + n \), with \( T(1) = 1 \), and \( n \) is a power of 4.
- g) \( T(n) = T(n/2) + \log_2 n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- h) \( T(n) = 4T(n/2) + n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- i) \( T(n) = 2T(n/2) + n \log_2 n \), with \( T(1) = 1 \), and \( n \) is a power of 2.
- j) \( T(n) = \frac{3}{2}T(n/2) - \frac{1}{2}T(n/4) - \frac{1}{n} \), with \( T(1) = 1 \), \( T(2) = 3/2 \), and \( n \) is a power of 2.

## Linear Recursion I: Basic Algorithms

> Do the difficult things while they are easy and do the great things while they are small. A journey of a thousand miles must begin with a single step.
> — Lao Tzu

RECURSIVE methods can be categorized according to the number of times they invoke themselves in the recursive cases. This chapter examines methods that not only call themselves just once, but also process the output of the recursive call before producing or returning their own result. This common type of recursion is known as **linear recursion**, where the single recursive call is not the last operation carried out by the method. This chapter will present numerous problems and respective linear-recursive solutions that we will design by relying on the concepts and methodology introduced in Chapters 1 and 2. Finally, if the single recursive call is the method's last action, we say we are using **tail recursion**. This special type of recursion will be covered in Chapter 5.

Linear recursion is the simplest type of recursion, and can be viewed as an alternative way to implement iterative loops that carry out a certain number of operations repeatedly. In this regard, although it is fairly straightforward to solve the problems discussed in this chapter iteratively, linear recursion provides the clearest examples of how to think and program recursively. The chapter will therefore present examples of how to apply recursive concepts (i.e., problem decomposition and induction), which the reader should comprehend before tackling more complex problems and types of recursion.

### 4.1 ARITHMETIC OPERATIONS

This section presents recursive solutions to several elemental arithmetic computations. We will examine them for illustration purposes, since most correspond to simple operations that can be implemented through basic commands or expressions.

### 4.1.1 Power function

A classical problem used to illustrate recursion is the power function. The goal is to calculate b to the power of n:

$b^n = \prod_{i=1}^{n} b = \underbrace{b \times b \times ... \times b}_{n \text{ times}}$

where the base b is a real number, and the exponent n is a nonnegative integer (in Python, powers can be obtained through the ** operator.) The following subsections examine algorithms that can compute the power in linear and logarithmic time.

### 4.1.1.1 Powers in linear time

According to the methodology presented in Figure 2.1, the first step consists of determining the size of the problem, which is related to the input parameters. For this problem, only the exponent is relevant for determining the number of operations that algorithms need to solve it. Clearly, the runtime of the algorithms increases as n grows, since the result would require more multiplications. Thus, the exponent n is the size of the problem. The base case corresponds to trivial instances of the problem, with minimum size. Since n is a nonnegative integer, the smallest instance is b^0, which is equal to one.

In the decomposition step we have to consider smaller and simpler self-similar subproblems that stem from reducing the size of the problem. In this section we will simply decrement it by a single unit, which leads to the following diagram:

![](img/b600ed831cda07dfedb629b85747f559_146_0.png)

### Listing 4.1 Power function in linear time for nonnegative exponents.

```
def power__linear(b, n):
    if n == 0:
        return 1
    else:
        return b * power__linear(b, n - 1)
```

where \(f(b, n) = b^n\) is naturally a function of the two parameters \(b\) and \(n\). It is apparent that if we assume to know the solution to \(f(b, n-1) = b^{n-1}\), then all we need to do in the recursive case is multiply it times \(b\) in order to obtain \(b^n\). Together with the base case, the function can be implemented as shown in Listing 4.1.

It is an example of linear recursion since there is only one function call in the recursive case, and the recursive call is not the last operation that the algorithm performs in the recursive case. Even though the function call is the last element in the expression (in line 5), the method first evaluates it, and then it processes it, multiplying the result times \(b\). Thus, the function is not tail-recursive. It is also important to note that the function does not need a base case when \(n = 1\), since it would be redundant. Finally, the computational complexity of this algorithm is linear with respect to \(n\). In particular, the runtime can be defined through:

\(T(n) = \begin{cases} 1 & \text{if } n = 0, \\ T(n-1) + 1 & \text{if } n > 0, \end{cases}\) (4.1)

where \(T(n) = n + 1 \in \Theta(n)\).

If the problem statement allowed negative integer exponents as well, the size of the problem would be the absolute value of \(n\). In this variant the base case also occurs when \(n = 0\), and the recursive case is identical if \(n > 0\). When \(n\) is negative the decomposition needs to reduce the size of the problem, ensuring that the corresponding subproblem gets closer to the base case. Thus, for this recursive case we need to increment \(n\). The diagram that illustrates the thought process would be:
