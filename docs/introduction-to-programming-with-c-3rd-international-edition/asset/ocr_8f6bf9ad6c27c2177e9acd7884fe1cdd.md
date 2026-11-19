# 7.2.4 Processing Arrays

When processing array elements, you will often use a **for** loop—for the following reasons:

+   - All of the elements in an array are of the same type. They are evenly processed in the same way using a loop.
+   - Since the size of the array is known, it is natural to use a **for** loop.

Assume the array is declared as follows:

```
const int ARRAY_SIZE = 10;
double myList[ARRAY_SIZE];
```

Here are 10 examples of processing arrays:

+   1. **Initializing arrays with input values:** The following loop initializes the array `myList` with user input values:
+   ```cpp
+   cout << "Enter " << ARRAY_SIZE << " values: ";
+   for (int i = 0; i < ARRAY_SIZE; i++)
+       cin >> myList[i];
+   ```

+   2. **Initializing arrays with random values:** The following loop initializes the array `myList` with random values between 0 and 99:
+   ```cpp
+   for (int i = 0; i < ARRAY_SIZE; i++)
+   {
+       myList[i] = rand() % 100;
+   }
+   ```

+   3. **Printing arrays:** To print an array, you must print each element in it, using a loop like the following:
+   ```cpp
+   for (int i = 0; i < ARRAY_SIZE; i++)
+       cout << myList[i] << " ";
+   ```

+   4. **Copying arrays:** Suppose you have two arrays, `list` and `myList`. Can you copy `myList` to `list` using a syntax like the following?
+   ```cpp
+   list = myList;
+   ```
+   This is not allowed in C++. You must copy individual elements from one array to the other as follows:
+   ```cpp
+   for (int i = 0; i < ARRAY_SIZE; i++)
+   {
+       list[i] = myList[i];
+   }
+   ```

+   5. **Summing all elements:** Use a variable named `total` to store the sum. Initially, `total` is 0. Add each element in the array to `total` using a loop like this:
+   ```cpp
+   double total = 0;
+   for (int i = 0; i < ARRAY_SIZE; i++)
+   {
+       total += myList[i];
+   }
+   ```

+   6. **Finding the largest element:** Use a variable named `max` to store the largest element. Initially, `max` is `myList[0]`. To find the largest element in the array `myList`, compare each element in it with `max`, and then update `max` if the element is greater than `max`.