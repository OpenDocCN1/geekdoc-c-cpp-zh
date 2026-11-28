# EXAMPLE 20.13

Find the eighth term of the geometric sequence 4, 20, 100, ....

SOLUTION Since we know that this is a geometric sequence, the common ratio is

```
r = \frac{a_2}{a_1} = \frac{20}{4} = 5
```

and since $a_1 = 4$, then

```
a_8 = r^{8-1}a_1
= 5^7 \cdot 4
= 312,500
```

The eighth term is 312,500.

# EXAMPLE 20.14

If the 12th term is $\frac{-3}{2,048}$ and the first term is -3, what is the common ratio?

SOLUTION Here we let $n = 12$, and so

```
a_{12} = r^{11}a_1
\frac{-3}{2,048} = r^{11}(-3)
\frac{1}{2,048} = r^{11}
r = \sqrt[11]{\frac{1}{2,048}}
= \frac{1}{2}
```

The common ratio is $\frac{1}{2}$.

# EXAMPLE 20.15

In a geometric sequence, if the first term is -2, the last ($n$th) term is -1,062,882, and $r = 3$, how many terms are there?

SOLUTION

```
a_n = r^{n-1}a_1
-1,062,882 = 3^{n-1}(-2)
531,441 = 3^{n-1}
\ln 531,441 = (n-1) \ln 3
n-1 = \frac{\ln 531,441}{\ln 3}
= 12
n = 13
```

There are 13 terms in this sequence.