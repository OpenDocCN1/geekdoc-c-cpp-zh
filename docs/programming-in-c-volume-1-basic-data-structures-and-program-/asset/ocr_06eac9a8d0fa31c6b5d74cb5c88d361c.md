(6) [File inclusion]
In file inclusion preprocessing directives, how is the file searched when the filename is inside “< >” ( )?

+   A) It is searched in the system-defined directory.
+   B) It is searched in the directory of the source file first and then in the system-defined directory.
+   C) It is only searched in the directory of the source file.
+   D) It is only searched in the current directory.

# 6.6.2 Fill in the tables

(1) [Define]
Suppose we have the following macro definitions. Fill in the table in Figure 6.19 with the statements after macro replacement.

```
#define MAX 10; #define PI 3.1415926
#define area(r) (PI*r*r)
#define A 3+2
#define INPUT "Please input your name. \n"
```

| Original statement | Compilation result |
| :--- | :--- |
| int array(MAX); | |
| printf(INPUT); | |
| int temp = A/5; | |
| printf("INPUT A"); | |
| float temp = area(5.5); | |

Figure 6.19: Preprocessing: fill in the tables questions 1.

(2) [Conditional compilation]
Fill in the table in Figure 6.20.

```
#include <stdio.h>#define CHINESE //——— ①
int main(void)
{
 char name[MAX];
 int age;
 #ifdef CHINESE
```