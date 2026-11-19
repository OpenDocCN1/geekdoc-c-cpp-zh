

recursive one, and vice versa. Choosing which one to use may depend on several factors, such as the computational problem to solve, efficiency, the language, or the programming paradigm. For instance, iteration is preferred in imperative languages, while recursion is used extensively in functional programming, which follows the declarative paradigm.

The examples shown so far in the book can be coded easily through loops. Thus, the benefit of using recursion may not be clear yet. In practice, the main advantage of using recursive algorithms over iterative ones is that for many computational problems they are much simpler to design and comprehend. A recursive algorithm could resemble more closely the logical approach we would take to solve a problem. Thus, it would be more intuitive, elegant, concise, and easier to understand.

In addition, recursive algorithms use the program stack implicitly to store information, where the operations carried out on it (e.g., push and pop) are transparent to the programmer. Therefore, they constitute clear alternatives to iterative algorithms where it is the programmer’s responsibility to explicitly manage a stack (or similar) data structure. For instance, when the structure of the problem or the data resembles a tree, recursive algorithms may be easier to code and comprehend than iterative versions, since the latter may need to implement breadth- or depth-first searches, which use queues and stacks, respectively.

In contrast, recursive algorithms are generally not as efficient as iterative variants, and use more memory. These drawbacks are related to the use of the program stack. In general, every call to a function, whether it is recursive or not, allocates memory on the program stack and stores information on it, which entails a higher computational overhead. Thus, a recursive program cannot only be slower than an iterative version, a large number of calls could cause a stack overflow runtime error. Furthermore, some recursive definitions may be considerably slow. For instance, the Fibonacci codes in Listings 1.3 and 1.4 run in exponential time, while Fibonacci numbers can be computed in (much faster) logarithmic time. Lastly, recursive algorithms are harder to debug (i.e., analyze a program step by step in order to detect errors and fix them), especially if the functions invoke themselves several times, as in Listings 1.3 and 1.4.

Finally, while in some functional programming languages loops are not allowed, many other languages support both iteration and recursion. Thus, it is possible to combine both programming styles in order to build algorithms that are not only powerful, but also clear to understand (e.g., backtracking). Listing 1.4 shows a simple example of a recursive function that contains a loop.

## 1.6 递归的类型

Recursive algorithms can be categorized according to several criteria. This last section briefly describes the types of recursive functions and procedures that we will use and analyze throughout the book. Each type will be illustrated through recursive functions that, when invoked with certain specific arguments, can be used for computing Fibonacci numbers ($F(n)$). Lastly, recursive algorithms may belong to several categories.

### 1.6.1 线性递归

Linear recursion occurs when methods call themselves only once. There are two types of linear-recursive methods, but we will use the term “linear recursion” when referring to methods that process the result of the recursive call somehow before producing or returning its own output. For example, the factorial function in (1.3) belongs to this category since it only carries out a single recursive call, and the output of the subproblem is multiplied by $n$ in order to generate the function’s result. The functions in (1.5), (1.9), and (1.10) are also clear examples of linear recursion. The following function provides another example:

```
f(n) = \begin{cases} 1 & \text{if } n = 1 \text{ or } n = 2, \\ \lfloor \Phi \cdot f(n-1) + \frac{1}{2} \rfloor & \text{if } n > 2, \end{cases} \quad (1.14)
```

where $\Phi = (1 + \sqrt{5})/2 \approx 1.618$ is a constant also known as the “golden ratio,” and where $\lfloor \cdot \rfloor$ denotes the floor function. In this case, $F(n) = f(n)$ is the $n$-th Fibonacci number. Chapter 4 covers this type of linear-recursive algorithms in depth.

### 1.6.2 尾递归

A second type of linear recursion is called “tail recursion.” Methods that fall into this category also call themselves once, but the recursive call is the last operation carried out in the recursive case. Therefore, they do not manipulate the result of the recursive call. For example, consider the following tail-recursive function:

```
f(n, a, b) = \begin{cases} b & \text{if } n = 1, \\ f(n-1, a + b, a) & \text{if } n > 1. \end{cases} \quad (1.15)
```

