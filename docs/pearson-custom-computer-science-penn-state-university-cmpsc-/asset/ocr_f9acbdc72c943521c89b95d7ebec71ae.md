# Arrays

will occur at compile time. As a precaution, you should always use const array parameters in any function that is not intended to modify its array argument. That way, the function will fail to compile if you inadvertently write code in it that modifies the array.

# Some Useful Array Functions

Section 6 introduced you to algorithms such as summing an array and finding the highest and lowest values in an array. Now that you know how to pass an array as an argument to a function, you can write general purpose functions that perform those operations. The following In the Spotlight section shows an example.

![](bbox=[0.64, 0.31, 0.89, 0.35])

# In the Spotlight:

# Processing an Array

Dr. LaClaire gives four exams during the semester in her chemistry class. At the end of the semester she drops each student's lowest test score before averaging the scores. She has asked you to write a program that will read a student's four test scores as input, and calculate the average with the lowest score dropped. Here is the pseudocode algorithm that you developed:

+   - Read the student's four test scores.
+   - Calculate the total of the scores.
+   - Find the lowest score.
+   - Subtract the lowest score from the total. This gives the adjusted total.
+   - Divide the adjusted total by 3. This is the average.
+   - Display the average.

Program 20 shows the program, which is modularized. Rather than presenting the entire program at once, let's first examine the main function, and then each additional function separately. Here is the first part of the program, including the main function:

# Program 20 (main function)

```
```cpp
// This program gets a series of test scores and
// calculates the average of the scores with the
// lowest score dropped.
// #include <iostream>
// #include <iomanip>
6 using namespace std;

// Function prototypes
void getTestScores(double[], int);
double getTotal(const double[], int);
double getLowest(const double[], int);
```
```