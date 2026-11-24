Grades.in

![](bbox=[0.05, 0.1, 0.83, 0.4])

Output:

![](bbox=[0.05, 0.45, 0.83, 0.77])

We are looking for the minimum value in the rest of the array (grades[passCount] through grades[numGrades - 1]) on each pass through the loop. Therefore, minIndex is initialized to passCount, and the inner loop runs from searchIndex equal to passCount+1 through numGrades - 1. Upon exit from the inner loop, minIndex contains the position of the smallest value. (Note that the IF statement is the only statement in the loop.)

Note also that we may swap a component with itself, an action that occurs if no value in the remaining list is smaller than grades[passCount]. We could avoid this unnecessary