Observe that in the recursive case the method simply returns the result of a recursive call, which does not appear within a mathematical or logical expression. Therefore, the recursive case is simply specifying relationships between sets of arguments for which the function returns the same value. As the algorithm carries out recursive calls it modifies the arguments until it is possible to compute the solution easily in a base case. In this example Fibonacci numbers can be recovered through F(n) = f(n, 1, 1). This type of recursive algorithm will be covered in Chapter 5.

### 1.6.3 多重递归

Multiple recursion occurs when a method calls itself several times in some recursive case (see Chapter 7). If the method invokes itself twice it is also called “binary recursion.” Examples seen so far include the functions in (1.2), (1.6), (1.7), and (1.11). The following function uses multiple recursion in order to provide an alternative definition of Fibonacci numbers (F(n) = f(n)):

```
f(n) = \begin{cases} 1 & \text{if } n = 1 \text{ or } n = 2, \\ [f(\frac{n}{2} + 1)]^2 - [f(\frac{n}{2} - 1)]^2 & \text{if } n > 2 \text{ and } n \text{ even,} \\ [f(\frac{n+1}{2})]^2 + [f(\frac{n-1}{2})]^2 & \text{if } n > 2 \text{ and } n \text{ odd.} \end{cases} \quad (1.16)
```

This type of recursion appears in algorithms based on the “divide and conquer” design strategy, covered in Chapter 6.

### 1.6.4 互递归

A set of methods are said to be mutually recursive when they can call each other in a cyclical order. For example, a function f may call a second function g, which in turn can call a third function h, which can end up calling the initial function f. This type of recursion is also called “indirect” since a method might not invoke itself directly within its body, but through a cyclical chain of calls. For example, consider the two following functions:

```
A(n) = \begin{cases} 0 & \text{if } n = 1, \\ A(n - 1) + B(n - 1) & \text{if } n > 1, \end{cases} \quad (1.17)

B(n) = \begin{cases} 1 & \text{if } n = 1, \\ A(n - 1) & \text{if } n > 1. \end{cases} \quad (1.18)
```

It is clear that \( A \) is recursive since it calls itself, but the recursion in \( B \) is achieved indirectly by calling \( A \), which in turn calls \( B \). Thus, recursion arises since invoking \( B \) can produce other calls to \( B \) (on simpler instances of the problem). These functions can also be used to generate Fibonacci numbers. In particular, \( F(n) = B(n) + A(n) \). Mutual recursion will be covered in Chapter 9.

### 1.6.5 嵌套递归

Nested recursion occurs when an argument of a recursive function is defined through another recursive call. Consider the following function:

```
\( f(n, s) = \begin{cases} 1 + s & \text{if } n = 1 \text{ or } n = 2, \\ f(n - 1, s + f(n - 2, 0)) & \text{if } n > 2. \end{cases} \) (1.19)
```

The second parameter of the recursive call is an expression that involves yet another recursive function call. In this case, Fibonacci numbers can be recovered through \( F(n) = f(n, 0) \). This type of recursion is rare, but appears in some problems and contexts related to tail recursion. Finally, an overview of nested recursion is covered in Chapter 11.

## 1.7 练习

### Exercise 1.1 — What does the following function calculate?

```
\( f(n) = \begin{cases} 1 & \text{if } n = 0, \\ f(n - 1) \times n & \text{if } n > 0. \end{cases} \)
```

### Exercise 1.2 — Consider a sequence defined by the following recursive definition: \( s_n = s_{n-1} + 3 \). Calculate its first four terms, by considering that: (a) \( s_0 = 0 \), and (b) \( s_0 = 4 \). Provide a nonrecursive definition of \( s_n \) in both cases.

### Exercise 1.3 — Consider a sequence defined by the following recursive definition: \( s_n = s_{n-1} + s_{n-2} \). If we are given the initial values of \( s_1 \) and \( s_2 \) we have enough information to build the entire sequence. Show that it is also possible to construct the sequence when given two arbitrary values \( s_i \) and \( s_j \), where \( i < j \). Finally, find the elements of the sequence between \( s_1 = 1 \) and \( s_5 = 17 \).

### Exercise 1.4 — The set “descendants of a person” can be defined recursively as the children of that person, together with the descendants

