# Multidimensional Array Parameters

When a multidimensional array parameter is given in a function heading or function declaration, the size of the first dimension is not given, but the remaining dimension sizes must be given in square brackets. Since the first dimension size is not given, you usually need an additional parameter of type int that gives the size of this first dimension. Below is an example of a function declaration with a two-dimensional array parameter p:

```
void get_pace(char p[][100], int size_dimension_1);
```

If you realize that a multidimensional array is an array of arrays, then this rule begins to make sense. Since the two-dimensional array parameter

```
const char p[][100]
```

is a parameter for an array of arrays, the first dimension is really the index of the array and is treated just like an array index for an ordinary, one-dimensional array. The second dimension is part of the description of the base type, which is an array of characters of size 100.

# PROGRAMMING EXAMPLE Two-Dimensional Grading Program

Display 7.13 contains a program that uses a two-dimensional array, named grade, to store and then display the grade records for a small class. The class has four students and includes three quizzes. Display 7.14 illustrates how the array grade is used to store data. The first array index is used to designate a student, and the second array index is used to designate a quiz. Since the students and quizzes are numbered starting with 1 rather than 0, we must subtract 1 from the student number and subtract 1 from the quiz number to obtain the indexed variable that stores a particular quiz score. For example, the score that student number 4 received on quiz number 1 is recorded in grade[3][0].

Our program also uses two ordinary one-dimensional arrays. The array st_ave will be used to record the average quiz score for each of the students. For example, the program will set st_ave[0] equal to the average of the quiz scores received by student 1, st_ave[1] equal to the average of the quiz scores received by student 2, and so forth. The array quiz_ave will be used to record the average score for each quiz. For example, the program will set quiz_ave[0] equal to the average of all the student scores for quiz 1, quiz_ave[1] will record the average