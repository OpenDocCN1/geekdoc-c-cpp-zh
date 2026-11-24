after development. The objective is to satisfy the user so that the program helps him to improve the productivity and quality of the operation. Therefore the user must decide what he wants. The user knows what he wants, but does not know how to express himself. Therefore the programmer has to discuss the problem in detail with the user, so that the program meets all the requirements of the user in totality. The agreed requirements should be documented properly. The developer should therefore not make his own assumptions about the actual requirement and go ahead with the development.

Now we are to write a program for the summation of a set of numbers. This is the problem definition, and must be understood clearly.

# Analysis of Requirement

The defined problem cannot be implemented straightaway. Although a very simple problem is given, a number of questions are to be answered before its implementation. Therefore the requirement has to be analyzed and the questions are to be noted down before discussion with the user. The following questions arise with reference to the problem:

+   1. Are the numbers stored as part of the program?
+   2. Are they to be received at run time?
+   3. If so, how many numbers?
+   4. What is the data type of the numbers?
+   5. In what form the result is to be displayed?
+   6. Should the result also give the numbers in addition to the sum?

A meeting was arranged with the user. All these questions were posed. The user gave a one-line reply as follows:

> "I want to add any type of whole numbers. I will know how many numbers, only at the time of executing the program."

He does not have the time to give more information. But he has given some information anyway, as given below:

+   (a) He wants to have the flexibility of giving any amount of numbers, sometimes 10, and sometimes 6.
+   (b) He wants to enter the numbers at run time.
+   (c) He is not sure about the data type, except that they are whole numbers.
+   (d) He is only interested in printing the sum.

With these inputs the requirement definition was modified as given below:

The program will be given integers at run time. The total number of integers will also be given at run time. The program should print the sum of the integers.

The revised definition was shown to the user who readily agreed and confirmed that it matched his requirements.

Thus the problem given should be analyzed with implementation in mind. Specific queries are to be formulated to find answers from the user and should be documented. The user should be approached with these questions. After discussions the problem should be redefined and the approval of the user should be taken for the revised requirements definition.