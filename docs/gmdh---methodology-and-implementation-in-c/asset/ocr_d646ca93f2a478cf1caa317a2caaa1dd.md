| nz | n1 | n1+1 | j1 | j2 | j3 |
|---|---|---|---|---|---|
| 4 | 8 | 9 | 2 | 2 | 3 |
| 5 | 10 | 11 | 3 | 4 | 5 |
| 6 | 12 | 13 | 1 | 3 | 4 |
| 7 | 14 | 15 | 5 | 2 | 5 |

jj1 = itr[nz] = itr[5] = 3; jj2 = itr[n1] = itr[10] = 4; jj3 = itr[n1 + 1] = itr[11] = 5; which means that we need to use the following pieces of information:

```
tree[1][3][1] = 1211.82
tree[1][3][2] = -20.4177
tree[1][3][3] = -3.52863
tree[1][3][4] = 0.084853
tree[1][3][5] = 0.00730125
tree[1][3][6] = 0.0285809
```

as well as the fourth and fifth columns of x values (see Table 2.2 where we use, for example, the values of 131 and 34.48 for the first row) so that we now have the estimated value of:

work[2] = 1211.82 - 20.4177 * 131 - 3.52863 * 34.48 + 0.084853 * 131^2 + 0.00730125 * 34.48^2 + 0.0285809 * 131 * 34.48 = 9.3732.

In the next iteration (level), jj1 = 1, jj2 = 3 and jj3 = 4; which means that we need to use the following pieces of information:

```
tree[1][1][1] = -0.551931
tree[1][1][2] = -14.9265
tree[1][1][3] = 0.13005
tree[1][1][4] = -0.904898
tree[1][1][5] = -0.00157262
tree[1][1][6] = 0.202222
```

as well as the third and fourth columns of x values (see Table 2.2 where we use, for example, the values of 1.5 and 131 for the first row) so that we