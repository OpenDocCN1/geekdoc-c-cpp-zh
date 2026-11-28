
- 14. Name two different uses for the C++ operator *.

- 15. Which arithmetic operations can be applied to pointers?

- 16. Assuming that ptr is a pointer to an int, what happens when you add 4 to it?

- 17. Look at the following array definition.

```cpp
int numbers[] = {2, 4, 6, 8, 10};
```

What will the following statement display?

```cpp
cout << *(numbers + 3) << endl;
```

- 18. What is the purpose of the new operator?

- 19. What happens when a program uses the new operator to allocate a block of memory, but the amount of requested memory isn't available? How do programs written with older compilers handle this?

- 20. Under what circumstances can you successfully return a pointer from a function?

- 21. What is the purpose of the delete operator?

- 22. What is the difference between a pointer to a constant and a constant pointer?

- 23. Show C++ code for defining a variable ptr that is a pointer to a constant int.

- 24. Show C++ code for defining a variable ptr that is a constant pointer to int.

## C++ Language Elements

- 25. Consider the function

```cpp
void change(int *p)
{
    *p = 20;
}
```

Show how to call the change function so that it sets the integer variable `int i;` to 20.

- 26. Consider the function

```cpp
void modify(int &x)
{
    x = 10;
}
```

Show how to call the modify function so that it sets the integer `int i;` to 10.

## Algorithm Workbench

- 27. Write a function whose prototype is

```cpp
void exchange(int *p, int *q);
```

that takes two pointers to integer variables and exchanges the values in those variables.

- 28. Write a function

```cpp
void switchEnds(int *array, int size);
```

that is passed the address of the beginning of an array and the size of the array. The function swaps the values in the first and last entries of the array.

## Predict the Output

- 29. Given the variable initializations

```cpp
int a[5] = {0, 10, 20, 30, 40};
int k = 3;
int *p = a + 1;
```

determine the output from each of the following statements:

- A) `cout << a[k];`
- B) `cout << *(a + k);`
- C) `cout << *a;`
- D) `cout << a[*a];`
- E) `cout << a[*a + 2];`
- F) `cout << *p;`
- G) `cout << *p[0];`
- H) `cout << *(p[1]);`

## Find the Error

- 30. Each of the following declarations and program segments has errors. Locate as many as you can.

- A) `int ptr*;`

- B) 
```cpp
int x, *ptr;
&x = ptr;
```

- C) 
```cpp
int x, *ptr;
*ptr = &x;
```

- D) 
```cpp
int x, *ptr;
ptr = &x;
ptr = 100; // Store 100 in x
cout << x << endl;
```

- E) 
```cpp
int numbers[] = {10, 20, 30, 40, 50};
cout << "The third element in the array is ";
cout << numbers + 3 << endl;
```

- F) 
```cpp
int values[20], *iptr;
iptr = values;
iptr *= 2;
```

- G) 
```cpp
double level;
int dPtr = &level;
```

- H) 
```cpp
int *iptr = &ivalue;
int ivalue;
```

- I) 
```cpp
void doubleVal(int val)
{
   *val *= 2;
}
```

- J) 
```cpp
int *ptr;
ptr = new int;
```

- K) 
```cpp
int *pnt;
pnt = new int;
*pnt = 100;
```

- L) 
```cpp
int *pint;
pint = new int[100]; // Allocate memory
.
//.
Process the array
.
//.
delete[] pint;// Free memory
```

- M) 
```cpp
int *getNum()
{
int wholeNum;
cout << "Enter a number: ";
cin >> wholeNum;
return &wholeNum;
}
```

## Soft Skills

- 31. Suppose that you are a manager of a programming team. To facilitate project development and maintenance, you have decided to establish some programming and coding guidelines. Make a list of pointer-related programming guidelines you think will improve program readability and decrease pointer-related bugs.

## Programming Challenges

- 1. Test Scores #1

Write a program that dynamically allocates an array large enough to hold a user-defined number of test scores. Once all the scores are entered, the array should be passed to a function that sorts them in ascending order. Another function should be called that calculates the average score. The program should display the sorted list of scores and averages with appropriate headings. Use pointer notation rather than array notation whenever possible.

*Input Validation: Do not accept negative numbers for test scores.*

- 2. Test Scores #2

Modify the program of Programming Challenge 1 to allow the user to enter name-score pairs. For each student taking a test, the user types a string representing the name of the student, followed by an integer representing the student's score. Modify both the sorting and average-calculating functions so they take arrays of structures, with each structure containing the name and score of a single student. In traversing the arrays, use pointers rather than array indices.

- 3. Money Money Money #1

Modify Program 10-19 (the *United Cause* case study program) so it can be used with any set of donations. The program should dynamically allocate the `donations` array and ask the user to input its values.

- 4. Money Money Money #2

Modify Program 10-19 (the *United Cause* case study program) so the `arrPtr` array is sorted in descending order instead of ascending order.

- 5. Pie a la Mode

In statistics the mode of a set of values is the value that occurs most often. Write a program that determines how many pieces of pie most people eat in a year. Set up an integer array that can hold responses from 30 people. For each person, enter the number of pieces they say they eat in a year. Then write a function that finds the mode of these 30 values. This will be the number of pie slices eaten by the most people. The function that finds and returns the mode should accept two arguments, an array of integers, and a value indicating how many elements are in the array.

- 6. Median Function

In statistics the median of a set of values is the value that lies in the middle when the values are arranged in sorted order. If the set has an even number of values, then the median is taken to be the average of the two middle values. Write a function that determines the median of a sorted array. The function should take an array of numbers and an integer indicating the size of the array and return the median of the values in the array. You may assume the array is already sorted. Use pointer notation whenever possible.

- 7. Movie Statistics

Write a program that can be used to gather statistical data about the number of movies college students see in a month. The program should ask the user how many students were surveyed and dynamically allocate an array of that size. The program should then allow the user to enter the number of movies each student has seen. The program should then calculate the average, median, and mode of the values entered.

- 8. Days in Current Month

Write a program that can determine the number of days in a month for a specified month and year. The program should allow a user to enter two integers representing a month and a year, and it should determine how many days are in the specified month. The integers 1 through 12 will be used to identify the months of January through December. The user indicates the end of input by entering 0 for the month and year. At that point, the program prints the number of days in the current month and terminates.

Use the following criteria to identify leap years:

- 1. A year Y is divisible by 100. Then Y is a leap year if and only if it is divisible by 400. For example, 2000 is a leap year but 2100 is not.

- 2. A year Y is not divisible by 100. Then Y is a leap year if and only if it is divisible by 4. For example, 2008 is a leap year but 2009 is not.

Here is sample run of the program:

```
Enter month and year: 2 2008[Enter]
29 days
Enter month and year: 0 0[Enter]
The current month, September 2009, has 30 days.
```

- 9. Age

Write a program that asks for the user's name and year of birth, greets the user by name, and declares the user's age in years. Users are assumed to be born between the years 1800 and 2099, and should enter the year of birth in one of the three formats 18XX, 19XX, or 20XX. A typical output should be “Hello Caroline, you are 23 years old.”
