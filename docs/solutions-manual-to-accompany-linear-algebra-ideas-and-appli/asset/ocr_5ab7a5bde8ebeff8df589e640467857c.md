the variables \(x_1, x_2, \dots, x_n\) may be written as follows:

```
\(a_{11}x_1 + a_{12}x_2 + \cdots + a_{1n}x_n = b_1\)
\(a_{21}x_1 + a_{22}x_2 + \cdots + a_{2n}x_n = b_2\)
\(\vdots\)
\(a_{m1}x_1 + a_{m2}x_2 + \cdots + a_{mn}x_n = b_m\) (1.8)
```

A solution to the system is a column vector that is a solution to each equation in the system. The set of all column vectors that solve the system is the **solution set** for the system.

In particular,

```
\(x + 2y + z = 1\)
\(3x + y + 4z = 0\)
\(2x + 2y + 3z = 2\) (1.9)
```

is a linear system in the variables \(x, y,\) and \(z\).

Finding all solutions to this system is not hard. We begin by subtracting three times the first equation from the second, producing

```
\(x + 2y + z = 1\)
\(-5y + z = -3\)
\(2x + 2y + 3z = 2\) (1.10)
```

Any \(x, y,\) and \(z\) that satisfy the original system also satisfy the system above.

Conversely, notice that we can transform the above system back into the original by adding three times the first equation onto the second equation. Thus, any variables that satisfy the second system must also satisfy the first. Hence, both systems have the same solution set. We say that these systems are equivalent.

**Definition 1.7** Two systems of linear equations in the same variables are **equivalent** if they have the same solution set.

To continue the solution process, we next subtract twice the first equation from the third, producing

```
\(x + 2y + z = 1\)
\(-5y + z = -3\)
\(-2y + z = 0\)
```

Note that we have eliminated all occurrences of \(x\) from the second and third equations. This system is equivalent with our second system for similar reasons that the second