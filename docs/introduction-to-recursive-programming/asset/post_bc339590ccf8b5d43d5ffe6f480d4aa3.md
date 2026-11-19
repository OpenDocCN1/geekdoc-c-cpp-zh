
3. If $a > b^k$, then, solving the geometric series:

```
T(n) = cn^{\log_b a} + dn^k \frac{(\frac{n}{b^k})^{\log_b a} - 1}{(\frac{n}{b^k}) - 1}
= cn^{\log_b a} + dn^k \frac{n^{\log_b a} - 1}{n - 1}
= (c + \frac{d}{K}) n^{\log_b a} - \frac{d}{K} n^k,
```

where $K = a/b^k - 1$ is a constant. Finally, since $a > b^k$ implies that $\log_b a > k$, we have:

```
T(n) \in \Theta(n^{\log_b a}).
```

### 3.3.1.3 Additional examples

A recurrence relation that captures the runtime of Listings 1.2 and 2.4 could be:

```
T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2T(n/2) + 1 & \text{if } n > 1, \end{cases} \quad (3.30)
```

where we have made the assumptions that multiplicative constants are equal to 1, and that the size of the subproblems is exactly half of the original problem's. The recurrence relations $T(n/2)$ times two since the algorithm needs to invoke itself twice in the recursive cases, with different arguments in each call. In addition, it adds the constant 1 since the results of the subproblems need to be added and returned by the method. Lastly, for simplicity, we do not need to specify a base case for $n = 2$. These assumptions will not affect the runtime's order of growth.

The recurrence relation can be solved through the expansion method as follows:

```
T(n) = 2T(n/2) + 1
= 2[2T(n/4) + 1] + 1 = 4T(n/4) + 2 + 1
= 4[2T(n/8) + 1] + 2 + 1 = 8T(n/8) + 4 + 2 + 1
= 8[2T(n/16) + 1] + 4 + 2 + 1 = 16T(n/16) + 8 + 4 + 2 + 1
\vdots
= 2^i T(n/2^i) + \sum_{j=0}^{i-1} 2^j = 2^i T(n/2^i) + 2^i - 1.
```

The base case \( T(1) = 1 \) occurs when \( n = 2^i \). Substituting yields:

\( T(n) = n + n - 1 = 2n - 1 \in \Theta(n), \)

where \( T(n) \) is a linear function of \( n \). Naturally, this result is in accordance with the master theorem (see (3.28)), since the recurrence relation is a special case of (3.29), where \( a = 2 \), \( b = 2 \), and \( k = 0 \). Therefore, \( T(n) \in \Theta(2^{2 \log n}) = \Theta(n) \).

Consider the functions in Listing 1.5. The first two methods decompose the problem by reducing its size by a unit. Thus, the associated recurrence relation could be:

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ T(n-1) + 1 & \text{if } n > 1, \end{cases} \)

which is a special case of (3.21), where \( T(n) \in \Theta(n) \). Instead, the third method decomposes the original problem in two of half the size, where the subsolutions do not need to be processed any further. Therefore, the corresponding recurrence relation can be identical to the one in (3.30).

Finally, we will study the computational time complexity of Listings 2.2 and 2.3. The associated recurrence relation (ignoring multiplicative constants) is:

\( T(n) = \begin{cases} 1 & \text{if } n < 10, \\ T(n/10) + 1 & \text{if } n \ge 10. \end{cases} \) (3.31)

It is different than the previous recurrences since the base case is defined on an interval. Nevertheless, by assuming that the input will be a power of 10, we can use an alternative definition of the recurrence:

\( T(n) = \begin{cases} 1 & \text{if } n = 1, \\ T(n/10) + 1 & \text{if } n > 1. \end{cases} \) (3.32)

Both functions are equivalent for \( n = 10^p \) (and \( p \ge 0 \)).

The second recurrence is a special case of (3.29), where \( a = 1 \), \( b = 10 \), and \( k = 0 \). Thus, the master theorem indicates that its complexity is logarithmic, since \( T(n) \in \Theta(n^k \log n) = \Theta(\log n) \).

We can obtain this result by the expansion method as follows:

```
T(n) = T(n/10) + 1
   = [T(n/100) + 1] + 1 = T(n/10^2) + 2
   = [T(n/1000) + 1] + 2 = T(n/10^3) + 3
   = [T(n/10000) + 1] + 3 = T(n/10^4) + 4
   :
   = T(n/10^i) + i.
```

The base case is obtained when n/10^i = 1, or in other words, when i = log10 n. Substituting we obtain:

```
T(n) = T(1) + log10 n = 1 + log10 n ∈ Θ(log n).
```

## 3.3.2 General method for solving difference equations

The expansion method is effective at solving recurrence relations in which the recursive function appears only once in the recursive definitions. This section describes a powerful approach, denoted in this book as the “general method for difference equations,” which allows us to solve recurrences that may “call” themselves several times. In particular, the method can be used to solve recurrences of the following form:

```
T(n) = \underbrace{-a_1 T(n-1) - \dots - a_k T(n-k)}_{T \text{ difference terms}} + \underbrace{P_1^d(n)b_1^n + \dots + P_{d'}^{d'}(n)b_{d'}^n}_{\text{polynomial} \times \text{exponential terms}}, \quad (3.33)
```

