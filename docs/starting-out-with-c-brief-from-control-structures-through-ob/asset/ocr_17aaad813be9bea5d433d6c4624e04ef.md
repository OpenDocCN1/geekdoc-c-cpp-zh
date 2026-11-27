```
13 inputFile.open("numbers.txt"); // Open the file.
14
15 // Read the numbers from the file into the array.
16 // After this loop executes, the count variable will hold
17 // the number of values that were stored in the array.
18 while (count < ARRAY_SIZE && inputFile >> numbers[count])
19 count++;
20
21 // Close the file.
22 inputFile.close();
23
24 // Display the numbers read.
25 cout << "The numbers are: ";
26 for (int index = 0; index < count; index++)
27 cout << numbers[index] << " ";
28
29 cout << endl;
30 return 0;
31 }
```

# Program Output

```
The numbers are: 47 89 65 36 12 25 17 8 62 10 87 62
```

Look closer at the while loop that begins in line 18. It repeats as long as count is less than ARRAY_SIZE and the end of the file has not been encountered. The first part of the while loop’s test expression, count < ARRAY_SIZE, prevents the loop from writing outside the array boundaries. Recall from Chapter 4 that the && operator performs short-circuit evaluation, so the second part of the while loop’s test expression, inputFile >> values[count], will be executed only if count is less than ARRAY_SIZE.

# Comparing Arrays

We have already noted that you cannot simply assign one array to another array. You must assign each element of the first array to an element of the second array. In addition, you cannot use the == operator with the names of two arrays to determine whether the arrays are equal. For example, the following code appears to compare two arrays, but in reality does not.

```
int firstArray[] = { 5, 10, 15, 20, 25 };
int secondArray[] = { 5, 10, 15, 20, 25 };
if (firstArray == secondArray) // This is a mistake.
cout << "The arrays are the same.\n";
else
cout << "The arrays are not the same.\n";
```

When you use the == operator with array names, the operator compares the beginning memory addresses of the arrays, not the contents of the arrays. The two array names in this code will obviously have different memory addresses. Therefore, the result of the expression firstArray == secondArray is false and the code reports that the arrays are not the same.