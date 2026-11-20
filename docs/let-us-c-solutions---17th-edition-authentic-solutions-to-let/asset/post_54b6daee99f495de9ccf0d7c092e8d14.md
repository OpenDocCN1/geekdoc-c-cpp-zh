
{
int chkdt;
struct date d1, d2;
/* input the dates to be compared */
printf("\nEnter the dates to be compared:");
chkdt = check_date (&d1);
if (chkdt == 0)
exit (0);
fflush (stdin);
chkdt = check_date (&d2);
if (chkdt == 0)
exit (0);
/*Compare the two structures*/
if ((d1.day == d2.day) && (d1.month == d2.month) && (d1.year == d2.year))
printf ("\nDates are Equal");
else
printf ("\nDates are Unequal");
return 0;
}
/* Function to check the date entered */
int check_date (struct date *dt)
{
printf ("\nEnter date (dd):");
scanf ("%d", &dt -> day);
printf ("\nEnter month (mm):");
scanf ("%d", &dt -> month);
printf ("\nEnter year (yyyy):");
scanf ("%d", &dt -> year);
if ((dt -> day > 31 || dt -> day < 0) ||
(dt -> month > 12 || dt -> month < 0) ||
(dt -> year > 9999 || dt -> year < 1000))
{
printf ("\nImproper date entered");
return (0);
}
else
return (1);
}

## CHAPTER EIGHTEEN

### Console Input/Output

### [A] What will be the output of the following programs:

- (a) #include <stdio.h>

#include <ctype.h>

```c
int main()
{
char ch;
ch = getchar();
if (islower (ch))
putchar (toupper (ch));
else
putchar (tolower (ch));
return 0;
}
```

Input   Output:
a       A
Z       z

- (b) #include <stdio.h>

```c
int main()
{
int i = 2;
float f = 2.5367;
char str[] = "Life is like that";
printf("%4d\t%3.3f%s\n", i, f, str);
return 0;
}
```

Output:
2 2.537 Life is like that

- (c) #include <stdio.h>

```c
int main()
{
printf ("More often than \b\b not \rthe person who \b wins is the one who thinks he can!\n");
return 0;
}
```

Output:
the person who wins is the one who thinks he can!

- (d) #include <conio.h>

char p[] = "The sixth sick sheikh's sixth ship is sick";

```c
int main()
{
int i = 0;
while (p[i] != '\0')
{
putchar (p[i]);
i++;
}
return 0;
}
```

Output:

The sixth sick sheikh's sixth ship is sick

### [B] Point out the errors, if any, in the following programs:

- (a) #include <stdio.h>

```c
int main()
{
int i;
char a[] = "Hello";
while (a != '\0')
{
printf ("%c", *a);
a++;
}
return 0;
}
```

Error. Lvalue required. Post-fix increment operator cannot be used with the name of the array.

- (b) #include <stdio.h>

```c
int main()
{
    double dval;
    scanf( "%f", &dval);
    printf( "Double Value = %lf\n", dval);
    return 0;
}
```

No Error. But the format specifier used for double in scanf() should be lf instead of f .

- (c) #include <stdio.h>

```c
int main()
{
    int ival;
    scanf( "%d\n", &n);
    printf( "Integer Value = %d\n", ival);
    return 0;
}
```

Error. Undefined symbol n .

- (d) #include <stdio.h>

```c
int main()
{
    int dd, mm, yy;
    printf( "Enter day, month and year\n");
    scanf( "%d%*c%d%*c%d", &dd, &mm, &yy);
    printf( "The date is: %d - %d - %d\n", dd, mm, yy);
    return 0;
}
```

No Error. The asterisk (*) acts as a suppression character. Giving * in scanf() would skip the assignment of next scanned value to the specified address.

- (e) #include <stdio.h>

```c
int main()
{
char text;

scanf ("%4d\t%2.2f\n%s", text);

printf ("%s\n", text);

return 0;
}
```

Error. text must be char *.

- (f) #include <stdio.h>

```c
int main()
{

char buffer[50];

int no = 97;

double val = 2.34174;

char name[10] = "Shweta";

sprintf (buffer, "%%d %lf %s", no, val, name);

printf ("%s\n", buffer);

sscanf (buffer, "%4d %2.2lf %s", &no, &val, name);

printf ("%s\n", buffer);

printf ("%d %lf %s\n", no, val, name);

return 0;

}
```

No error.

### [C] Answer the following:

- (a) To receive the string "We have got the guts, you get the glory!!" in an array char str[100] which of the following functions would you use?

