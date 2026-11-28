# Program 9-7 (continued)

```
46 do
47 { swap = false;
48 for (unsigned count = 0; count < numbers.size()-1; count++)
49 {
50 if (numbers[count] > numbers[count + 1])
51 {
52 temp = numbers[count];
53 numbers[count] = numbers[count + 1];
54 numbers[count + 1] = temp;
55 swap = true;
56 }
57 } while (swap);
58 }
59 
60 /**********************************************************************
61 * displayVector *
62 * This function displays the contents of numbers, a *
63 * vector of integers. *
64 ************************************************************************/
65 void displayVector(vector<int> numbers)
66 {
67 for (unsigned count = 0; count < numbers.size(); count++)
68 cout << numbers[count] << " ";
69 cout << endl;
70 }
71 }
```

# Program Output With Example Input Shown in Bold

Please enter 6 integers separated by spaces.
**9 4 8 6 3 1**[Enter]
The unsorted values entered are:
9 4 8 6 3 1
The sorted values are:
1 3 4 6 8 9

Notice the similarities and differences between Program 9-7 and Program 9-4. The code in Program 9-7 that sorts vectors is almost identical to the code in Program 9-4 that sorts arrays. The differences lie in some details of initialization and argument passing.

First, notice that in Program 9-4 the array data is provided in an initialization list when the array is created, but in Program 9-7 the data to be stored in the vector is input by the user. This is done because vectors do not accept initialization lists. Second, notice that in Program 9-7 the vector is passed by reference to the sortVector function. This is necessary because, unlike arrays, vectors are passed by value unless the programmer uses a reference variable as a parameter. Finally, notice that in Program 9-7 we don't have to pass the size of the vector to the functions that work with it because the vector's size member function can tell us how many elements it holds. You may have noticed that the loop control variables in lines 48 and 68 of Program 9-7 are declared to be unsigned. This is because they are compared to the value returned by the size function, and it returns an unsigned value. Some compilers complain if an int variable is compared to an unsigned value.