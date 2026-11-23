
range of the input. If we know that, the elements in the array are in the range 0 to n-1. We can reserve an array of length n and when we see an element we can increase its count. In place of the Hashtable in the above approach, we will use this array and will find out the pair.

Counting approach just uses an array so insert and find take constant time O(1) so the total Time Complexity of the algorithm is O(n) time. Space Complexity for creating count array is also O(n).

## Find the Pair in two Arrays

Given two array X and Y. Find a pair of elements (Xi, Yi) such that Xi∈X and Yi∈Y where Xi+Yi=value.

### First approach: Exhaustive search or Brute force
Loop through element xi of X and see if you can find (value – xi) in Y. Two for loop.
The Time Complexity is O(n^2) and Space Complexity is O(1)

### Second approach: Sorting
Sort all the elements in the second array Y. For each element if X you can see if that element is there in Y by using binary search.

Sorting algorithms take O(m log m) and searching will take O(n log m) time.

The Time Complexity of an algorithm is O(n log m) or O(m log m) and Space Complexity is O(1)

### Third approach: Sorting
Steps are as follows:

- 1. Sort the elements of both X and Y in increasing order.
- 2. Take the sum of the smallest element of X and the largest element of Y.
- 3. If the sum is equal to value, we got our pair.
- 4. If the sum is smaller than value, take next element of X
- 5. If the sum is greater than value, take the previous element of Y

Sorting algorithms take O(n log n) + O(m log m) for sorting and searching will take O(n+m) time.
The Time Complexity of an algorithm is O(n log n) Space Complexity is O(1)

### Fourth approach: Hash-Table
Steps are as follows:

- 1. Scan through all the elements in the array Y and insert them into Hashtable.
- 2. Now scan through all the elements of array X, let us suppose the current element is xi see if you can find (value - xi) in the Hashtable.
- 3. If you find the value, you got your pair.
- 4. If not, then go to the next value in the array X.

Hash-Table insert and find take constant time O(1) so the total Time Complexity of the algorithm is O(n) time. Space Complexity is also O(n).

### Fifth approach: Counting
This approach is only possible if we know the range of the input. Same as Hashtable implementation just use a simple array in place of Hashtable and you are done.

Counting approach just uses an array so insert and find take constant time O(1) so the total Time Complexity of the algorithm is O(n) time. Space Complexity for creating count array is also O(n).

## Two elements whose sum is closest to zero

Given an Array of integers, both +ve and -ve. You need to find the two elements such that their sum is closest to zero.

### First approach: Exhaustive search or Brute force
For each element in array find the other element whose value when added will give minimum absolute value. This is done using two for loop, first loop to select the element and second loop to find the element that should be added to it so that the absolute of the sum will be minimum or close to zero.

The Time Complexity is O(n^2) and Space Complexity is O(1)

## Example 5.20

```c
void minAbsSumPair(int arr[], int size)
{
    int l, r, minSum, sum, minFirst, minSecond;
    /* Array should have at least two elements*/
    if(size < 2)
    {
        printf("Invalid Input");
        return;
    }
    /* Initialization of values */
    minFirst = 0;
    minSecond = 1;
    minSum = abs(arr[0] + arr[1]);
    for(l = 0; l < size - 1; l++)
    {
        for(r = l+1; r < size; r++)
        {
            sum = abs(arr[l] + arr[r]);
            if(sum < minSum)
            {
                minSum = sum;
                minFirst = l;
                minSecond = r;
            }
        }
    }
}
printf(" The two elements with minimum sum are %d & %d",
arr[minFirst], arr[minSecond]);
}
```

### Second approach: Sorting
Steps are as follows:

- 1. Sort all the elements in the array.
- 2. Take two variable firstIndex = 0 and secondIndex = size -1
- 3. Compute sum = arr[firstIndex]+arr[secondIndex]
- 4. If the sum is equal to the 0 then we have the solution
- 5. If the sum is less than the 0 then we will increase first
- 6. If the sum is greater than the 0 then we will decrease the second
- 7. We repeat the above process 3 to 6, till we get the desired pair or we get first>= second

## Example 5.21

```c
void minAbsSumPair(int arr[], int size)
{
    int l, r, minSum, sum, minFirst, minSecond;
    /* Array should have at least two elements*/
    if (size < 2)
    {
        printf("Invalid Input");
        return;
    }
    Sort(arr, size);
    /* Initialization of values */
    minFirst = 0;
    minSecond = size - 1;
    minSum = abs(arr[minFirst] + arr[minSecond]);
    for (l = 0, r = size - 1; l < r;)
    {
        sum = (arr[l] + arr[r]);
        if (abs(sum) < minSum)
        {
            minSum = abs(sum);
            minFirst = l;
            minSecond = r;
        }
        if (sum < 0)
            l++;
        else if (sum > 0)
            r++;
        else
            break;
    }
    printf(" The two elements with minimum sum are %d & %d",
    arr[minFirst], arr[minSecond]);
}
```

## Find maxima in a bitonic array

A bitonic array comprises of an increasing sequence of integers immediately followed by a decreasing sequence of integers. Since the elements are sorted in some order, we should go for algorithm similar to binary search. The steps are as follows:

- 1. Take two variable for storing start and end index. Variable start=0 and end=size-1
- 2. Find the middle element of the array.
- 3. See if the middle element is the maxima. If yes, return the middle element.
- 4. Alternatively, If the middle element in increasing part, then we need to look for in mid+1 and end.
- 5. Alternatively, if the middle element is in the decreasing part, then we need to look in the start and mid-1.
- 6. Repeat step 2 to 5 until we get the maxima.

## Example 5.22

```c
int SearchBitonicArrayMax(int arr[], int size)
{
    int start = 0, end = size - 1, mid;
    int maximaFound = 0;
    if (size < 3)
    {
        printf("error");
        return 0;
    }
    while (start <= end)
    {
        mid = (start + end) / 2;
        if (arr[mid - 1] < arr[mid] && arr[mid + 1] < arr[mid])
        //maxima
        {
            maximaFound = 1;
            break;
        }
        else if (arr[mid - 1] < arr[mid] && arr[mid] < arr[mid + 1])
        //increasing
        {
            start = mid + 1;
        }
        else if (arr[mid - 1] > arr[mid] && arr[mid] > arr[mid + 1])
        //decreasing
        {
            end = mid - 1;
        }
        else
        {
            break;
        }
    }
    if (maximaFound == 0)
    {
        printf("error");
        return 0;
    }
    return arr[mid];
}
```

## Search element in a bitonic array

A bitonic array comprises of an increasing sequence of integers immediately followed by a decreasing sequence of integers. To search an element in a bitonic array:

- 1. Find the index or maximum element in the array. By finding the end of increasing part of the array, using modified binary search.
- 2. Once we have the maximum element, search the given value in increasing part of the array using binary search.
- 3. If the value is not found in increasing part, search the same value in decreasing part of the array using binary search.

## Example 5.23

```c
int SearchBitonicArray(int arr[], int size, int key)
{
    int max = FindMaxBitonicArray(arr, size);
    int k = BinarySearch(arr, 0, max, key, true);
    if (k != -1)
        return k;
    else
        return BinarySearch(arr, max + 1, size - 1, key, false);
}

int FindMaxBitonicArray(int arr[], int size)
{
    int start = 0, end = size - 1, mid;
    if (size < 3)
    {
        printf("error");
        return 0;
    }
    while (start <= end)
    {
        mid = (start + end) / 2;
        if (arr[mid - 1] < arr[mid] && arr[mid + 1] < arr[mid]) // maxima
        {
            return mid;
        }
    }
}
```