where $a_i$ and $b_i$ are constants, and $P_{d_i}(n)$ are polynomials in $n$ of degree $d_i$. Terms involving $T$ may appear several times on the right-hand side of the definition. Moreover, their arguments are necessarily $n$ minus some integer constant. Thus, these recurrence relations are also known as “difference equations.” In this book we will call these terms involving $T$ the “T difference” terms, to emphasize that the arguments cannot take the form $n/b$, where $b$ is a constant (if these terms appear it is necessary to transform the recurrence). In addition, the right-hand side of the definition may contain several terms that consist of a polynomial times a power of the input $n$ (i.e., an exponential).

Instead of providing a general procedure directly, the following subsections will explain the method progressively, starting with simple recurrences, and introducing new elements as they grow in complexity.

### 3.3.2.1 Homogeneous recurrences and different roots

Homogeneous recurrence relations only contain $T$ difference terms:

$T(n) = -a_1 T(n-1) - \dots - a_k T(n-k)$.

The first step for solving them consists of passing every term to the left-hand side of the definition:

$T(n) + a_1 T(n-1) + \dots + a_k T(n-k) = 0$.

Subsequently, we define its associated **characteristic polynomial** by applying the change $x^{k-z} = T(n-z)$ for $z = 0, \dots, k$:

$x^k + a_1 x^{k-1} + \dots + a_{k-1} x + a_k$.

All we have done is replace $T(n)$ with $x^k$, $T(n-1)$ with $x^{k-1}$, and so on. The coefficient $(a_k)$ associated with the $T$ difference term that has the smallest argument will be the polynomial's constant. The next step consists of finding the $k$ roots of the characteristic polynomial. If $r_i$ is its $i$-th root then it can be expressed in factorized form as:

$(x - r_1)(x - r_2) \dots (x - r_k)$.

If all of the roots are different then the nonrecursive expression for $T$ will be:

$T(n) = C_1 r_1^n + \dots + C_k r_k^n$. (3.34)

Finally, the values of the constants will depend on the base cases of $T$, and will be found by solving a system of $k$ linear equations with $k$ unknown variables (the constants $C_i$). We will need to find $k$ initial values (base cases, for small values of $n$) of $T$ in order to construct the $k$ equations.

The following example illustrates the approach applied to the basic Fibonacci function defined in (1.2), and coded in Listing 1.3. It can be rewritten as:

$T(n) = \begin{cases} 0 & \text{if } n=0, \\ 1 & \text{if } n=1, \\ T(n-1) + T(n-2) & \text{if } n>1, \end{cases}$ (3.35)

where we have included an extra base case for $n=0$ that will be useful shortly. The first step consists of writing each $T$ difference term on the left-hand side of the recursive identity:

$T(n) - T(n-1) - T(n-2) = 0$.

It is a homogeneous recurrence since there is a 0 on the right-hand side. We then form the characteristic polynomial:

$$x^2 - x - 1.$$

The roots of this quadratic function are:

$$r_1 = \frac{1 + \sqrt{5}}{2}, \quad \text{and} \quad r_2 = \frac{1 - \sqrt{5}}{2},$$

which are different. Therefore, we can express the recurrence nonrecursively as:

$$T(n) = C_1 r_1^n + C_2 r_2^n = C_1 \left( \frac{1 + \sqrt{5}}{2} \right)^n + C_2 \left( \frac{1 - \sqrt{5}}{2} \right)^n . \quad (3.36)$$

The last step consists of finding values for the constants $C_i$ by solving a system of linear equations. Each equation is formed by choosing a small value for $n$ corresponding to a base case, and plugging it in (3.36). The simplest equation is obtained for $n = 0$, which is the reason why we considered the base case $n = 0$ in (3.35). For the second equation we can use $n = 1$. This provides the following system of linear equations:

$$
\begin{cases} 
C_1 + C_2 = 0 = T(0) \\ 
\left( \frac{1+\sqrt{5}}{2} \right) C_1 + \left( \frac{1-\sqrt{5}}{2} \right) C_2 = 1 = T(1) 
\end{cases}
$$

The solutions are:

$$C_1 = \frac{1}{\sqrt{5}}, \quad \text{and} \quad C_2 = -\frac{1}{\sqrt{5}}.$$

Therefore, the Fibonacci function can be expressed as:

$$T(n) = F(n) = \frac{1}{\sqrt{5}} \left( \frac{1 + \sqrt{5}}{2} \right)^n - \frac{1}{\sqrt{5}} \left( \frac{1 - \sqrt{5}}{2} \right)^n \in \Theta \left( \frac{1 + \sqrt{5}}{2} \right)^n , \quad (3.37)$$

which is an exponential function. Observe that $r_1^n$ clearly dominates the growth of the function. On the one hand, $r_1 > r_2$. On the other hand, $|r_2| < 1$, which means that $r_2^n$ will approach 0 as $n$ approaches infinity. Finally, despite its complex appearance, the result is obviously an integer.

For the next example consider the mutually recursive functions defined in (1.17) and (1.18). They must be redefined exclusively in
