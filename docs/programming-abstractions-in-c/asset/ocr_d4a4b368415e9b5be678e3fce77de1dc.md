# Exercises

+   1. Although it presumably made mathematics more difficult, the Romans wrote numbers using letters to stand for various multiples of 5 and 10. The characters used to encode Roman numerals have the following values:

| I | → | 1 |
| V | → | 5 |
| X | → | 10 |
| L | → | 50 |
| C | → | 100 |
| D | → | 500 |
| M | → | 1000 |

Design a lookup table that makes it possible to determine the value of each letter in a single array selection. Use this table to implement a function

```
int romanToDecimal(string str);
```

that translates a string containing a Roman numeral into its numeric form. To compute the value of a Roman numeral, you simply add the values corresponding to each letter, subject to one exception: If the value of a letter is less than the letter that follows it, that value should be subtracted from the total instead of added. For example, the Roman numeral string

MCMLXIX

corresponds to

1000 - 100 + 1000 + 50 + 10 - 1 + 10

or 1969. The C and the I are subtracted rather than added because each of those letters is followed by a letter with a larger value.

+   2. Modify the code in Figure 15-3 so that put always keeps the keys in sorted order in the array. Change the implementation of the private findKey method so that it uses binary search to find the key in the key in O(log N) time.

+   3. The implementations of the Map and HashMap abstractions in this chapter do not include the remove method, which deletes a key from the table. Extend the implementation of the array-based and hash-table maps so that they implement the remove method.

+   4. Extend the implementation of the hash table from Figures 15-7 and 15-8 so that the bucket array expands dynamically. Your implementation should keep track of the load factor for the hash table and perform a rehashing operation if the load factor exceeds the limit indicated by a constant defined as follows: