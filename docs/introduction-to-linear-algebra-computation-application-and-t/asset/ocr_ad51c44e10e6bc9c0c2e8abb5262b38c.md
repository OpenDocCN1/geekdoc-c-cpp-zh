of the vertices when we observe the system. Let \( s_i = \) the particle is at vertex \( i \) (for \( i = 1, 2, 3, 4 \)). Then

```
\(\begin{bmatrix} 0 & 1/2 & 1/2 & 1/3 \\ 1/3 & 0 & 0 & 1/3 \\ 1/3 & 0 & 0 & 1/3 \\ 1/3 & 1/2 & 1/2 & 0 \end{bmatrix}\)
```

and as we saw earlier \( P \) is regular, since \( P^2 \) has no zero entries. Then

```
\( I - P = \begin{bmatrix} 1 & -1/2 & -1/2 & -1/3 \\ -1/3 & 1 & 0 & -1/3 \\ -1/3 & 0 & 1 & -1/3 \\ -1/3 & -1/2 & -1/2 & 1 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 0 & -1 \\ 0 & 1 & 0 & -2/3 \\ 0 & 0 & 1 & -2/3 \\ 0 & 0 & 0 & 0 \end{bmatrix} \)
```

Hence, the solution set is

```
\(\left\{ \begin{bmatrix} d \\ (2/3)d \\ (2/3)d \\ d \end{bmatrix} : d \in \mathbb{R} \right\}\)
```

The unique probability vector solution has the property that \( d + (2/3)d + (2/3)d + d = 1 \) and so \( d = 3/10 \). Hence,

```
\( X_\infty = \begin{bmatrix} 3/10 \\ 1/5 \\ 1/5 \\ 3/10 \end{bmatrix} \)
```

Observe that vertices 1 and 4 should have the higher probabilities of 20%, since there are more connections to vertices 1 and 4 and thus more ways to get to them.

# EXERCISES

+   1. Emotional behavior is observed in a psychiatric patient and the following data is collected:

+   a. Given that the patient is happy one day there is a 30 % chance the patient will remain happy the next day and a 40 % chance the patient will become angry the next day.

+   b. Given that the patient is angry one day there is an 80 % chance the patient will become depressed the next day and a 10 % chance the patient will become happy the next day.