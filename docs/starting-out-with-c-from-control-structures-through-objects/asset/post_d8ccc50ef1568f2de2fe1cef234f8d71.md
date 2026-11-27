
## Program Output

```
5 10 15 20 25 30 35 40
```

In Program 7-14, the function showValues is called in the following statement which appears in line 12:

```
showValues(numbers, ARRAY_SIZE);
```

The first argument is the name of the array. Remember, in C++ the name of an array without brackets and a subscript is actually the beginning address of the array. In this function call, the address of the numbers array is being passed as the first argument to the function. The second argument is the size of the array.

In the showValues function, the beginning address of the numbers array is copied into the nums parameter variable. The nums variable is then used to reference the numbers array. Figure 7-14 illustrates the relationship between the numbers array and the nums parameter variable. When the contents of nums[0] is displayed, it is actually the contents of numbers[0] that appears on the screen.

## Figure 7-14

![](img/cb50af9c16179642c9b2f83307a76847_434_0.png)

> NOTE: Although nums is not a reference variable, it works like one.

The nums parameter variable in the showValues function can accept the address of any integer array and can be used to reference that array. So, we can use the showValues function to display the contents of any integer array by passing the name of the array and its size as arguments. Program 7-15 uses the function to display the contents of two different arrays.

## Program 7-15

```
// This program demonstrates the showValues function being
// used to display the contents of two arrays.
#include <iostream>
using namespace std;
```

## Program 7-15 (continued)

```
6 void showValues(int [], int); // Function prototype

7
8 int main()
9 {
10    const int SIZE1 = 8; // Size of set1 array
11    const int SIZE2 = 5; // Size of set2 array
12    int set1[SIZE1] = {5, 10, 15, 20, 25, 30, 35, 40};
13    int set2[SIZE2] = {2, 4, 6, 8, 10};
14
15    // Pass set1 to showValues.
16    showValues(set1, SIZE1);
17
18    // Pass set2 to showValues.
19    showValues(set2, SIZE2);
20    return 0;
21 }
22
23 //**************************************************************
24 // Definition of function showValues. *
25 // This function accepts an array of integers and *
26 // the array's size as its arguments. The contents *
27 // of the array are displayed. *
28 //**************************************************************
29
30 void showValues(int nums[], int size)
31 {
32    for (int index = 0; index < size; index++)
33       cout << nums[index] << " ";
34    cout << endl;
35 }
```

## Program Output

```
5 10 15 20 25 30 35 40
2 4 6 8 10
```

Recall from Chapter 6 that when a reference variable is used as a parameter, it gives the function access to the original argument. Any changes made to the reference variable are actually performed on the argument referenced by the variable. Array parameters work very much like reference variables. They give the function direct access to the original array. Any changes made with the array parameter are actually made on the original array used as the argument. The function doubleArray in Program 7-16 uses this capability to double the contents of each element in the array.

## Program 7-16

```
1 // This program uses a function to double the value of
2 // each element of an array.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void doubleArray(int [], int);
void showValues(int [], int);

int main()
{
    const int ARRAY_SIZE = 7;
    int set[ARRAY_SIZE] = {1, 2, 3, 4, 5, 6, 7};

    // Display the initial values.
    cout << "The array's values are:\n";
    showValues(set, ARRAY_SIZE);

    // Double the values in the array.
    doubleArray(set, ARRAY_SIZE);

    // Display the resulting values.
    cout << "After calling doubleArray the values are:\n";
    showValues(set, ARRAY_SIZE);

    return 0;
}

//////////////////////////////////////////////////////////////
// Definition of function doubleArray *
// This function doubles the value of each element *
// in the array passed into nums. The value passed *
// into size is the number of elements in the array. *
//////////////////////////////////////////////////////////////
void doubleArray(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        nums[index] *= 2;
}

//////////////////////////////////////////////////////////////
// Definition of function showValues. *
// This function accepts an array of integers *
// the array's size as its arguments. The contents *
// of the array are displayed. *
//////////////////////////////////////////////////////////////
void showValues(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

## Program Output

The array's values are:
1 2 3 4 5 6 7
After calling doubleArray the values are:
2 4 6 8 10 12 14

## Using const Array Parameters

Sometimes you want a function to be able to modify the contents of an array that is passed to it as an argument, and sometimes you don't. You can prevent a function from making changes to an array argument by using the const keyword in the parameter declaration. Here is an example of the showValues function, shown previously, rewritten with a const array parameter:

```
void showValues(const int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

When an array parameter is declared as const, the function is not allowed to make changes to the array's contents. If a statement in the function attempts to modify the array, an error will occur at compile time. As a precaution, you should always use const array parameters in any function that is not intended to modify its array argument. That way, the function will fail to compile if you inadvertently write code in it that modifies the array.

## Some Useful Array Functions

Section 7.5 introduced you to algorithms such as summing an array and finding the highest and lowest values in an array. Now that you know how to pass an array as an argument to a function, you can write general purpose functions that perform those operations. The following In the Spotlight section shows an example.

## In the Spotlight:

## Processing an Array

Dr. LaClaire gives four exams during the semester in her chemistry class. At the end of the semester she drops each student's lowest test score before averaging the scores. She has asked you to write a program that will read a student's four test scores as input, and calculate the average with the lowest score dropped. Here is the pseudocode algorithm that you developed:

- Read the student's four test scores.
- Calculate the total of the scores.
- Find the lowest score.
- Subtract the lowest score from the total. This gives the adjusted total.
- Divide the adjusted total by 3. This is the average.
- Display the average.

Program 7-17 shows the program, which is modularized. Rather than presenting the entire program at once, let's first examine the main function, and then each additional function separately. Here is the first part of the program, including the main function:

## Program 7-17 (main function)

```
// This program gets a series of test scores and
// calculates the average of the scores with the
// lowest score dropped.
// #include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void getTestScores(double[], int);
double getTotal(const double[], int);
double getLowest(const double[], int);

int main()
{
   const int SIZE = 4; // Array size
   double testScores[SIZE], // Array of test scores
      total, // Total of the scores
      lowestScore, // Lowest test score
      average; // Average test score

   // Set up numeric output formatting.
   cout << fixed << showpoint << setprecision(1);

   // Get the test scores from the user.
   getTestScores(testScores, SIZE);

   // Get the total of the test scores.
   total = getTotal(testScores, SIZE);

   // Get the lowest test score.
   lowestScore = getLowest(testScores, SIZE);

   // Subtract the lowest score from the total.
   total -= lowestScore;

   // Calculate the average. Divide by 3 because
   // the lowest test score was dropped.
   average = total / (SIZE - 1);

   // Display the average.
   cout << "The average with the lowest score "
      << "dropped is " << average << ".\n";

   return 0;
}