- 1. scanf ("%s", str);
- 2. gets (str);
- 3. getche (str);
- 4. fgetchar (str);

Answer:

- 1. gets()

- (b) If an integer is to be entered through the keyboard, which function would you use?

- 1. scanf()
- 2. gets()
- 3. getche()
- 4. getchar()

Answer:

- 1. scanf()

- (c) Which of the following can a format string of a printf() function contain:

- 1. Characters, format specifications and escape sequences
- 2. Character, integers and floats
- 3. Strings, integers and escape sequences
- 4. Inverted commas, percentage sign and backslash character

Answer:

- 1. Characters, conversion specifications and escape sequences

- (d) The purpose of the field-width specifier in a printf() function is to:

- 1. Control the margins of the program listing
- 2. Specify the maximum value of a number
- 3. Control the size of font used to print numbers
- 4. Specify how many columns would be used to print the number

Answer:

- 1. Specifies how many columns will be used to print the number

- (e) if we are to display the following output properly aligned which format specifiers would you use?

| Book | Author | Price |
|---|---|---|
| Discovery of India | Jawaharlal Nehru | 425.50 |
| My Experiments with Truth | Mahatma Gandhi | 375.50 |
| Sunny Days | Sunil Gavaskar | 95.50 |
| One More Over | Erapalli Prasanna | 85.00 |

Program:

```c
#include <stdio.h>

int main()
{
printf("%-30s%-20s%-10.2f\n","Discovery of India","Jawaharlal Nehru",425.50);
printf("%-30s%-20s%-10.2f\n","My Experiments with Truth","Mahatma Gandhi",375.50);
printf("%-30s%-20s%-10.2f\n","Sunny Days","Sunil Gavaskar",95.50);
printf("%-30s%-20s%-10.2f\n","One More Over","Erapalli Prasanna",85.00);
return 0;
}
```

## CHAPTER NINETEEN

### File Input/Output

### [A] Answer the following questions:

- (a) In which file FILE structure is defined?

Answer:

stdio.h

- (b) If a file contains the line "I am a boy\r\n" then on reading this line into the array str[] using fgets() what would str[] contain?

Answer:

I am a boy\r\n\0

- (c) State True or False:

- 1. The disadvantage of High Level file I/O functions is that the programmer has to manage the file buffers.

Answer: False

- 1. If a file is opened for reading, it is necessary that the file must exist.

Answer: True

- 1. If a file opened for writing already exists, its contents would be overwritten.

Answer: True

- 1. For opening a file in append mode it is necessary that the file should exist.

Answer: False

- (d) On opening a file for reading which of the following activities are performed:

- 1. The disk is searched for existence of the file.
- 2. The file is brought into memory.
- 3. A pointer is set up which points to the first character in the file.
- 4. All the above.

Answer:

- 1. All the above

- (e) Is it necessary that a file created in text mode must always be opened in text mode for subsequent operations?

Answer:

Yes

### [B] Attempt the following questions:

- (a) Suppose a file contains student's records with each record containing name and age of a student. Write a program to read these records and display them in sorted order by name.

Program:

```c
#include <stdio.h>
#include <string.h>
int main()
{
FILE *fp;
struct stud
{
char name[40];
int age;
};
struct stud s, stud[10], temp;
int n, j, k, ii;
fp = fopen ("STUDENT.DAT", "rb");
n = 0;
while (fread (&s, sizeof (s), 1, fp) == 1)
{
stud[n] = s;
n++;
}
for (j = 0; j < n - 1; j++)
{
for (k = j + 1; k < n; k++)
{
if (strcmp (stud[j].name, stud[k].name) > 0)
{
temp = stud[j];
stud[j] = stud[k];
stud[k] = temp;
}
}
}
}
fclose (fp);
for (j = 0; j < n; j++)
printf ("Name: %s age: %d\n", stud[j].name, stud[j].age);
return 0;
}
```

- (b) Write a program to copy contents of one file to another. While doing so replace all lowercase characters to their equivalent uppercase characters.

Program:

```c
/* Program to copy one text file to another and replace all lower case characters to upper case */

#include <stdio.h>

#include <stdlib.h>

#include <ctype.h> /* for prototypes of islower(),
toupper() */

int main()
{

FILE *fs, *ft;

char ch;

char source[67], target[67];

puts ("Enter source file name:");

gets (source);

puts ("Enter target file name.");

gets (target);

fs = fopen (source, "r");
```
