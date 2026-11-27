The arrPtr array will initially be set up to point to the elements of the donations array in their natural order. In other words, arrPtr[0] will point to donations[0], arrPtr[1] will point to donations[1], and so forth. In that arrangement, the following statement would cause the contents of donations[5] to be displayed:

```
cout << *(arrPtr[5]) << endl;
```

After the arrPtr array is sorted, however, arrPtr[0] will point to the smallest element of donations, arrPtr[1] will point to the next-to-smallest element of donations, and so forth. This is illustrated in Figure 9-13.

# Figure 9-13

![](bbox=[0.35, 0.3, 0.65, 0.49])

This technique gives us access to the elements of the donations array in a sorted order without actually disturbing the contents of the donations array itself.

# Modules

The program will consist of the functions listed in Table 9-2.

# Table 9-2

| Function | Description |
| :--- | :--- |
| main | The program's main function. It calls the program's other functions. |
| arrSelectSort | Performs an ascending order selection sort on its parameter, arr, which is an array of pointers. Each element of arr points to an element of a second array. After the sort, arr will point to the elements of the second array in ascending order. |
| showArray | Displays the contents of its parameter, arr, which is an array of integers. This function is used to display the donations in their original order. |
| showArrPtr | Accepts an array of pointers to integers as an argument. Displays the contents of what each element of the array points to. This function is used to display the contents of the donations array in sorted order. |

# Function main

In addition to containing the variable definitions, function main sets up the arrPtr array to point to the elements of the donations array. Then the function arrSelectSort is