```
int grade;
while (cout << "? ", cin >> sname >> grade, cin)
    outfile << sname << " " << grade << endl;
}
return EXIT_SUCCESS;
}
```

At run time in Windows environments, after the output file has been successfully opened and the initial message has been displayed, the prompt ? is also displayed. Thereafter, the user enters a single string as the name and an integer number for the grade, and hits the Enter key. When the ? prompt appears again, the user may repeat the process until the entire data set is entered. When the task is complete, the user enters the system EOF command. The following example shows the dialog that will capture the data for three students in a class. Note that the name “Mary Ann” has been altered to “Mary_Ann” to adhere to the requirement that the student’s name be entered without an intervening space because the space character is reserved for the delimiter following the input name.

```
Enter Student name and grade and hit <Enter>
Enter EOF to end input
? Andrew 78
? Kathy 92
? Mary_Ann 86
? ^Z
^Z
```

# 10.2 Reading Input Data from a Sequential File

The following program continues from the previous program because it reads the file that was written by the previous program. You will see that the fstream system file is included again, and that fstream is used to declare a file object named inFile. This object is declared with the file-opening mode of ios::in, and the object is tested for successful