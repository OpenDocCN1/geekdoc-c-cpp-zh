![](bbox=[0.5, 0.08, 0.68, 0.32])

FIGURE 7.1 The array myList has 10 elements of double type and int indices from 0 to 9.

Tip
If arrays have the same element type, they can be declared together, as follows:
elementType arrayName1[size1], arrayName2[size2], ...,
arrayNameN[sizeN];
The arrays are separated by commas. For example:
double list1[10], list2[25];

# 7.2.2 Accessing Array Elements

The array elements are accessed through the integer index. Array indices are 0-based; that is, they run from 0 to arraySize-1. The first element is assigned the index 0, the second element is assigned 1, and so on. In the example in Figure 7.1, myList holds 10 double values, and the indices are from 0 to 9.

Each element in the array is represented using the following syntax:
arrayName[index];

For example, myList[9] represents the last element in the array myList. Note that the size declarator is used to indicate the number of elements when declaring the array. An array index is used to access a specific element in an array.

Each element in the array, when accessed by its index, can be used in the same way as a regular variable. For example, the following code adds the values in myList[0] and myList[1] to myList[2].

```
myList[2] = myList[0] + myList[1];
```

The following code increments myList[0] by 1:

```
myList[0]++;
```

The following code invokes the max function to return the larger number between myList[1] and myList[2]:

```
cout << max(myList[1], myList[1]) << endl;
```