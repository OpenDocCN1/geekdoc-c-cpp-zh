Lines 15 through 19 define the following items:

+   * SIZE, an int constant that is used as an array size declarator
+   * testScores, a double array to hold the test scores
+   * total, a double variable that will hold the test score totals
+   * lowestScore, a double variable that will hold the lowest test score
+   * average, a double variable that will hold the average of the test scores

Line 25 calls the getTestScores function, passing the testScores array and the value of the SIZE constant as arguments. The function gets the test scores from the user and stores them in the array.

Line 28 calls the getTotal function, passing the testScores array and the value of the SIZE constant as arguments. The function returns the total of the values in the array. This value is assigned to the total variable.

Line 31 calls the getLowest function, passing the testScores array and the value of the SIZE constant as arguments. The function returns the lowest value in the array. This value is assigned to the lowestScore variable.

Line 34 subtracts the lowest test score from the total variable. Then, line 38 calculates the average by dividing the total by SIZE - 1. (The program divides by SIZE - 1 because the lowest test score was dropped.) Lines 41 and 42 display the average.

The getTestScores function appears next, as shown here:

# Program 7-17 (getTestScores function)

```
47 //********************************************************
48 // The getTestScores function accepts an array and its size *
49 // as arguments. It prompts the user to enter test scores, *
50 // which are stored in the array. *
51 //********************************************************
52
53 void getTestScores(double scores[], int size)
54 {
55 // Loop counter
56 int index;
57
58 // Get each test score.
59 for (index = 0; index <= size - 1; index++)
60 {
61 cout << "Enter test score number "
62 << (index + 1) << ": ";
63 cin >> scores[index];
64 }
65 }
66
```

The getTestScores function has two parameters:

+   * scores[] — A double array
+   * size — An int specifying the size of the array that is passed into the scores[] parameter

The purpose of this function is to get a student's test scores from the user and store them in the array that is passed as an argument into the scores[] parameter.