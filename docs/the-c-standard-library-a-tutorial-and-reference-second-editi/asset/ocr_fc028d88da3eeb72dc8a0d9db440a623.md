```
// change the first and fourth elements and print them again indirectly
va[0] = 11.11;
va[3] = 44.44;
printValarray(valarray<double>(va[idx]), 4);

// now select the second, third, sixth, and ninth elements
// and assign 99 to them
idx[0] = 1;
idx[1] = 2;
idx[2] = 5;
idx[3] = 8;
va[idx] = 99;

// print the whole valarray again
printValarray (va, 4);
}
```

The valarray idx is used to define the subset of the elements in valarray va. The program has the following output:

```
1.01 2.02 3.03 4.04
5.05 6.06 7.07 8.08
9.09 10.1 11.11 12.12
```

```
9.09 1.01 4.04 8.08
```

```
9.09 11.11 44.44 8.08
```

```
11.11 99 99 44.44
5.05 99 7.07 8.08
99 10.1 11.11 12.12
```