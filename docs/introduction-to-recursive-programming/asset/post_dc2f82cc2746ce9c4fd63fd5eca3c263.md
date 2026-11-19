
![](img/b600ed831cda07dfedb629b85747f559_90_0.png)

Figure 2.8 General diagram for thinking about recursive cases, when a problem is decomposed into several (N) self-similar subproblems.

![](img/b600ed831cda07dfedb629b85747f559_90_1.png)

Figure 2.9 Alternative diagram showing a divide and conquer decomposition, and the recursive thought process, for the problem of finding the largest value in a list. The thick and thin arrows point to the solutions of the problem and subproblems, respectively.

| Inputs | Results |
| :--- | :--- |
| [5, -1, 3, 2, 4, 7, 2] | 7 |
| [5, -1, 3] | 5 |
| [2, 4, 7, 2] | 7 |

Figure 2.9 shows an alternative diagram that indicates the decomposition and recursive thought process for the problem. Both cases illustrate that each recursive call to one of the halves returns the greatest value in the particular half. Therefore, the recursive case can simply return the maximum value in either half. The recursive function (f) is defined as follows:

\( f(a) = \begin{cases} a[0] & \text{if } n = 1, \\ \max(f(a[0:n//2]), f(a[n//2:n])) & \text{if } n > 1. \end{cases} \quad (2.3) \)

### Listing 2.4 Code for computing the maximum value in a list, through a divide and conquer approach.

```
def max_list_length_DaC(a):
    if len(a) == 1:
        return a[0]
    else:
        middle = len(a) // 2
        m1 = max_list_length_DaC(a[0:middle])
        m2 = max_list_length_DaC(a[middle:len(a)])
        return max(m1, m2)

def max_list_limits_DaC(a, lower, upper):
    if lower == upper:
        return a[lower] # or a[upper]
    else:
        middle = (upper + lower) // 2
        m1 = max_list_limits_DaC(a, lower, middle)
        m2 = max_list_limits_DaC(a, middle + 1, upper)
        return max(m1, m2)

# Some list:
v = [5, -1, 3, 2, 4, 7, 2]
# Function calls:
print(max_list_length_DaC(v))
print(max_list_limits_DaC(v, 0, len(v) - 1))
```

Listing 2.4 shows two ways of coding the function. The version that uses the lower and upper limits is usually faster. Naturally, this problem also allows recursive solutions based on a single subproblem whose size is decreased by a single unit. This approach is as efficient as the divide and conquer strategy. However, in practice it may produce runtime errors for large lists (see Chapter 10).

### Listing 2.5 Erroneous Python code for determining if a nonnegative integer n is even.

```
def is_even_incorrect(n):
    if n == 0:
        return True
    else:
        return is_even_incorrect(n - 2)
```

### Listing 2.6 Correct Python code for determining if a nonnegative integer n is even.

```
def is_even_correct(n):
    if n == 0:
        return True
    elif n == 1:
        return False
    else:
        return is_even_correct(n - 2)
```

## 2.6 TESTING

Testing is a fundamental stage in any software development process. In the context of this book its main purpose consists of discovering errors in the code. Testing therefore consists of running the developed software on different instances (i.e., inputs) of a problem in order to detect failures. Novice programmers are strongly encouraged to test their code since the ability to detect and correct errors (e.g., with a debugger) is a basic programming skill. In addition, it teaches valuable lessons in order to avoid pitfalls and code more efficiently and reliably.

Besides checking the basic correctness of the base and recursive cases, when testing recursive code, programmers should pay special attention to possible scenarios that lead to infinite recursions. These usually appear due to missing base cases or by erroneous recursive cases. For example, consider the function in Listing 2.5 whose goal consists of determining whether some nonnegative integer n is even. Both base and recursive cases are correct. Naturally, if a number n is even then so is n - 2, and the function must return the same Boolean value for both integers. Nevertheless, is_even_incorrect only works for even numbers. Let f(n) represent is_even_incorrect(n). A call to f(7) produces the following recursive calls:

### Listing 2.7 Erroneous Python code for adding the first $n$ positive numbers, which produces infinite recursions for most values of $n$.

```
def sum_first_naturals_3(n):
    if n == 1:
        return 1
    else:
        return 2 * sum_first_naturals_3(n / 2) + (n / 2)**2
```

$f(7) \to f(5) \to f(3) \to f(1) \to f(-1) \to f(-3) \to \cdots$

which is an infinite recursion since the process does not halt at a base case. The fact that the function does not contain a base case that returns False provides a warning regarding its correction (not all Boolean functions need two base cases in order to return True or False). Indeed, the method can be fixed by adding that base case. Listing 2.6 shows a function that works for any valid argument ($n \ge 0$).

Another example is the function in Listing 2.7 that uses the recursive case described in (2.1) in order to compute the sum of the first $n$ positive integers ($S(n)$). It is incomplete, and generates infinite recursions for values of $n$ that are not a power of two. Firstly, since Python considers $n$ to be a real number, $n/2$ is also a real number in general. Therefore, if the argument $n$ is an odd integer in any recursive function call then $n/2$ will have a fractional part, and so will the arguments of the following recursive calls. Thus, the algorithm would not halt at the base case $n = 1$ (which is an integer with no fractional part), and would continue to make function calls with smaller and smaller arguments. For example, let $f(n)$ represent `sum_first_naturals_3(n)`. A call to $f(6)$ produces the following recursive calls:

$f(6) \to f(3) \to f(1.5) \to f(0.75) \to f(0.375) \to f(0.1875) \to \cdots$

never stopping at the base case. The only situation in which the algorithm works is when the first argument $n$ is a power of two, since each of the divisions by two produces an even number, eventually reaching $n = 2$ and afterwards $n = 1$, where the function can finally return a concrete value instead of producing another function call.

The method `sum_first_naturals_3` does not work properly due to real-valued arguments. Thus, we could try replacing the real divisions by integer divisions, as shown in Listing 2.8. This forces the arguments to be integers, which prevents infinite recursions. Nevertheless, the function still does not work properly for arguments that are not powers of two. The issue with sum_first_naturals_4 is that it is incomplete. In particular, although the recursive case is correct, it only applies when n is even. Figure 2.10 shows how to derive the recursive case ($S(n) = 2S((n-1)/2) + ((n+1)/2)^2$ for the problem and decomposition when n is odd. The complete function is therefore:

Original problem: $S(n)$

![](img/b600ed831cda07dfedb629b85747f559_94_0.png)

$S(n) = 2S(\frac{n-1}{2}) + (\frac{n+1}{2})^2$

![](img/b600ed831cda07dfedb629b85747f559_94_1.png)

Figure 2.10 Diagram showing a decomposition of the sum of the first $n$ positive integers $S(n)$ that uses two subproblems of (roughly) half the size as the original, when $n$ is odd.

### Listing 2.8 Incomplete Python code for adding the first $n$ positive numbers.

```
def sum_first_naturals_4(n):
    if n == 1:
        return 1
    else:
        return 2 * sum_first_naturals_4(n // 2) + (n // 2)**2
```

\(\begin{aligned} S(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2S(\frac{n}{2}) + (\frac{n}{2})^2 & \text{if } n > 1 \text{ and } n \text{ is even,} \\ 2S(\frac{n-1}{2}) + (\frac{n+1}{2})^2 & \text{if } n > 1 \text{ and } n \text{ is odd,} \end{cases} \end{aligned}\)

and the corresponding code is shown in Listing 2.9. With the new recursive case, every argument to function sum_first_naturals_5 will also be an integer (given an initial integer input). Finally, replacing the real divisions (/) by integer divisions (//) would also lead to a correct algorithm.

### Listing 2.9 Python code for adding the first $n$ positive numbers based on using two subproblems of (roughly) half the size as the original.

```
def sum_first_naturals_5(n):
    if n == 1:
        return 1
    elif n % 2 == 0:
        return 2 * sum_first_naturals_5(n / 2) + (n / 2)**2
    else:
        return (2 * sum_first_naturals_5((n - 1) / 2)
            + ((n + 1) / 2)**2)
```

## 2.7 EXERCISES

- **Exercise 2.1** — Let $n$ be some positive integer. Consider the problem of determining the number of bits set to 1 in the binary representation of $n$ (i.e., $n$ expressed in base 2). For example, for $n = 25_{10} = 11001_2$ (the subscript indicates the base in which a number is expressed), the result is three bits set to 1. Indicate the size of the problem and provide a mathematical expression for such size.

- **Exercise 2.2** — Consider the function that adds the first $n$ positive integers in (1.5). Define a more general function that it is also applicable to all nonnegative integers. In other words, modify the function considering that it can also receive $n = 0$ as an input argument. Finally, code the function.

- **Exercise 2.3** — Use similar diagrams as in Figures 2.6 and 2.10 in order to derive recursive definitions of the sum of the first $n$ positive integers ($S(n)$), where the recursive case will add the result of four subproblems of (roughly) half the size as the original. Finally, define and code the full recursive function.

- **Exercise 2.4** — Consider the problem of printing the digits of some nonnegative integer $n$ on the console vertically, in “normal” order, where the most significant digit must appear on the first line, the second most significant digit on the second line, and so on. For instance, if $n = 2743$ the program must print the following lines on the console:
