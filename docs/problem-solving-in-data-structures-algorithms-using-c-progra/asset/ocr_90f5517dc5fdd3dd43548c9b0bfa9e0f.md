```
else
 second--;
}
 return 0;
}
```

Third approach: Hash-Table, using Hash-Table, we can keep track of the elements we have already seen and we can find the pair in just one scan.

+   1. For each element, insert the value in Hashtable. Let say current value is arr[index]
+   2. If the value - arr[index] is already in a Hashtable.
+   3. If value - arr[index] is in the Hashtable then we have the desired pair.
+   4. Else, proceed to the next entry in the array.

Hash-Table insert and find take constant time O(1) so the total Time Complexity of the algorithm is O(n) time. Space Complexity is also O(n).

# Example 5.19

```
int FindPair(int* arr, int size, int value)
{
 HashTable h;
 int i;
 for (i = 0; i < size; i++)
 {
 if (findValue(h, value - arr[i]))
 {
 printf("The pair is %d, %d", arr[i], value - arr[i]);
 return 1;
 }
 addValue(h, arr[i]);
 }
 return 0;
}
```

Forth approach: Counting. This approach is only possible if we know the