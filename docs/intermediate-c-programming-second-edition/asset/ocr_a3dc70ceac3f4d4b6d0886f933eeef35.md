If the first number is 1, then the remaining value to be partitioned is n - 1. By definition, there are f(n - 1) ways to partition the remaining n - 1. If the first number is 2, there are f(n - 2) ways to partition the remaining n - 2. The first number can be 1, or 2, or 3, .... The value of f(n) is therefore the sum of all the different cases when the first number is 1, 2, 3, ..., n - 1, or n, i.e.,

f(n) = f(n-1) + f(n-2) + ... + f(1) + 1 + \sum_{i=1}^{n-1} f(i), \text{if } n > 1. (13.5)

There is a convenient closed form solution to f(n):

```
f(n)       = f(n-1)      +f(n-2) + f(n-3) + ... + 1
- f(n-1)   =             +f(n-2) + f(n-3) + ... + 1
-----------------------------------------------------
f(n) - f(n-1) = f(n-1)
f(n)       = 2f(n-1)
(13.6)
```

There are $2^{n-1}$ ways to partition the integer n.

# 13.4.1 Count the Number of “1”s

The partition problem has many variations. In this variation, we count how many “1”s are used for partitioning n. Suppose g(n) is the answer. First observe that g(1) = 1 and g(2) = 2. The more complicated cases can be related to the simpler cases with the following logic. Observe that there are $2^{n-2}$ partitions of n that begin with the digit “1”. There may be “1”s in the partitions of the remaining value, n - 1. Thus, when the first number is “1”, we use $2^{n-2} + g(n - 1)$ “1”’s. We do not need to worry about the value of g(n - 1); instead, we just use it. When the first number is “2”, “1” is not used for the first number but “1” may be used for partitioning the remaining value n - 2. By definition, “1” is used g(n - 2) times when partitioning n - 2. The value of g(n) can be calculated

![](bbox=[0.52, 0.41, 0.9, 0.6])

FIGURE 13.4: Count the occurrences of “1” when partitioning n.

g(n) = 2^{n-2} + g(n-1) + g(n-2) + ... + g(1), \text{when } n > 1 (13.7)

To obtain the closed form, first find the relationship between g(n) and g(n - 1):

```
g(n)       = 2^{n-2} + g(n-1)      +g(n-2) + g(n-3) + ... + g(1)
- g(n-1)   = 2^{n-3}             +g(n-2) + g(n-3) + ... + g(1)
----------------------------------------------------------------
g(n) - g(n-1) = 2^{n-3} + g(n-1)
g(n)       = 2^{n-3} + 2g(n-1)
(13.8)
```