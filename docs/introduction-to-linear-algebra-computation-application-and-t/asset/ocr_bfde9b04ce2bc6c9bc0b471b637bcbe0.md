Rewriting this as a matrix equation yields

```
\begin{bmatrix} a_{11} & a_{12} \\ a_{12} & a_{22} \end{bmatrix} \begin{bmatrix} s \\ t \end{bmatrix} = \begin{bmatrix} -a_{13} \\ -a_{23} \end{bmatrix}
```

Notice that the coefficient matrix of this linear system is \(\hat{A}\). Since \(|\hat{A}| = \Delta_2 > 0\) this implies the system has a unique solution, say \((s^*, t^*)\). To classify this critical point we compute the second order partials \(\phi_{ss} = 2a_{11}\), \(\phi_{st} = 2a_{12}\) and \(\phi_{tt} = 2a_{22}\). Since \(\phi_{ss} = 2\Delta_1 > 0\) and \(\phi_{ss}\phi_{tt} - \phi_{st}^2 = 4\Delta_2 > 0\) this implies that \((s^*, t^*)\) is a global minimum for \(\phi\) (you cannot have a unique critical point which is local but not global). In other words, for all ordered pairs \((s, t)\) we have \(\phi(s, t) \ge \phi(s^*, t^*)\). We will now show that \(\phi(s^*, t^*) > 0\) from which we get our result, since

# **Claim:** \(\phi(s^*, t^*) > 0\)

To see this we return to the system for which \((s^*, t^*)\) was the unique solution. In other words

```
a_{11}s^* + a_{12}t^* + a_{13} = 0 \\ a_{12}s^* + a_{22}t^* + a_{23} = 0
```

Multiplying the top equation by \(s^*\) and the bottom equation by \(t^*\) yields

```
a_{11}(s^*)^2 + a_{12}s^*t^* + a_{13}s^* = 0 \\ a_{12}s^*t^* + a_{22}(t^*)^2 + a_{23}t^* = 0
```

Utilizing these last equations we compute and simplify

```
\phi(s^*, t^*) = a_{11}(s^*)^2 + a_{22}(t^*)^2 + 2a_{12}s^*t^* + 2a_{13}s^* + 2a_{23}t^* + a_{33} =
```

```
[(s^*)^2 + a_{12}s^*t^* + a_{13}s^*] + [a_{12}s^*t^* + a_{22}(t^*)^2 + a_{23}t^*] + [a_{13}s^* + a_{23}t^* + a_{33}] =
```

```
0 + 0 + a_{13}s^* + a_{23}t^* + a_{33} = a_{13}s^* + a_{23}t^* + a_{33}
```

Using Cramer's Rule we can compute directly the values of \(s^*\) and \(t^*\) as

```
s^* = \frac{\begin{vmatrix} -a_{13} & a_{12} \\ -a_{23} & a_{22} \end{vmatrix}}{\Delta_2} \quad \text{and} \quad t^* = \frac{\begin{vmatrix} a_{11} & -a_{13} \\ a_{21} & -a_{23} \end{vmatrix}}{\Delta_2}
```

Putting all that we derived so far together we have

```
\Delta_2 \phi(s^*, t^*) = a_{13}s^* \Delta_2 + a_{23}t^* \Delta_2 + a_{33}\Delta_2 =
```