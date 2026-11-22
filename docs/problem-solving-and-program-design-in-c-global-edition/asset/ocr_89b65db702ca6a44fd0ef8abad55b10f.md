```
printf("Number of students in course %d is %d\n", course,
 crs_sum);
}
```

Since we are displaying the number of students in each course, the loop control variable for the outermost indexed loop is the subscript that denotes the course.

The program fragment that follows displays the number of students at each campus. This time the loop control variable for the outermost indexed loop is the subscript that denotes the campus.

```
/* Finds and displays number of students at each campus */
for (campus = 0; campus < 5; ++campus) {
    campus_sum = 0;
    for (course = 0; course < MAXCRS; ++course) {
        for (cls_rank = 0; cls_rank < 4; ++cls_rank) {
            campus_sum += enroll[course][campus][cls_rank];
        }
    }
    printf("Number of students at campus %d is %d\n",
    campus, campus_sum);
}
```

# EXERCISES FOR SECTION 7.8

# Self-Check

+   1. Redefine MAXCRS as 5, and write and test program segments that perform the following operations:
+      a. Enter the enrollment data.
+      b. Find the number of juniors in all classes at all campuses. Students will be counted once for each course in which they are enrolled.
+      c. Write a function that has three input parameters: the enrollment array, a class rank, and a course number. The function is to find the number of students of the given rank who are enrolled in the given course on all campuses. Try using your function to find the number of sophomores (rank = 1) on all campuses who are enrolled in course 2.
+      d. Compute and display the number of upperclass students in all courses at each campus, as well as the total number of upperclass students enrolled on all campuses. (Upperclass students are juniors and seniors—ranks 2 and 3.) Again, students will be counted once for each course in which they are enrolled.

# Programming

+   1. Write a function that displays the values on the diagonal of its 10 × 10 matrix parameter.