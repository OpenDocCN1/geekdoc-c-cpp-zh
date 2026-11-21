4. If the new, third Student's ID number is greater than that of both the first and second Students, set the second Student's nextStudent value to refer to the new, third Student and set the new, third Student's nextStudent value to null. For example, if the new Student's ID number is 110, the process looks like Figure 19-7. The nextStudent value for the Student who was added second must be changed, but the Student who was placed in the list first remains unchanged.

![](bbox=[0.04, 0.24, 0.76, 0.55])

As more Students are entered into the list, more comparisons must be made, but the process is really not more complicated. For each new Student that you want to add, take the following steps:

+   1. Allocate memory for the new Student.
+   2. Get the data for the new Student.
+   3. Declare a variable named current and hold a reference to the first Student there.
+   4. While the new Student's ID number is greater than the current Student's ID number, save the current Student's reference in a variable named previous, then alter current so it holds current's nextStudent value, and then check again.
+   5. When the new Student's ID number is not greater than the current Student's ID number, it means that the new Student falls between the previous Student and the current Student. So, set the previous Student's nextStudent value to the new Student, and set the new Student's nextStudent value to the current Student.