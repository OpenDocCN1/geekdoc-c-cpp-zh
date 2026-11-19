

{
printf("sizeof(char) = %ld\n", sizeof(char));
printf("sizeof(int) = %ld\n", sizeof(int));
printf("sizeof(double) = %ld\n", sizeof(double));
printf("sizeof(Bag) = %ld\n", sizeof(Bag));
Bag barray[10];
printf("sizeof(barray) = %ld\n", sizeof(barray));
long diff1 = (long) & (barray[1].c) - (long) & (barray[0].b);
printf("diff1 = %ld\n", diff1);
long diff2 = (long) & (barray[2].d) - (long) & (barray[0].c);
printf("diff2 = %ld\n", diff2);
// assign values to the attributes
int ind;
for (ind = 0; ind < 10; ind ++)
{
barray[ind].a = ind + 'a';
barray[ind].b = ind + 'b';
barray[ind].c = ind;
barray[ind].d = 0.1 * ind;
barray[ind].e = ind * 10;
}
char * chtpr = & (barray[0].a);
chtpr += sizeof(Bag);
printf("* chtpr = %c\n", * chtpr);
int * intptr = & (barray[0].c);
intptr += 9; // it means 9 * sizeof(int);
printf("* intptr = %d\n", * intptr);
return EXIT_SUCCESS;
}

输出的前四行是

```
sizeof (char) = 1
sizeof (int) = 4
sizeof (double) = 8
sizeof (Bag) = 18
```

## 17.7.2 结构体与属性的大小

输出是什么？

```
// CH17:structsize.c
#include <stdio.h>
#include <stdlib.h>
#pragma pack(1)
// tell compiler not to pad any space between
// attributes in structure
// assume the size of the data types
// char: 1 byte
// int: 4 bytes
// double: 8 bytes
// pointer: 8 bytes
#define NUMVECTOR 10
typedef struct
{
int x;
int y;
int z;
double t;
} Vector;
int main(int argc, char ** argv)
{
Vector varr[NUMVECTOR];
printf("%ld\n", sizeof(varr));
Vector * vptr;
vptr = & varr[0];
printf("%ld\n", sizeof(vptr));
int ind;
for (ind = 0; ind < NUMVECTOR; ind ++)
{
varr[ind].x = ind;
varr[ind].y = ind * 2;
varr[ind].z = ind * 3;
varr[ind].t = ind * 4.0;
}
vptr = malloc(sizeof(Vector) * 100);
FILE * fptr = fopen("data", "w");
// assume fopen succeeds
fwrite(varr, sizeof(Vector), NUMVECTOR, fptr);
fclose (fptr);
fptr = fopen("data", "r");
int rtv = fseek(fptr, 48, SEEK_SET);
if (rtv != 0)
{
fclose (fptr);
return EXIT_FAILURE;
}
// assume fseek succeeds
int a = -2019;
rtv = fread(& a, sizeof(int), 1, fptr);
if (rtv == 0)
{
fclose (fptr);
return EXIT_FAILURE;
}
printf("%d\n", a);
Vector v;
v = varr[3];
v.x = -264;
printf("%d\n", varr[3].x - v.x);
free (vptr);
printf("%d\n", (vptr == NULL));
// please notice ==, it is not =
return EXIT_SUCCESS;
}
```

## 17.7.3 为属性赋值的替代方法

以下程序展示了在 38-41 行分配属性的另一种方式。输出是什么？

```
// CH17:structinit.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#pragma pack(1) // tell compiler not to pad any space
// assume
// sizeof(char) = 1, sizeof(int) = 4,
// sizeof(double) = 8, sizeof(a pointer) = 8
typedef struct
{
    int a;
    int b;
    int c;
    int d;
} Counter;
int func(Counter * cnt, int n)
{
    (cnt -> a) ++;
    if (n == 0)
    {
        (cnt -> b) ++;
        return 1;
    }
    if (n == 1)
    {
        (cnt -> c) ++;
        return 2;
    }
    int x = func(cnt, n - 1);
    int y = func(cnt, n - 2);
    (cnt -> d) ++;
    return (x + y);
}
int main(int argc, char ** argv)
{
    Counter cnt =
    {
        .a = 0, // same as cnt.a = 0
        .b = 0, // same as cnt.b = 0
        .c = 0,
        .d = 0
    };
    int v = func(&cnt, 5);
    printf("cnt = (%d, %d, %d, %d)\n", cnt.a, cnt.b, cnt.c, cnt.d);
    printf("v = %d\n", v);
    return EXIT_SUCCESS;
}
```

## 第 18 章

### 使用结构体的编程问题

### 18.1 对人员数据库进行排序

该程序对人员数据库进行排序。每个人都是一个对象，包含两个属性：姓名和年龄。程序可以按年龄或姓名对人员进行排序。数据库是一个文本文件，包含两列：年龄和姓名。数据库的几行如下所示：

```
43 Peter
87 Linda
57 Gregory
61 Larry
```

这是 Person 结构体和 PersonDatabase 结构体的头文件。

