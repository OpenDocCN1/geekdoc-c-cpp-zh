# Which String Representation to Use

Given that we have access to two different string representations, which string abstraction is best to use? In most cases, the programmer should choose the C++ string over the C-style string because it provides a safer abstraction. Although the C-style string enables representation of character data, it is still just an array of characters that can be accessed and changed in arbitrary ways. C++ provides a real-string data type with associated operations that work only for that data type. It captures the length of the string as part of its abstraction and alleviates the burden on the programmer to worry about how the string is implemented. When you must use functions that expect C-style strings, it is important to handle strings appropriately or convert them into the C++ string data type.

+   - 11.11.1 What character is used to terminate a C-style string? (p. 586)
+   - 11.11.2 What is important to remember when you use the function strncat to concatenate C-style strings? (p. 587)
+   - 11.11.3 What is the only support provided for C-style strings in the C language? (p. 586)
+   - 11.11.4 Which C++ string operation returns a C-style string representation of that string? (p. 587)

# Problem-Solving Case Study

# Calculating Exam Statistics

PROBLEM: You are the grader in your Government class. The teacher has asked you to prepare the following statistics for the last exam: average grade, maximum grade, minimum grade, number of grades above the average, and number of grades below the average. Because this is the first exam, you decide to write a program to calculate these statistics so you can use the program for the remaining exams as well.

DISCUSSION: Let's abstract this problem from the given context and look at the tasks in isolation. Three separate things must be done in this problem: compute an average of values on a file, find the minimum value and maximum value in a file, and compare each value to the average. Several approaches to the solution to this problem are possible. In the next chapter, we will look at an entirely different solution technique; however, here we base our solution on the fact that the values in the list are between 0 and 100. We use an array where the indexes have semantic content: Each index represents a grade.

The by-hand analogy is to mark off 101 lines on a sheet of paper and number (or label) the lines from 0 to 100. Each line then represents a possible grade. As you read a grade, you make a hash mark on the line whose number is the same as the grade. When you have finished recording each grade in this fashion, you compute the sum of the grades by summing the products of each grade (line number) times the number of hash marks on that line. You can either count the number of grades as you read them or later, as you go through the list to sum them up.