**Answer 86:** The problem is the use of matrix[1,2]. The comma operator in C++ merely returns the result of the second part. So the expression "1,2" tells C++ throw the first part (1) away and the value is 2. So matrix[1,2] is really matrix[2]. This is a pointer into an integer array, and C++ will treat it as a pointer for printing. That's why strange values get printed.

What the programmer really wanted is:

```
matrix[1][2]
```

**Answer 87:** The prefix version of ++ returns the number after incrementing.

Thus

```
++++i;
```

tells C++ increment i, returns the result, then increments the variable i again.

The postfix version of ++ (i++) returns a copy of the variable, then increments it.

So

```
++++i
```

+   1. Tells C++ to make a copy of i (call it tmp_1)
+   2. Increments i
+   3. Does the rest of the work on tmp_1
+   4. Makes a copy of tmp_1 (call it tmp_2)
+   5. Increments tmp_2
+   6. Returns tmp_1 as the value of the expression

Note
C++ won't let you get away with ++++ on integers. Only with some added class silliness can you get away with it.

**Avoidance 31:** Use ++ and -- singly.

**Answer 88:** The problem is the macro:

```
#define SQR(x) ((x) * (x))
```

when called with

```
SQR(++number)
```