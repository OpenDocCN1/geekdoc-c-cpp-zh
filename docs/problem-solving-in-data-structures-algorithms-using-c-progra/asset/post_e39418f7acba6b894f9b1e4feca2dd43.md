
```cpp
else if (arr[mid - 1] < arr[mid] && arr[mid] < arr[mid + 1]) // increasing
{
    start = mid + 1;
}
else if (arr[mid - 1] > arr[mid] && arr[mid] > arr[mid + 1]) // increasing
{
    end = mid - 1;
}
else
{
    break;
}
}
printf("error");
return 0;
}
```

```cpp
int BinarySearch(int arr[], int start, int end, int key, int isInc)
{
    int mid;
    if (end < start)
        return -1;
    mid = (start + end) / 2;
    if (key == arr[mid])
        return mid;
    if (isInc && key < arr[mid] ||
        !isInc && key > arr[mid])
    {
        return BinarySearch(arr, start, mid - 1, key, isInc);
    }
    else
    {
        return BinarySearch(arr, mid + 1, end, key, isInc);
    }
}
```

}

## Occurrence counts in sorted Array

Given a sorted array arr[] find the number of occurrences of a number.

First approach: Brute force, Traverse the array and in linear time we will get the occurrence count of the number. This is done using one loop.

The Time Complexity is O(n) and Space Complexity is O(1).

### Example 5.24

```cpp
int findKeyCount(int arr[], int size, int key)
{
    int i, count = 0;
    for (i = 0; i < size ; i++)
    {
        if (arr[i] == key)
            count++;
    }
    return count;
}
```

Second approach: Since we have sorted array, we should think about some binary search.

- 1. First, we should find the first occurrence of the key.
- 2. Then we should find the last occurrence of the key.
- 3. Take the difference of these two values and you will have the solution.

### Example 5.25

```cpp
int findKeyCount(int arr[], int size, int key)
{
    int firstIndex, lastIndex;
    firstIndex = findFirstIndex(arr, 0, size -1, key);
    lastIndex = findLastIndex(arr, 0, size - 1, key);
    return (lastIndex - firstIndex + 1);
}
```

}
int findFirstIndex(int arr[], int start, int end, int key)
{
    int mid;
    if (end < start)
        return -1;

    mid = (start + end) / 2;

    if (key == arr[mid] && (mid == start || arr[mid - 1] != key))
        return mid;
    if (key <= arr[mid])// <= is used to find the number in sorted array.
    {
        return findFirstIndex(arr, start, mid - 1, key);
    }
    else
    {
        return findFirstIndex(arr, mid + 1, end, key);
    }
}

