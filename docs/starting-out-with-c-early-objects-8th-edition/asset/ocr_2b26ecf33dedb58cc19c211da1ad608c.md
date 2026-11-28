# 28. Write a function

```
void switchEnds(int *array, int size);
```

that is passed the address of the beginning of an array and the size of the array. The function swaps the values in the first and last entries of the array.

# Predict the Output

# 29. Given the variable initializations

```
int a[5] = {0, 10, 20, 30, 40};
int k = 3;
int *p = a + 1;
```

determine the output from each of the following statements:

+   A) cout << a[k];
+   B) cout << *(a + k);
+   C) cout << *a;
+   D) cout << a[*a];
+   E) cout << a[*a + 2];
+   F) cout << *p;
+   G) cout << p[0];
+   H) cout << p[1];

# Find the Error

# 30. Each of the following declarations and program segments has errors. Locate as many as you can.

+   A) int ptr*;
+   B) int x, *ptr;
+      &x = ptr;
+   C) int x, *ptr;
+      *ptr = &x;
+   D) int x, *ptr;
+      ptr = &x;
+      ptr = 100; // Store 100 in x
+      cout << x << endl;
+   E) int numbers[] = {10, 20, 30, 40, 50};
+      cout << "The third element in the array is ";
+      cout << *numbers + 3 << endl;
+   F) int values[20], *iptr;
+      iptr = values;
+      iptr *= 2;
+   G) double level;
+      int dPtr = &level;
+   H) int *iptr = &ivalue;
+      int ivalue;
+   I) void doubleVal(int val)
+      {
+         *val *= 2;
+      }