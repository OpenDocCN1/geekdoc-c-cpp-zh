```
// Accessing elements by index (constant time)

int thirdElement = numbersArray[2]; // Retrieves the third element (index 2)

...
```

Arrays are suitable for scenarios where random access to elements is frequent, and the size of the collection is known and fixed. They are efficient for iterating through elements and accessing them by index, but adding or removing elements requires resizing the array, which can be costly in terms of performance.

**2. Lists:** Lists are flexible data structures that can increase or decrease in size as elements are added to or removed from them. They provide more flexibility compared to arrays by automatically handling resizing operations. Lists are implemented as resizable arrays under the hood, offering efficient element access and insertion at the end of the list.

```
// Example 2: Using Lists for Performance and Flexibility

List<int> numbersList = new List<int>() { 1, 2, 3, 4, 5 };

// Adding elements to the end of the list (constant time)

numbersList.Add(6);
```