![](bbox=[0.1, 0.1, 0.75, 0.64])

# FIGURE 18.4 A Binary Search of the Phone Book

If the value in that place is less, we look in the array from middle+1 to last. How do we know when the value isn't there? When first is greater than last, we know the item is not in the array. Let's express the algorithm in terms of our problem: searching for a word in an array of words.

```
BinarySearch (in string words[], aWord, first, last)
Return value: Boolean

IF first > last
    Return false
ELSE
    Set middle to (first + last) / 2
    IF words[middle] is equal to aWord
        Return true
```