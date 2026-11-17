using a training dataset and the threshold measure is evaluated in comparison with a testing dataset. Finally, it gives the selected output responses depending on the threshold values.

# 4.3 Gradual Increase of Complexity

While we have considered a linear equation to represent three inputs, the complexity is severely increased by gradually increasing the arguments in the polynomials or partial functions. In COMB1, all possible variants of the model are considered. To demonstrate the concept of a gradual increase in complexity, let us consider three variables of a complete quadratic polynomial that has the form:

```
y = a_0 + a_1x_1 + a_2x_2 + a_3x_3 + a_4x_1^2 + a_5x_2^2 + a_6x_3^2 + a_7x_1x_2 + a_8x_1x_3 + a_9x_2x_3
```

In this case, there are 10 terms that include the constant term $a_0(m = 10)$. The scheme for the gradual increase of complexity in the partial functions is given as follows:

+   Step 1: All the models with single arguments are determined.

```
y_1 = a_0, y_2 = a_1x_1, y_3 = a_2x_2, ..., y_{10} = a_9x_2x_3
```

There are $C_{10}^1 = \frac{10!}{1!9!} = 10$ partial models.

+   Step 2: All the models with two arguments are determined.

```
y_{11} = a_0 + a_1x_1, y_{12} = a_0 + a_2x_2, ..., y_i = a_0 + a_9x_2x_3
y_j = a_1x_1 + a_2x_2, y_k = a_1x_1 + a_3x_3, ..., y_{45} = a_8x_1x_3 + a_9x_2x_3
```

There are $C_{10}^2 = \frac{10!}{2!8!} = \frac{10 \times 9 \times 8!}{2 \times 8!} = 45$ partial models.

The total number of all possible models constructed for $m$-arguments is:

```
M_1 = C_{10}^1 + C_{10}^2 + C_{10}^3 + C_{10}^4 + C_{10}^5 + C_{10}^6 + C_{10}^7 + C_{10}^8 + C_{10}^9 + C_{10}^{10}
= \sum_{s=1}^{m} C_m^s = 2^m - 1
```

Due to combinatorial restrictions, the number of $M_1$ increases with an increase in the number of parameters, m, for example, if m = 10, then $M_1 = 1,023$ and if m = 15, then $M_1 = 32,767$.

The performance of the algorithm in this chapter is as follows:

+   6 inputs, 2nd degree polynomial takes 15 minutes on 26 CPU.

+   7 inputs, 2nd degree polynomial takes 10 hours on 64 CPU.