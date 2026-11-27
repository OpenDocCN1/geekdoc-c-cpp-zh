# Testing a Series of Conditions

In the previous example you saw how a program can use nested decision structures to test more than one condition. It is not uncommon for a program to have a series of conditions to test, and then perform an action depending on which condition is true. One way to accomplish this is to have a decision structure with numerous other decision structures nested inside it. For example, consider the program presented in the following In the Spotlight section.

# In the Spotlight:
Multiple Nested Decision Structures

![](bbox=[0.65, 0.25, 0.71, 0.29])

Dr. Suarez teaches a literature class and uses the following 10 point grading scale for all of his exams:

| Test Score | Grade |
| :--- | :--- |
| 90 and above | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| Below 60 | F |

He has asked you to write a program that will allow a student to enter a test score and then display the grade for that score. Here is the algorithm that you will use:

+   Ask the user to enter a test score.
+   Determine the grade in the following manner:
+   If the score is less than 60, then the grade is F.
+   Otherwise, if the score is less than 70, then the grade is D.
+   Otherwise, if the score is less than 80, then the grade is C.
+   Otherwise, if the score is less than 90, then the grade is B.
+   Otherwise, the grade is A.

You decide that the process of determining the grade will require several nested decisions structures, as shown in Figure 4-9. Program 4-12 shows the code for the complete program. The code for the nested decision structures is in lines 17 through 45.