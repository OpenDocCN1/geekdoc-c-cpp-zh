struct date join_date ; float salary ;
};
Write a program to read these records, arrange them in ascending order by join_date and write them to a target file.

(g) A hospital keeps a file of blood donors in which each record has the format:

| Name: 20 Columns | Address: 40 Columns |
| Age: 2 Columns | Blood Type: 1 Column (Type 1, 2, 3 or 4) |

Write a program to read the file and print a list of all blood donors whose age is below 25 and whose blood type is 2.

(h) Given a list of names of students in a class, write a program to store the names in a file on disk. Make a provision to display the n<sup>th</sup> name in the list, where n is read from the keyboard.

(i) Assume that a Master file contains two fields, roll number and name of the student. At the end of the year, a set of students join the class and another set leaves. A Transaction file contains the roll numbers and an appropriate code to add or delete a student.
Write a program to create another file that contains the updated list of names and roll numbers. Assume that the Master file and the Transaction file are arranged in ascending order by roll numbers. The updated file should also be in ascending order by roll numbers.

(j) Given a text file, write a program to create another text file deleting the words “a”, “the”, “an” and replacing each one of them with a blank space.

![](bbox=[0.13, 0.66, 0.35, 0.7])

+   File 10 functions :

+   a) High level :

+   i) Text mode -(i) Formatted (ii) Unformatted
+   ii) Binary mode

+   b) Low Level

+   High level text mode formatted file 10 functions: fprintf(), fscanf()

+   High level text mode, unformatted file 10 functions :
+   char -fgetc(), fputc()