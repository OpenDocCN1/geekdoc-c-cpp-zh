```
01 #include <stdio.h>
02 int main(void )
03 {
04     int id;     // id is an integer variable
05     char password[20]; // Password is no longer than 20 and stored in an array
06
07     printf("User ID : ");
08     scanf("%d", &id);   // &id is the address of variable id
09     printf("Password : ");
10    scanf("%s", password); // Array name password is already an address
11    printf("id=%d\n", id);
12    printf("Password=%s\n", password); . . .
13
14    return 0;
}
```

# Figure 4.24: Example of formatted input function: log into Office of Registrar website.

On line 10, the second scanf stores the password retrieved from keyboard input into array password. Note that the type specifier here is %s, which is used for reading a sequence of characters. “&” sign is not used here because password is an array name and array names are in fact addresses in C. The concept of array is covered in the corresponding chapter.

On lines 11 and 12, the value of variable id and the value of password are printed out for for viewing.

# Example 4.12 Example of formatted input function: entry of students’ grades.

+   1. Enter a student’s student number and grade scores. Sample input: 1602 92.5.
+   2. Enter grades of course a and course b. Sample input: a = 76, b = 82.

# [Analysis]

As per problem description, we can use formatted input function scanf( ) to read keyboard input as shown in Figure 4.25.

| No. | Formatted input | Keyboard input | Variables read | Delimiter |
|---|---|---|---|---|
| 1 | scanf("%d%f", &id, &scores); | 1601:92.5 | id=1601 scores=92.5 | Space (default) |
| 2 | scanf("a=%d, b=%d", &a, &b); | a=76, b=82 | a=76 b=82 | Specified character |

# Figure 4.25: Entry of students’ grades.

In the first row of the table, we type in a student number followed by a grade. The student number is an integer and the grade is a real number. The should be careful about the space between the student number 1601 and the grade 92.5. The space is used to separate the inputs. Symbols that are used to separate multiple input data are called “delimiters.” Space is the default delimiter.

In the second row, there are other characters in addition to grades in the sample input, so we need to include them in the format control sequence of scanf.