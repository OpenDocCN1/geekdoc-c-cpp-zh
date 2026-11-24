```
f(0) = 0
f(1) = 1
f(2) = f(1) + f(0) = 1 + 0 = 1
f(3) = f(2) + f(1) = 1 + 1 = 2
f(4) = f(3) + f(2) = 2 + 1 = 3
f(5) = f(4) + f(3) = 3 + 2 = 5
```

Therefore if the total no. of elements in the series is given, then the series can be computed. Alternatively, the program can generate a Fibonacci sequence whose highest element just exceeds a given number. It can be generated in either case. We will generate the first 20 elements of Fibonacci series. The algorithm is simple.

+   1. Step 1: f(0) = 0 , f(1)=1, int i = 2 , int array f (20)
+   2. Step 2: print f(0) and f(1)
+   3. Step 3: while ( i < 20)
+      {
+        f(i) = f(i-1) + f(i-2)
+        printf f(i)
+        i++;
+      }

This program will calculate 20 Fibonacci numbers. This is achieved by the while loop. It would also be better to facilitate changing the upper limit of the series, using symbolic constants. The printing can be done as soon as a sequence is found. The program for achieving this is given below:

```
/*Example A4x2 -Fibonacci numbers*/
#include <stdio.h>
#define SER 20
int main()
{
 int f[100];
 int i=2;
 f[0]=0; f[1]=1;/*f0 and f1 predefined*/
 printf("%d %d\n", f[0], f[1]);
 while(i < SER)
 {
   f[i]=f[i-1] + f(i-2);
   printf("%d %d\n", i, f[i]);
   i++;
 }
}
```

The program is easy to understand. Whenever you want to alter the upper limit of the Fibonacci numbers in the sequence, you can alter SER.