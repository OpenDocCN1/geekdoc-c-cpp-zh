| BSPrb(A) | constant: 0, 1; | unary: (a...)a \in A; | binary: - + - . (+_p)_{p \in (0, 1)}: |
|---|---|---|---|
| x, y, z; | | | |
| x + y = y + x | | | A1 |
| (x + y) + z = x + (y + z) | | | A2 |
| a.x + a.x = a.x | | | AA3 |
| 1 + 1 = 1 | | | AE3 |
| x + 0 = x | | | A6 |
| x +_p y = y +_{1-p} x | | | PRB1 |
| x +_p (y +_r z) = (x +_{p/(p+r-pr)} y) +_{p+r-pr} z | | | PRB2 |
| x +_p x = x | | | PRB3 |
| (x +_p y) + z = (x + z) +_p (y + z) | | | PRB4 |

# Table 11.3. The process theory BSPrb(A).

choice, is obvious as the outcome of the experiment is x in every case, and PRB4 serves to distribute alternative composition over probabilistic choice. Finally, consider the associativity law PRB2, which requires some explanation. In x +_p (y +_r z), the probability of x is p, the probability of y is (1 - p)r and the probability of z is (1 - p)(1 - r). Taking the complement of the last probability gives p + r - pr, which explains the second number on the right-hand side of PRB2. Of this last probability p + r - pr, x should get a fraction equal to p and y the rest, which is obtained by the choice for the first probability in the right-hand side of PRB2, because p = (p / (p + r - pr))(p + r - pr).

# Example 11.2.1 (Probabilistic choice) Using Axiom PRB4 of BSPrb(A), the following derivation can be made:

```
BSPrb(A)|
= (1 + 1/2 0) + (1 + 1/2 0)
= (1 + (1 + 1/2 0)) + 1/2 0 + (1 + 1/2 0)
= ((1 + 1) + 1/2 (1 + 0)) + 1/2 (1 + 1/2 0)
= (1 + 1/2 1) + 1/2 (1 + 1/2 0)
= 1 + 1/2 (1 + 1/2 0)
= 1 + 1/2 3 0
= 1 + 1/3 4 0
```

This example shows that idempotency of alternative composition does not hold for processes with probabilistic choice as the main operator.