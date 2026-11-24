![](bbox=[0.265, 0.085, 0.735, 0.265])

Figure 5.7 | Actual disk movements in solution to the Tower of Hanoi problem with three disks
Binary tree of recursive calls to the move function is shown in Figure 5.8.

![](bbox=[0.105, 0.365, 0.895, 0.525])

Figure 5.8 | Tree of recursive calls to the function move
** Disk movements can be determined by taking in-order traversal of the tree. Disk movements are numbered.

# 5.3.1.1.7.3.3 n-ary Recursion

The most general form of recursion is n-ary recursion where n is not a constant but some parameter of function. n-ary recursive functions are used in generating permutations. The permutations of integers 1, 2 and 3 are as follows:

```
1 2 3
1 3 2
2 1 3
2 3 1
3 1 2
3 2 1
```

The code snippet listed in Program 5-26 uses n-ary recursion to print the permutations of integers 1, 2 and 3.