# Program 8-4 (continued)

```
21 // Display them again.
22 
23 cout << "The sorted values are: \n";
24 showArray(values, 6);
25 
26 return 0;
27 }
28 
29 //****************************************************************
30 // Definition of function sortArray
31 // This function performs an ascending order bubble sort on
32 // array. size is the number of elements in the array.
33 //****************************************************************
34 
35 void sortArray(int array[], int size)
36 {
37 bool swap;
38 int temp;
39 
40 do
41 {
42 swap = false;
43 for (int count = 0; count < (size - 1); count++)
44 {
45 if (array[count] > array[count + 1])
46 {
47 temp = array[count];
48 array[count] = array[count + 1];
49 array[count + 1] = temp;
50 swap = true;
51 }
52 } while (swap);
53 }
54 
55 //****************************************************************
56 // Definition of function showArray.
57 // This function displays the contents of array. size is the
58 // number of elements.
59 //****************************************************************
60 
61 void showArray(const int array[], int size)
62 {
63 for (int count = 0; count < size; count++)
64 cout << array[count] << " ";
65 cout << endl;
66 }
```

# Program Output

The unsorted values are:
7 2 3 8 9 1
The sorted values are:
1 2 3 7 8 9