int findLastIndex(int arr[], int start, int end, int key)
{
    int mid;
    if (end < start)
        return -1;

    mid = (start + end) / 2;

    if (key == arr[mid] && (mid == end || arr[mid + 1] != key))
        return mid;

    if (key < arr[mid])// <
    {
        return findLastIndex(arr, start, mid - 1, key);
    }
    else
    {
        return findLastIndex(arr, mid + 1, end, key);
    }
}
```

## Separate even and odd numbers in Array

Given an array of even and odd numbers, write a program to separate even numbers from the odd numbers.

First approach: allocate a separate array, then scan through the given array, and fill even numbers from the start and odd numbers from the end.

Second approach: Algorithm is as follows.

- 1. Initialize the two variable left and right. Variable left=0 and right= size-1.
- 2. Keep increasing the left index until the element at that index is even.
- 3. Keep decreasing the right index until the element at that index is odd.
- 4. Swap the number at left and right index.
- 5. Repeat steps 2 to 4 until left is less than right.

### Example 5.26

```cpp
void swap(int *first, int *second)
{
  int temp = *first;
  *first = *second;
  *second = temp;
}
```

```cpp
void separateEvenAndOdd(int arr[], int size)
{
  int left = 0, right = size - 1;

  while (left < right)
  {
    if (arr[left] % 2 == 0 )
    {
        left++;
    }
    else if(arr[right] % 2 == 1)
    {
        right--;
    }
    else
    {
        swap(&arr[left], &arr[right]);
        left++;
        right--;
    }
  }
}
```

## Stock purchase-sell problem

Given an array, whose nth element is the price of the stock on nth day. You are asked to buy once and sell once, on what date you will be buying and at what date you will be selling to get Max profit.

Or Given an array of numbers, you need to maximize the difference between two numbers, such that you can subtract the number, which appear before from the number that appear after it.

First approach: Brute force, for each element in array find if there is some other element whose difference is maximum. This is done using two for loop, first loop to select, buy date index and the second loop to find its selling date entry.

The Time Complexity is O(n^2) and Space Complexity is O(1)

Second approach: Another clever solution is to keep track of the smallest value seen so far from the start. At each point, we can find the difference and keep track of the maximum profit. This is a linear solution. The Time Complexity of the algorithm is **O(n)** time. Space Complexity for creating count array is also **O(1)**.

### Example 5.27

```c
void maxProfit(int stocks[], int size)
{
    int buy = 0, sell = 0;
    int curMin = 0;
    int currProfit=0;
    int maxProfit = 0;
    int i;

    for (i = 0; i < size; i++)
    {
        if (stocks[i] < stocks[curMin])
            curMin = i;

        currProfit = stocks[i] - stocks[curMin];

        if (currProfit > maxProfit)
        {
            buy = curMin;
            sell = i;
            maxProfit = currProfit;
        }
    }
    printf("\nPurchase day is- %d at price %d", buy, stocks[buy]);
    printf("\nSell day is- %d at price %d", sell, stocks[sell]);
}
```

## Find a median of an array

Given an array of numbers of size n, if all the elements of the array are sorted then find the element, which lie at the index n/2.

First approach: Sort the array and return the element in the middle.

Sorting algorithms take O(n.log n).
The Time Complexity of an algorithm is O(n.log n) and Space Complexity is O(1)

### Example 5.28

```cpp
int getMedian(int arr[], int size)
{
    sort(arr, size);
    return arr[size / 2];
}
```

Second approach: Use QuickSelect algorithm. This algorithm we will look into the next chapter. In QuickSort algorithm just skip the recursive call that we do not need.
The average Time Complexity of this algorithm will be O(n)

## Find median of two sorted arrays.

First approach: Keep track of the index of both the array, say the index are i and j. keep increasing the index of the array which ever have a smaller value. Use a counter to keep track of the elements that we have already traced.

The Time Complexity of an algorithm is O(n) and Space Complexity is O(1)

### Example 5.29

```cpp
int findMedian(int arrFirst[], int sizeFirst, int arrSecond[], int sizeSecond)
{
    //cealing function.
    int medianIndex = ((sizeFirst + sizeSecond) + (sizeFirst + sizeSecond) % 2) / 2;
    int i = 0, j = 0;
    int count = 0;
    while (count < medianIndex - 1)
    {
        if (i < sizeFirst - 1 && arrFirst[i] < arrSecond[j])
            i++;
        else
            j++;
        count++;
    }
    if (arrFirst[i] < arrSecond[j])
        return arrFirst[i];
    else
        return arrSecond[j];
}
```

## Find kth element of two sorted arrays.

### Find kth Smallest Element in the Union of Two Sorted Arrays

### Example 5.30

```cpp
#define ERROR -999
int min(int a, int b)
{
    return a > b ? b : a;
}
int find_kth(int first[], int second[], int sizeFirst, int sizeSecond, int k)
{
    if (sizeFirst + sizeSecond < k)
        return ERROR;

    if (sizeFirst == 0)
        return second[k - 1];

    if (sizeSecond == 0)
        return first[k - 1];

    if (k == 1)
        return min(first[0], second[0]);
/* Now divide and conquer */
int i = min(sizeFirst, k / 2);
int j = min(sizeSecond, k / 2);
if (first[i - 1] > second[j - 1])
    return find_kth(first, second + j, i, sizeSecond - j, k - j);
else
    return find_kth(first + i, second, sizeFirst - i, j, k - i);
}
```

## Search 01 Array

Given an array of 0's and 1's. All the 0's come before 1's. Write an algorithm to find the index of the first 1.

Or You are given an array which contains either 0 or 1, and they are in sorted order Ex. a[] = {1,1,1,1,0,0,0} How will you count no of 1's and 0's?

First approach: Binary Search, since the array is sorted using binary search to find the desired index.
The Time Complexity of an algorithm is O(log n) and Space Complexity is O(1)

### Example 5.31

```cpp
int BinarySearch01Wrapper(int arr[], int size)
{
    if (size == 1 && arr[0] == 1)
        return 0;

    return BinarySearch01(arr, 0, size - 1);
}
```

```cpp
int BinarySearch01(int arr[], int start, int end)
```
