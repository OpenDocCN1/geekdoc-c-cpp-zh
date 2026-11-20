```
struct date join_date ; float salary ;
} );
```

Write a program to read these records, arrange them in ascending order by join_date and write them to a target file.

+   (g) A hospital keeps a file of blood donors in which each record has the format:
+   Name: 20 columns Address: 40 columns
+   Age: 2 columns Blood Type: 1 column (Type 1, 2, 3 or 4)
+   Write a program to read the file and print a list of all blood donors whose age is below 25 and whose blood type is 2.

+   (h) Given a list of names of students in a class, write a program to store the names in a file on disk. Make a provision to display the nth name in the list, where n is read from the keyboard.

+   (i) Assume that a Master file contains two fields—roll number and name of the student. At the end of the year, a set of students join the class and another set leaves. A Transaction file contains the roll numbers and an appropriate code to add or delete a student.
+   Write a program to create another file that contains the updated list of names and roll numbers. Assume that the Master file and the Transaction file are arranged in ascending order by roll numbers. The updated file should also be in ascending order by roll numbers.

+   (j) Given a text file, write a program to create another text file deleting the words "a", "the", "an" and replacing each one of them with a blank space.

![](bbox=[0.24, 0.62, 0.42, 0.64])

+   - File I/O functions :
+     - a) High level :
+       - 1) Text mode - (i) Formatted (ii) Unformatted
+       - 2) Binary mode
+     - b) Low Level
+   - High level text mode formatted file I/O functions: fprintf(), fscanf()
+   - High level text mode, unformatted file I/O functions :
+     char - fgetc(), fputc()