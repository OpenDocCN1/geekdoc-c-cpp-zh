```
Listing 2.2 Code for computing the sum of the digits of a nonnegative integer.

```
def add_digits(n):
    if n < 10:
        return n
    else:
        return add_digits(n // 10) + (n % 10)
```
```

# 2.5.3 Alternative notations

Another approach consists of using some alternative general notation that facilitates constructing a diagram. Let $d_{m-1} \cdots d_1 d_0$ represent the sequence of digits that define some nonnegative integer $n$ in base 10 (in other words, $n = d_{m-1} \cdot 10^{m-1} + \cdots + d_1 \cdot 10 + d_0$, with $0 \le d_i \le 9$ for all $i$, and $d_{m-1} \neq 0$ if $m > 1$). In that case the general diagram would be:

![](bbox=[0.18, 0.43, 0.82, 0.56])

and the function can be coded as shown in Listing 2.2, where (n//10) represents $d_0$. Note that the base case for this problem occurs when $n$ contains a single digit (i.e., $n < 10$), for which the result is obviously $n$.

Lastly, in practice more complicated problems may require analyzing multiple examples and scenarios (e.g., distinguishing when the input parameter is odd or even), that lead to different recursive cases.

# 2.5.4 Procedures

The methods seen so far correspond to functions that return values, where the results can be defined through formulas. Therefore, they can be used within expressions in other methods, where they would return specific values given a set of input arguments. However, there exist methods, called “procedures” in certain programming languages (e.g., Pascal), which do not return values. Instead, they may alter data structures