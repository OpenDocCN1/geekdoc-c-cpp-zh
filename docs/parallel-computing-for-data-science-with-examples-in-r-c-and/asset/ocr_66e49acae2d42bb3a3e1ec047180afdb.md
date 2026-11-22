# Step 3:

```
x_4 <- x_0 + x_4 (11.15)
x_5 <- x_1 + x_5 (11.16)
x_6 <- x_2 + x_6 (11.17)
x_7 <- x_3 + x_7 (11.18)
```

In Step 1, we look at elements that are 1 apart, then Step 2 considers the ones that are 2 apart, then 4 for Step 3.

Why does this work? Consider how the contents of x_7 evolve over time. Let a_i be the original x_i, i = 0,1,...,n-1. Then here is x_7 after the various steps:

| Step | contents |
|---|---|
| 1 | a_6 + a_7 |
| 2 | a_4 + a_5 + a_6 + a_7 |
| 3 | a_0 + a_1 + a_2 + a_3 + a_4 + a_5 + a_6 + a_7 |

So in the end x_7 will indeed contain what it should. Working through the case i = 2 shows that x_2 eventually contains a_0 + a_1 + a_2, again as it should. Moreover, “eventually” comes early in this case, at the end of Step 2; this will be an important issue below.

For general n, the routing is as follows. At Step i, each x_j is routed both to itself and to x_{j+2^{i-1}}, for j = 2^{i-1}.

There will be log_2 n steps if n is a power of 2; otherwise the number of steps is ⌈log_2 n⌉.

Note these important points:

+   The location x_i appears both as an input and an output in the assignment operations above. In our code implementation, we need to take care that the location is not written to before its value is read.

One way to do this is to set up an auxiliary array y_i. In odd-numbered steps, the y_i are written with the x_i as inputs, and vice versa for the even-numbered steps. This class of approaches in general—in which we maintain two data objects instead of one, alternating between them—are called red and black methods, inspired by a checkerboard, in which adjoining squares are of different colors. Here the x_i are “red” and the y_i are “black.”