O(1) so the total Time Complexity of the algorithm is O(n) time. Space Complexity for creating count array is also O(n).

Fifth approach: You are allowed to modify the given input array. Modify the given input array in such a way that in the next scan you can find the missing element.

When you scan through the array. When at index “index”, the value stored in the array will be arr[index] so add the number “n + 1” to arr[ arr[ index]]. Always read the value from the array using a reminder operator “%”. When you scan the array for the first time and modified all the values, then one single scan you can see if there is some value in the array which is smaller than “n+1” that index is the missing number.

In this approach, the array is scanned two times and the Time Complexity of this algorithm is O(n). Space Complexity is O(1).

Sixth approach: Summation formula to find the sum of n numbers from 1 to n. Subtract the values stored in the array and you will have your missing number.
The Time Complexity of this algorithm is O(n). Space Complexity is O(1).

Seventh approach: XOR approach to find the sum of n numbers from 1 to n. XOR the values stored in the array and you will have your missing number.
The Time Complexity of this algorithm is O(n). Space Complexity is O(1).

# Example 5.16

```
int findMissingNumber(int arr[], int size, int range)
{
    int i;
    int xorSum = 0;
    //get the XOR of all the numbers from 1 to range
    for (i = 1; i <= range; i++)
        xorSum ^= i;
```