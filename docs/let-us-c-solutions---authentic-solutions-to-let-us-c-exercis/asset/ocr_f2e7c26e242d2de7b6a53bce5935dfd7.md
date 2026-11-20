Answer: False

(d) On opening a file for reading which of the following activities are performed:

+   1. The disk is searched for existence of the file.
+   2. The file contents are brought into memory.
+   3. A pointer is set up which points to the first character in the file.
+   4. All the above.

Answer:
4. All the above

(e) Is it necessary that a file created in text mode must always be opened in text mode for subsequent operations?

Answer:
Yes

# [B] Attempt the following questions:

(a) Suppose a file contains student records with each record containing name and age of a student. Write a program to read these records and display them in sorted order by name.

Program:

```
# include <stdio.h>
# include <string.h>
int main( )
{
FILE *fp ;
struct stud
{
char name[ 40 ] ;
int age ;
} ;
struct stud s, stud[ 10 ], temp ;
int n, j, k, ii ;
fp = fopen ( "STUDENT.DAT", "rb" ) ;
```