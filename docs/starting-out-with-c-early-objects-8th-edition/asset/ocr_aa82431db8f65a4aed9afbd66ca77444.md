```
J) int *pint;
   new pint;
K) int *pint;
   pint = new int;
   pint = 100;
L) int *pint;
   pint = new int[100]; // Allocate memory
   .
   .
   Process the array
   .
   .
   delete pint;// Free memory
M) int *getNum()
   {
      int wholeNum;

      cout << "Enter a number: ";
      cin >> wholeNum;
      return &wholeNum;
   }
```

# Soft Skills

+   31. Suppose that you are a manager of a programming team. To facilitate project development and maintenance, you have decided to establish some programming and coding guidelines. Make a list of pointer-related programming guidelines you think will improve program readability and decrease pointer-related bugs.

# Programming Challenges

# 1. Test Scores #1

Write a program that dynamically allocates an array large enough to hold a user-defined number of test scores. Once all the scores are entered, the array should be passed to a function that sorts them in ascending order. Another function should be called that calculates the average score. The program should display the sorted list of scores and averages with appropriate headings. Use pointer notation rather than array notation whenever possible.

> Input Validation: Do not accept negative numbers for test scores.

# 2. Test Scores #2

Modify the program of Programming Challenge 1 to allow the user to enter name-score pairs. For each student taking a test, the user types a string representing the name of the student, followed by an integer representing the student's score. Modify both the sorting and average-calculating functions so they take arrays of structures, with each structure containing the name and score of a single student. In traversing the arrays, use pointers rather than array indices.