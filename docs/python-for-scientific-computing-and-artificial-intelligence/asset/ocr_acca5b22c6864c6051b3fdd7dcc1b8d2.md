# 23. Sequences and Series: An arithmetic sequence, \(a_n = a + (n - 1)d\), has sum

\(S_n = \sum_{i=1}^n a_n = \frac{n}{2}(2a + (n-1)d),\)

and a geometric sequence \(g_n = ar^{n-1}\), has sum

\(S_n = \sum_{i=1}^n g_n = \frac{a(r^n - 1)}{r - 1}, r \neq 1.\)

Find:

+   (a) \(a_{20}\) and \(S_{20}\), when \(a = 3\) and \(d = 6\);
+   (b) \(g_{30}\) and \(S_{30}\), when \(a = 4\) and \(r = 2\).

```
# Arithmetic Series
def nthterm(a, d, n):
    term = a + (n - 1) * d
    return(term)
def sumofAP(a, d, n):
    sum, i = 0, 0
    while i < n:
        sum += a
        a = a + d
        i += 1      # i = i + 1.
    return sum
a, d, n = 3, 6, 20
print("The", n, "th", "term is", nthterm(a, d, n))
print("The sum of the", n, "terms is", sumofAP(a, d, n))
# Geometric Series, given a=4 and r=2.
print("'G(30) = ", 4 * 2**29)
print("'S(30) = ", 4 * (2**30 - 1) / (2 - 1))
```

# Solutions:

(a) \(a_{20} = 117, S_{20} = 1200\); (b) \(g_{30} = 2147483648, S_{30} = 4294967292.\)

# 24. Functions: Given that \(f(x) = 1 - x^2\), determine:

+   (a) \(f(2)\);
+   (b) \(f(f(f(x)))\).

```
from sympy import expand, Symbol
x = Symbol("x")
def f(x):
    return(1 - x**2)
```