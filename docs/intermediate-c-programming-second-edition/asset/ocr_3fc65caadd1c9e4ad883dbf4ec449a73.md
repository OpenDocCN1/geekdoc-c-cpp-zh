```
10 }
11 int main(int argc, char * argv[])
12 {
13 int n;
14
15 if (argc < 2)
16 {
17 printf("need one positive integer.\n");
18 return EXIT_FAILURE;
19 }
20 n = (int) strtol(argv[1], NULL, 10);
21 if (n <= 0)
22 {
23 printf("need one positive integer.\n");
24 return EXIT_FAILURE;
25 }
26 printf("%f(%d) = %d.\n", n, f(n));
27 return EXIT_SUCCESS;
28 }
```

A more interesting program prints the solution—the sequence of disk moves that solves the problem. To do this, we create a function called move that takes four arguments:

+   1. The disks to move. The disks are represented by positive integers, where 1 is the smallest disk and 2 is the second smallest disk, etc.
+   2. The source pole.
+   3. The destination pole.
+   4. The additional pole.

This program follows the procedure in Section 13.3: Move the top n - 1 disks to the additional pole (i.e., C), then move the nth disk from A to B, and then move the top n - 1 disk from C to B.

```
1 // CH14:hanoi2.c
2 // print the steps moving n disks
3 #include <stdio.h>
4 #include <stdlib.h>
5 void move(int disk, char src, char dest, char additional)
6 {
7 /* Base case */
8 if (disk == 1)
9 {
10 printf("move disk 1 from %c to %c\n", src, dest);
11 return;
12 }
13 /* Recursive case */
14 move(disk - 1, src, additional, dest);
15 printf("move disk %d from %c to %c\n", disk, src, dest);
16 move(disk - 1, additional, dest, src);
17 }
18 int main(int argc, char * argv[])
```