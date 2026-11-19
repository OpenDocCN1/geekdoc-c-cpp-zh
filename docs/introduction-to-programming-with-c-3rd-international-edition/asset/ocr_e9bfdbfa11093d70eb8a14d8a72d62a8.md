```
base case 13 return mid;
recursive call 14 else
15 return binarySearch(list, key, mid + 1, high);
16 }
17 }
binarySearch function 18 int binarySearch(const int list[], int key, int size)
19 {
20 int low = 0;
21 int high = size - 1;
call helper function 22 return binarySearch(list, key, low, high);
23 }
24 }
25 int main()
26 {
27 int list[] = { 2, 4, 7, 10, 11, 45, 50, 59, 60, 66, 69, 70, 79};
28 int i = binarySearch(list, 2, 13); // Returns 0
29 int j = binarySearch(list, 11, 13); // Returns 4
30 int k = binarySearch(list, 12, 13); // Returns -6
31
32 cout << "binarySearch(list, 2, 13) returns " << i << endl;
33 cout << "binarySearch(list, 11, 13) returns " << j << endl;
34 cout << "binarySearch(list, 12, 13) returns " << k << endl;
35
36 return 0;
37 }
```

```
binarySearch(list, 2, 13) returns 0
binarySearch(list, 11, 13) returns 4
binarySearch(list, 12, 13) returns -6
```

The binarySearch function in line 18 finds a key in the whole list. The helper binarySearch function in line 4 finds a key in the list with index from low to high.

The binarySearch function in line 18 passes the initial array with low = 0 and high = size - 1 to the helper binarySearch function. The helper function is invoked recursively to find the key in an ever-shrinking subarray.

+   17.10 Show the call stack for isPalindrome("abcba") using the functions defined in Listings 17.3 and 17.4, respectively.
+   17.11 Show the call stack for selectionSort("abcba") using the function defined in Listing 17.5.
+   17.12 What is a recursive helper function?

# 17.6 Towers of Hanoi

The classic Towers of Hanoi problem can be solved easily using recursion, but it is difficult to solve otherwise.

The Towers of Hanoi problem is a classic recursion example. It can be solved easily using recursion but is difficult to solve otherwise. The problem involves moving a specified number of disks of distinct sizes from one tower to another while observing the following rules:

+   - There are n disks labeled 1, 2, 3, ..., n, and three towers labeled A, B, and C.
+   - No disk can be on top of a smaller disk at any time.