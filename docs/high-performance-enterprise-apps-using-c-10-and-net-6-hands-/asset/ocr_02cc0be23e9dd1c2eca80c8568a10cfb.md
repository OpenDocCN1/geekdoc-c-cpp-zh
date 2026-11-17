```
ArrayName1[1] = 1;
ArrayName1[2] = 1;
ArrayName1[3] = 2;
ArrayName1[4] = 3;
```

Declare and set array element values populated with the first 5 Fibonacci numbers

```
int[] ArrayName2 = new int[] { 0, 1, 1, 2, 3 };
```

Alternative syntax to set array element values with the first 10 Fibonacci numbers

```
int[] ArrayName3 = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55 };
```

The Fibonacci sequence in mathematics is when the next number is the sum of the previous two numbers.

> Jagged arrays, multi-dimensional arrays are beyond the scope of this book.

# Collections

Another way to manage a group of similar information is by making use of Collections. Arrays are usually the best option for creating and working with a fixed number of strongly typed objects. Collections are more flexible. Collections can grow and shrink dynamically as the needs of the application change. For the most common collections (such as the Hashtable class), we can assign a key to any object that was put into the collection so that we can quickly retrieve the object by using the key.

The following classes form part of the Collections namespace:

+   * ArrayList
+   * BitArray
+   * CaseInsensitiveComparer
+   * CaseInsensitiveHashCodeProvider
+   * CollectionBase
+   * Comparer
+   * DictionaryBase
+   * Hashtable