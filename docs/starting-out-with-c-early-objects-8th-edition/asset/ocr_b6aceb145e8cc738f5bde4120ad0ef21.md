```
while (condition1) // Beginning of the outer loop
{ ---
   while (condition2) // Beginning of the inner loop
   { ---
   ---
   } // End of the inner loop
} // End of the outer loop
```

Nested loops are used when, for each iteration of the outer loop, something must be repeated a number of times. Here are some examples from everyday life:

+   - For each batch of cookies to be baked we must put each cookie on the cookie sheet.
+   - For each salesperson, we must add up each sale to determine total commission.
+   - For each teacher we must produce a class list for each of their classes.
+   - For each student we must add up each test score to find the student's test average.

Whatever the task, the inner loop will go through all its iterations each time the outer loop is executed. This is illustrated by Program 5-13, which handles this last task, finding student test score averages. Any kind of loop can be nested within any other kind of loop. This program uses two for loops.

# Program 5-13

```
1 // This program averages test scores. It asks the user for the
2 // number of students and the number of test scores per student.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8    int numStudents, // Number of students
9       numTests; // Number of tests per student
10   double average; // Average test score for a student
11
12   // Get the number of students
13   cout << "This program averages test scores.\n";
14   cout << "How many students are there? ";
15   cin >> numStudents;
16
17   // Get the number of test scores per student
18   cout << "How many test scores does each student have? ";
19   cin >> numTests;
20   cout << endl;
21
22   // Read each student's scores and compute their average
23   for (int snum = 1; snum <= numStudents; snum++) // Outer loop
24   { double total = 0.0; // Initialize accumulator
25
26      for (int test = 1; test <= numTests; test++) // Inner loop
27      { int score;
28
```