```
// CH18:sort/person.h
#ifndef PERSON_H
#define PERSON_H
typedef struct
{
    int age;
    char * name;
} Person;
typedef struct
{
    int number; // number of persons
    Person ** person; // array of pointers to Person objects
} PersonDatabase;
// read person database from a file
// person is an array of pointers to person objects
// The function returns the pointer of a database or NULL
// The function returns NULL if reading from the file fails
PersonDatabase * Person_read(char * filename);
void Person_sortByName(PersonDatabase * perdb);
void Person_sortByAge(PersonDatabase * perdb);
// save the database in a file.
// return 0 if fail, return 1 if succeed
int Person_write(char * filename, PersonDatabase * perdb);
// write to computer screen
void Person_print(PersonDatabase * perdb);
// release the memory of the database
void Person_destruct(PersonDatabase * perdb);
#endif
```

以下是这些函数的实现：

```
// CH18:sort/person.c
#include "person.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
PersonDatabase * Person_read(char * filename)
{
    FILE * fptr = fopen(filename, "r");
    if (fptr == NULL) { return NULL; }
    PersonDatabase * perdb = malloc(sizeof(PersonDatabase));
    if (perdb == NULL)
    {
        fclose(fptr);
        return NULL;
    }
    // count the number of people in the file
    // use the longest name for the size of the buffer
    int numPerson = 0;
    int longestName = 0;
    // longest name, length of buffer to read names
    while (! feof(fptr))
    {
        int age;
        // reading a line that contains a number (age)
        if (fscanf(fptr, "%d", &age) == 1)
        {
            numPerson ++;
            // the remaining characters are the name
            int nameLength = 0;
            while ((!feof (fptr)) & (fgetc(fptr) != '\n'))
            {
                nameLength ++; // for '\n'
                if (longestName < nameLength)
                { longestName = nameLength; }
            }
        }
    }
    // the number of person is known now
    perdb -> number = numPerson;
    perdb -> person = malloc(sizeof(Person*) * numPerson);
    // allocate a buffer to read the names
    char * name = malloc(sizeof(char) * longestName);
    int ind = 0;
    // read the file again and store the data in the database
    // return to the beginning of the file
    fseek (fptr, 0, SEEK_SET);
46 while ( ! feof(fptr) )
47 {
48     int age;
49     if ( fscanf( fptr, "%d", & age ) == 1 )
50     {
51         // remove the space separating age and name
52         fgetc( fptr );
53         fgets( name, longestName, fptr );
54         // remove '\n'
55         char * chtr = strchr( name, '\n' );
56         // last line may not have '\n'
57         if ( chtr != NULL )
58         { * chtr = '\0'; }
59         perdb -> person[ind] = malloc( sizeof( Person ) );
60         perdb -> person[ind] -> age = age;
61         perdb -> person[ind] -> name = strdup( name );
62         ind ++;
63     }
64 }
65 free( name );
66 fclose( fptr );
67 return perdb;
68 }
69 static void Person_writeHelp(FILE * fptr, PersonDatabase * perdb)
70 {
71     int ind;
72     for ( ind = 0; ind < perdb -> number; ind ++ )
73     {
74         // write one person per line
75         fprintf(fptr, "%d %s\n", perdb -> person[ind] -> age,
76             perdb -> person[ind] -> name );
77     }
78 }
79 void Person_print(PersonDatabase * perdb)
80 {
81     printf("-----------------------------------\n");
82     // stdout is a built-in FILE *
83     // stdout: output is sent to the computer screen,
84     // not a file on the disk
85     Person_writeHelp(stdout, perdb);
86 }
87 int Person_write(char * filename, PersonDatabase * perdb)
88 {
89     if (perdb == NULL) { return 0; } // nothing in the database
90     FILE * fptr = fopen( filename, "w");
91     if (fptr == NULL) { return 0; } // cannot open the file
92     Person_writeHelp(fptr, perdb);
93     fclose( fptr );
94     return 1;
95 }
static int comparebyName(const void * p1, const void * p2)
{
    // get addresses of the array elements
    const Person * * pp1 = (const Person * * ) p1;
    const Person * * pp2 = (const Person * * ) p2;
    // get the elements
    const Person * pv1 = * pp1;
    const Person * pv2 = * pp2;
    // compare the attributes
    return strcmp((pv1 -> name), (pv2 -> name));
}
void Person_sortByName(PersonDatabase * perdb)
{
    qsort(perdb -> person, perdb -> number,
          sizeof(Person * ), comparebyName);
}
static int comparebyAge(const void * p1, const void * p2)
{
    const Person * * pp1 = (const Person * * ) p1;
    const Person * * pp2 = (const Person * * ) p2;
    const Person * pv1 = * pp1;
    const Person * pv2 = * pp2;
    return ((pv1 -> age) - (pv2 -> age));
}
void Person_sortByAge(PersonDatabase * perdb)
{
    qsort(perdb -> person, perdb -> number,
          sizeof(Person * ), comparebyAge);
}
void Person_destruct(PersonDatabase * perdb)
{
    int ind;
    for (ind = 0; ind < perdb -> number; ind ++)
    {
        free (perdb -> person[ind] -> name);
        free (perdb -> person[ind]);
    }
    free (perdb -> person);
    free (perdb);
}
```

这是主函数：

```
// CH18:sort/ main.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "person.h"
int main(int argc, char * argv[])
{
    // argv[1]: name of input file

