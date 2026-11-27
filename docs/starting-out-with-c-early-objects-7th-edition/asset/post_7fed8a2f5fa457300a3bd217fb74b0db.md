
middle element. If the desired value isn't found there, the search is narrowed to the quarter of the array that resides before or after that element. This process continues until the value being searched for is either found or there are no more elements to test.

Here is the pseudocode for a function that performs a binary search on an array whose elements are stored in ascending order.

```
Set first to 0
Set last to the last subscript in the array
Set found to false
Set position to -1
while found is not true and first is less than or equal to last
    Set middle to the subscript halfway between first and last
    If array[middle] equals the desired value
        Set found to true
        Set position to middle
    Else if array[middle] is greater than the desired value
        Set last to middle - 1
    Else
        Set first to middle + 1
    End If
End While
Return position
End function
```

This algorithm uses three index variables: first, last, and middle. The first and last variables mark the boundaries of the portion of the array currently being searched. They are initialized with the subscripts of the array's first and last elements. The subscript of the element approximately halfway between first and last is calculated and stored in middle variable. If the element at middle is the desired value, then the division used to calculate middle will select the element immediately preceding the midpoint. If the element in the middle of the array does not contain the search value, the first or last variables are adjusted so that only the top or bottom half of the array is searched during the next iteration. This cuts the portion of the array being searched in half each time the loop fails to locate the search value.

The function binarySearch in the following example C++ code is used to perform a binary search on an integer array. The first parameter, array, which has size elements, is searched for an occurrence of the number stored in value. If the number is found, its array subscript is returned. Otherwise, -1 is returned indicating the value did not appear in the array.

```
int binarySearch(int array[], int size, int value)
{
    int first = 0, // First array element
        last = size - 1, // Last array element
        middle, // Midpoint of search
        position = -1; // Position of
    bool found = false; // Flag

    while (!found && first <= last)
    {
        middle = (first + last) / 2; // Calculate midpoint
        if (array[middle] == value) // If value is found at mid
        {
            found = true;
            position = middle;
        }
        else if (array[middle] > value) // If value is in lower half
            last = middle - 1;
        else // If value is in upper half
            first = middle + 1;
    }
    return position;
}
```

Program 9-2 is a complete program using the binarySearch function. It searches an array of employee ID numbers for a specific value.

Program 9-2

```
1 // This program performs a binary search on an integer
2 // array whose elements are in ascending order.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototype
7 int binarySearch(int [], int, int);
8
9 const int SIZE = 20;
10
11 int main()
12 {
13 // Create an array of ID numbers sorted in ascending order
14 int IDnums[SIZE] = {101, 142, 147, 189, 199, 207, 222,
15 234, 276, 289, 296, 310, 319, 320, 327,
16 417, 434, 452, 472, 491, 499, 500, 510,
17 511, 516, 521, 522, 530, 539, 540, 541,
18 542, 543, 544, 545, 546, 547, 548, 549};
19 int empID,
20     results;
21 // Hold the search results
22
23 // Get an employee ID to search for
24 cout << "Enter the employee ID you wish to search for: ";
25 cin >> empID;
26
27 // Search for the ID
28 results = binarySearch(IDnums, SIZE, empID);
29
30 // If binarySearch returned -1, the ID was not found
31 if (results == -1)
32 cout << "That number does not exist in the array.\n";
33 else
34 {
35 // Otherwise results contains the subscript of
36 // the specified employee ID in the array.
37 cout << "That ID is found at element " << results;
38 cout << " in the array.\n";
39 }
40 return 0;
41 }
```

/* This function performs a binary search on an integer array
 * with size elements whose values are stored in ascending
 * order. The array is searched for the number stored in
 * value. If the number is found, its array subscript
 * is returned. Otherwise, -1 is returned.
 */
int binarySearch(int array[], int size, int value)
{
    int first,             // First array element
        last,              // Last array element
        middle,            // Midpoint of search
        position = -1;     // Position of search value
    bool found = false; // Flag

    while (!found && first <= last)
    {
        middle = (first + last) / 2; // Calculate midpoint
        if (array[middle] == value)  // If value is found at mid
        {
            found = true;
            position = middle;
        }
        else if (array[middle] > value) // If value is in lower half
            last = middle - 1;
        else
            first = middle + 1;         // If value is in upper half
    }
    return position;
}
```

int first = 0,
    last = size - 1,
    middle,
    position = -1;
bool found = false;

while (!found && first <= last)
{
    middle = (first + last) / 2;
    if (array[middle] == value)
    {
        found = true;
        position = middle;
    }
    else if (array[middle] > value)
        last = middle - 1;
    else
        first = middle + 1;
}
return position;
}

**Program Output with Example Input Shown in Bold**
Enter the employee ID you wish to search for: 199(Enter)
ID 199 was found in element 4 of the array.

## The Efficiency of Binary Search

Obviously, the binary search is much more efficient than the linear search. Every time it makes a comparison and fails to find the desired item, it eliminates half of the remaining portion of the array that must be searched. For example, if the array has 10,000 elements and the first binary search fails to find the desired item on the first attempt, the number of elements that remains to be searched is 10,000. If the item is not found on the second attempt, the number of elements that remains to be searched is 5,000. This process continues until the binary search locates the desired value or determines that it is not in the array. With 20,000 elements in the array, this takes a maximum of 15 comparisons. (Compare this to the linear search, which would make an average of 10,000 comparisons.)

Powers of 2 are used to calculate the maximum number of comparisons the binary search will make on an array of any size. (A power of 2 is 2 raised to some integer exponent.) Simply find the smallest power of 2 that is greater than the number of elements in the array. That will tell you the maximum number of comparisons the binary search will make to find an element, or to determine that it is not present. For example, a maximum of 16 comparisons will be made to find an item in an array of 50,000 elements (2^16 = 65,536), and a maximum of 20 comparisons will be made to find an item in an array of 1,000,000 elements (2^20 = 1,048,576).

## 9.2 Searching an Array of Objects

CONCEPT: Linear and binary searches can also be used to search for a specific entry in an array of objects or structures.

In Programs 9-1 and 9-2 we searched for a particular value in an array of numbers. We can search as easily for a value in an array holding values of some other data type, such as double or string. We could even search an array of objects or structures. In this case, however, the search value would not be the entire object or structure we are looking for, but rather a value in a particular member variable of that object or structure. The number of comparisons made by the search is sometimes called the key field and the particular value being looked for is called the search key.

Assume we have a class named Inventory that
