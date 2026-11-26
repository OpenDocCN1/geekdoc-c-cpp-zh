```
1 x = malloc(n * sizeof(int));
2 /* access memory referenced by x */
3 free(x);
4
5 y = malloc(n * sizeof(int));
6 /* access memory referenced by y */
7 free(x);
```