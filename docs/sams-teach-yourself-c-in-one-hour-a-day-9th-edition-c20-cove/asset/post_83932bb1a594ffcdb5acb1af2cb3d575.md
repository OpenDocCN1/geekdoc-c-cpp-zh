
element (positioned at index 0) as the starting point and then skips N elements by adding the offset computed as *N*sizeof(element) to reach the address containing the (N + 1)th element. The C++ compiler does not check if the index is within the defined bounds of the array. You can try fetching the element at index 1001 in an array of only 10 elements, but by doing so, you put the security and stability of your program at risk. The onus of ensuring that an array is not accessed beyond its bounds lies solely on the programmer.

### Caution

> Accessing an array beyond its bounds results in unpredictable behavior. In many cases, this causes the program to crash. Accessing arrays beyond their bounds should be avoided at all costs.

### Input

### Listing 4.1 Declaring an Array of Integers and Accessing Its Elements

```
0: #include <iostream>
1:
2: using namespace std;
3:
4: int main ()
5: {
6:   int myNumbers[5] = {34, 56, -21, 5002, 365};
7:
8:   cout << "First element at index 0: " << myNumbers [0] << endl;
9:   cout << "Second element at index 1: " << myNumbers [1] << endl;
10: cout << "Third element at index 2: " << myNumbers [2] << endl;
11: cout << "Fourth element at index 3: " << myNumbers [3] << endl;
12: cout << "Fifth element at index 4: " << myNumbers [4] << endl;
13:
14:   return 0;
15: }
```

### Output

First element at index 0: 34
Second element at index 1: 56
Third element at index 2: -21
Fourth element at index 3: 5002
Fifth element at index 4: 365

### Analysis

Line 6 declares an array of five integers with initial values specified for each of them. The subsequent lines simply display the integers using cout and using the array variable myNumbers with an appropriate index.

### Note

> To familiarize you with the concept of zero-based indexes used to access elements in arrays, we started numbering lines of code in Listing 4.1 and beyond with the first line being numbered as Line 0.

## Modifying Data Stored in an Array

In Listing 4.1, you did not enter user-defined data into the array. The syntax for assigning an integer to an element in that array is quite similar to the syntax for assigning an integer value to an integer variable.

For example, you assign the value 2016 to an integer like this:

```
int thisYear;
thisYear = 2016;
```

Assigning the value 2016 to the fourth element in an array looks like this:

```
myNumbers[3] = 2016; // Assign 2016 to the fourth element
```

### Input

### Listing 4.2 Assigning Values to Elements in an Array

```
0: #include <iostream>
1: using namespace std;
2: constexpr int Square(int number) { return number*number; }
3:
4: int main()
5: {
6:     const int ARRAY_LENGTH = 5;
7:
8:     // Array of 5 integers, initialized to 5 values
9:     int myNumbers[ARRAY_LENGTH] = {5, 10, 0, -101, 20};
10:
11:     // Using a constexpr for array of 5*5=25 integers
12:     int moreNumbers[Square(ARRAY_LENGTH)];
13: cout << "Enter index of the element to be changed: ";
14: int elementIndex = 0;
15: cin >> elementIndex;
16:
17: cout << "Enter new value: ";
18: int newValue = 0;
19: cin >> newValue;
20:
21: myNumbers[elementIndex] = newValue;
22: moreNumbers[elementIndex] = newValue;
23:
24: cout << "Element " << elementIndex << " in array myNumbers is: ";
25: cout << myNumbers[elementIndex] << endl;
26:
27: cout << "Element " << elementIndex << " in array moreNumbers is: ";
28: cout << moreNumbers[elementIndex] << endl;
29:
30: return 0;
31:
32: }
```

### Output

Enter index of the element to be changed: 3
Enter new value: 101
Element 3 in array myNumbers is: 101
Element 3 in array moreNumbers is: 101

### Analysis

The length of an array needs to be a constant integer. This can therefore also be specified in the constant `ARRAY_LENGTH`, used in Line 9, or the constant expression `Square()` used in Line 12. Thus, the array `myNumbers` is declared to be 5 elements in length, and the array `moreNumbers` is declared to be 25. Lines 14-20 ask the user to enter the index of the element in the array to be modified and the new value to be stored at that index. Lines 22 and 23 demonstrate how to modify a specific element in an array, given that index. Lines 26-29 demonstrate how to access elements in an array, given an index. Note that modifying the element at index 3 actually modifies the fourth element in the array, as indexes are zero-based entities. You have to get used to this.

### Note

Many novice C++ programmers assign the fifth value at index 5 in an array of five integers. This exceeds the bound of the array as the compiled code tries accessing the sixth element in the array, which is beyond the defined bounds of the array.

This kind of error is called a fence-post error. This error is so named because the number of posts needed to build a fence is always one more than the number of sections in the fence.

### Caution

Something fundamental is missing from Listing 4.2: It does not check whether the index entered by the user is within the bounds of the array. The program should actually verify whether elementIndex is within 0 and 4 for array myNumbers and within 0 and 24 for array moreNumbers and reject all other entries. This missing check allows the user to potentially assign access a value beyond the bounds of the array. Such an entry could potentially cause the application—and the system, in a worst-case scenario—to crash.

Performing such checks is explained in Lesson 6, “Controlling Program Flow.”

## Using Loops to Access Array Elements

When working with arrays and their elements in serial order, you should access them (in other words, iterate) using loops. See Lesson 6, and Listing 6.10 in particular, to quickly learn how elements in an array can be efficiently inserted or accessed using a for loop.

| DO | DON'T |
| :--- | :--- |
| DO remember that the first element in an array is accessed at index 0. | DON'T ever access the Nth element using index N in an array of N elements. Use index (N - 1). |
| DO always ensure that your arrays are used within their defined boundaries. | |

## Multidimensional Arrays

The arrays that we have seen thus far have been akin to books on a shelf. There can be more books on a longer shelf and fewer books on a shorter one. The length of the shelf is the only dimension defining the capacity of the shelf, and hence it is one-dimensional. Now, what if we were to use arrays to model an array of solar panels, as shown in Figure 4.3 Solar panels, unlike bookshelves, expand in two dimensions: in length and in breadth.

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_88_0.png)

Figure 4.3 Array of solar panels on a roof.

As you see in Figure 4.3, six solar panels are placed in a two-dimensional arrangement composed of two rows and three columns. From one perspective, you can see this arrangement as an array of three elements, each element itself being an array of three panels—in other words, an array of arrays. You can use C++ to model two-dimensional arrays, but you are not restricted to just two dimensions. Depending on your need and the nature of the application, you can model multidimensional arrays in memory, too.

### Declaring and Initializing Multidimensional Arrays

C++ enables you to declare multidimensional arrays by indicating the number of elements you want to reserve in each dimension. So, a two-dimensional array of integers representing the solar panels in Figure 4.3 is

```
int solarPanels[2][3];
```

Note that in Figure 4.3, each panel is assigned an ID ranging from 0 through 5 for the six panels in the solar array. If you were to initialize the integer array in the same order, it would look like the following:

```
int solarPanels[2][3] = {{0, 1, 2}, {3, 4, 5}};
```

As you see, the initialization syntax used is actually similar to one where we initialize two one-dimensional arrays. An array comprising three rows and three columns would look like this:

```
int threeRowsThreeColumns[3][3] = {{-501, 206, 2016}, {989, 101, 206}, {3
