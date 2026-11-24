```
{
    prime = 1
    d=sqrt(i)
    for = j = 3; j <=d && prime; j = j + 2
    {
        if ( i % j == 0 ) prime = 0.
    }
if prime ==1
    buf[k]=i
    k++
}
```

# Step 4: print contents of buf

The algorithm is explained below:

# Step 1: prime is initialized with a non- zero value i.e., 1; buf is an array which will store all prime numbers

# Step 2: Since 2 is prime, it is stored in buf.

# Step 3:

+   (a) i = 3 d=1 prime=1 k=1
+   The second for loop does not execute, since j is not <= d
+   3 is stored to buf[1]. K=k+1=2
+   (b) Since all even numbers are not prime 4 is not checked.
+   (c) i = 5 d=2 prime=1 k=2
+   The second for loop is not executed since the condition was not met.
+   5 is stored to buf[2] k=3
+   (d) i = 7 prime=1 d=2 k=3
+   The second for loop not executed
+   7 is stored to buf[3]. K=4
+   (e) i = 9 prime=1 d=3, j=3
+   i % j is zero since 9 % 3 = 0
+   Hence prime = 0
+   Therefore 9 will NOT be stored in buf.
+   (f) i = 11 prime=1 d=3 k=4
+   i = 11 j = 3 i % j is not zero
+   11 is stored in buf[4]
+   This goes on.
+   (g) i =125 d=11 prime=1 k=30
+   i % 5=0
+   prime=0