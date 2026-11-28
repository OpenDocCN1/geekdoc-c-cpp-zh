```
Program 5-13 (continued)

29 // Read a score and add it to the accumulator
30 cout << "Enter score " << test << " for ";
31 cout << "student " << snum << ": ";
32 cin >> score;
33 total += score; // End inner loop
34 }
35 // Compute and display the student's average
36 average = total / numTests;
37 cout << "The average score for student " << snum;
38 cout << " is " << average << "\n\n"; // End outer loop
39 }
40 return 0;
41 }
```

Program Output with Example Input Shown in Bold

This program averages test scores.
How many students are there? 2[Enter]
How many test scores does each student have? 3[Enter]

Enter score 1 for student 1: 84[Enter]
Enter score 2 for student 1: 79[Enter]
Enter score 3 for student 1: 97[Enter]
The average for student 1 is 86.6667
Enter score 1 for student 2: 92[Enter]
Enter score 2 for student 2: 88[Enter]
Enter score 3 for student 2: 94[Enter]
The average for student 2 is 91.3333

Let's trace what happened in Program 5-13, using the sample data shown. In this case, for each of two students, each of three scores were input and summed. First in line 23 the outer loop was entered and snum was set to 1. Then, once the total accumulator was initialized to zero for that student, the inner loop, which begins on line 26, was entered. While the outer loop was still on its first iteration and snum was still 1, the inner loop went through all of its iterations, handling tests 1, 2, and 3 for that student. It then exited the inner loop and in lines 36 through 38 calculated and output the average for student 1. Only then did the program reach the bottom of the outer loop and go back up to do its second iteration. The second iteration of the outer loop processed student 2. For each iteration of the outer loop, the inner loop did all its iterations.

It might help to think of each loop as a rotating wheel. The outer loop is a big wheel that is moving slowly. The inner loop is a smaller wheel that is spinning quickly. For every rotation the big wheel makes, the little wheel makes many rotations. Since, in our example, the outer loop was done twice, and the inner loop was done three times for each iteration of the outer loop, the inner loop was done a total of six times in all. This corresponds to the six scores input by the user. The following points summarize this.

+   - An inner loop goes through all of its iterations for each iteration of an outer loop.
+   - Inner loops complete their iterations faster than outer loops.
+   - To get the total number of iterations of an inner loop, multiply the number of iterations of the outer loop by the number of iterations done by the inner loop each time the outer loop is done.