# FIGURE A.1 (continued)

```
int nn[5] = { 4, 8, 10, 16, 22};
planet_t *p;
int *np;

p = pl + 1;
np = nm + 1;
printf("sizeof (planet_t) = %d\n", sizeof (int) = %d\n",
       sizeof (planet_t), sizeof (int));
printf("pl = %d\n nm = %d\n, pl, nm);
printf("p = %d (pl + %d)\n", p, (int)p - (int)pl);
printf("np = %d (nm + %d)\n", np, (int)np - (int)nm);
printf("p - pl = %d\n", p - pl);
```

An example to illustrate the role of context in the evaluation of a pointer expression follows. In Fig. A.1, our example uses two arrays: pl, which is an array of planets, and nn, which is an array of integers. Figure A.2 shows the values of pointers p and np after they are assigned 1 more than pl and nm, respectively. In Fig. A.3, we see possible output produced when our example prints the contents of the four pointer variables as integers. We also see the effect of pointer subtraction on two pointers of the same type.

# FIGURE A.2
Memory Snapshot
at Completion of
Planet Arithmetic
Example

![](bbox=[0.3, 0.6, 0.85, 0.85])