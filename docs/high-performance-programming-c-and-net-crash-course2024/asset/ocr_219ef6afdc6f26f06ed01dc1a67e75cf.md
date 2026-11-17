Iterating through and printing all elements of an array has a linear time complexity because the time taken is directly proportional to the size of the array.

# - O(n^2) Quadratic Time Complexity:

```
```csharp
// Example 3: Quadratic Time Complexity (Nested Loops)
public void PrintAllPairs(int[] array)
{
    for (int i = 0; i < array.Length; i++)
    {
        for (int j = 0; j < array.Length; j++)
        {
            Console.WriteLine($"{array[i]}, {array[j]}"); // Nested loops result in quadratic time
        }
    }
}
```
```