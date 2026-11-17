# Algorithm 10.3: Encoding a fraction as a string.

```
Input: a pair of integers z and n corresponding to the fraction z/n
Output: a string over {1, x}
a_1 <- 0;
b_1 <- 1;
a_2 <- 1;
b_2 <- 1;
s <- \lambda;
while z/n != a_1+b_1/a_2+b_2 do
  if z/n > a_1+b_1/a_2+b_2 then
    a_1 <- a_1 + a_2;
    b_1 <- b_1 + b_2;
    s <- s . 1
  else
    a_2 <- a_1 + a_2;
    b_2 <- b_1 + b_2;
    s <- s . x
  end
end
return s
```

requirement on the number of examples needed for the identification to take place. This does not mean that a polynomial number of examples may be sufficient. We will refer to this definition as *weak* polynomial identification:

# Definition 10.5.2 (Weak polynomial identification in the limit with probability one)

A class of probabilistic grammars G is weakly polynomially identifiable in the limit with probability one if_def there is an algorithm A and a polynomial p for which, for any grammar G in G:

+   1 A identifies G in the limit with probability one,
+   2 A works in time polynomial with the size of the learning data obtained through sampling.

Notice that the quantity of sampling required to learn is not made precise in the above definition. This leads to a serious flaw:

**Theorem 10.5.2** Let G be a recursively enumerable class of grammars for which the distance L_\infty is computable (i.e. we can compute L_\infty(S, G) for any sample S). G is weakly polynomially identifiable in the limit with probability one.