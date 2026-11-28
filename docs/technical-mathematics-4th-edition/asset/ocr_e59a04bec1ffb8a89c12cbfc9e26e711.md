# EXAMPLE 17.7

Use synthetic division to determine the quotient and remainder when $2x^6 - 11x^4 + 17x^2 - 20$ is divided by $x - 2$.

SOLUTION Since there are no $x^5$, $x^3$, or $x$ terms, we will replace them with 0 coefficients. The synthetic division looks like this:

```
[2]  2   0  -11   0   17   0  -20
       4   8   -6  -12   10   20
   ------------------------------
   2   4   -3   -6    5   10   0
   quotient             remainder
```

The quotient is $2x^5 + 4x^4 - 3x^3 - 6x^2 + 5x + 10$ and the remainder is 0. So, $x - 2$ is a factor of the polynomial $2x^6 - 11x^4 + 17x^2 - 20$. In fact, this means that $2x^6 - 11x^4 + 17x^2 - 20 = (x - 2)(2x^5 + 4x^4 - 3x^3 - 6x^2 + 5x + 10)$.

# EXAMPLE 17.8

Use synthetic division to determine if $3x - 2$ and $x - 1$ are factors of $18x^4 - 12x^3 - 45x^2 + 57x - 18$.

SOLUTION The remainder and factor theorems both refer to division by $x - a$. We are to check $3x - 2$. But $3x - 2 = 3(x - \frac{2}{3})$, and if $x - \frac{2}{3}$ divides the polynomial, then $3x - 2$ will also divide it. Our synthetic division follows:

```
[2/3]  18  -12  -45   57  -18
        12    0   -30   18
   ------------------------
   18    0   -45   27    0
```

Since the remainder is zero, $3x - 2$ is a factor of $18x^4 - 12x^3 - 45x^2 + 57x - 18$. We will now see if $x - 1$ is a factor. Instead of checking the original equation, we will use the result from the synthetic division.

When we divided $18x^4 - 12x^3 - 45x^2 + 57x - 18$ by $x - \frac{2}{3}$, we got $18 \quad 0 \quad -45 \quad 27$ in the third row. This told us that $18x^4 - 12x^3 - 45x^2 + 57x - 18 = (x - \frac{2}{3})(18x^3 - 45x + 27)$. The factor $18x^3 - 45x + 27$ is called a **depressed equation** of the original equation. If $x - 1$ is a factor of the depressed equation $18x^3 - 45x + 27$, it is a factor of the original equation. Thus we can use the third row from our earlier synthetic division as the first row when we check $x - 1$.

```
[2/3]  18  -12  -45   57  -18
        12    0   -30   18
   ------------------------
[1]    18    0   -45   27    0
        18   18   -27
   ------------------------
        18   18   -27    0
```

Thus, $x - 1$ is a factor of the depressed equation $18x^3 - 45x + 27$, so $x - 1$ is also a factor of $18x^4 - 12x^3 - 45x^2 + 57x - 18$.