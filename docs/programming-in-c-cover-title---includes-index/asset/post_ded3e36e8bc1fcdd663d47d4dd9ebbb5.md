
```
10 float price;
11 };
12 main()
13 {
14 struct book library[MAXBOOKS];
15 int count=0,i;
16 char ch;
17 while(1)
18 {
19 printf("Enter the information of book %d\n",count+1);
20 printf("Enter the title of the book\n");
21 gets(library[count].title);
22 printf("Enter the author's name\n");
23 gets(library[count].author);
24 printf("Enter the number of pages in the book\n");
25 scanf("%d",&library[count].pages);
26 printf("Enter the price of the book\n");
27 scanf("%f",&library[count].price);
28 flushall();
29 count++;
30 if(count==MAXBOOKS)
31 {
32 printf("Capacity full\n");
33 break;
34 }
35 else
36 {
37 printf("Do you want to enter more(Y/N)\n");
38 ch=getche();
39 printf("\n");
40 if(ch=='y'||ch=='Y')
41 continue;
42 else
43 break;
44 }
45 }
46 printf("\nFollowing are the books in the library:\n\n");
47 for(i=0;i<count;++i)
48 printf("%s by %s: %d pages is of Rs. %6.2f\n",
49 library[i].title,library[i].author,library[i].pages,
50 library[i].price);
51 }
52 }
53 }
```

Enter the number of pages in the book: 250
Enter the price of the book: 150
Do you want to enter more(Y/N): N

Following are the books in the library:

The law and the lawyers by M K Gandhi: 200 pages is of Rs. 25.00
Rise and fall of great powers by Paul Kennedy: 250 pages is of Rs. 150.00

- Remarks:
- • In line number 4, macro MAXBOOKS is defined to have value 10
- • In line number 5, the structure type struct book is defined
- • In line number 14, an array of 10 elements is declared whose element type is struct book
- • Elements of this array can be accessed in the same way as the elements of other arrays can be accessed, i.e. by using the subscript operator
- • If executed using Borland Turbo C 3.0 or other older compilers, there will be the following error:
- floating point formats not linked
- Abnormal program termination error

### Program 9-16 | A program that illustrates the use of array of structures

The important points about the use of array of structures are as follows:

- 1. An array of structures is declared in the same way as any other kind of array is declared. The only difference is that the element type of an array of structures is the defined structure type while the element type of other arrays is either a basic type or a derived type.

- 2. An array of structures is quite big in size. If it is defined inside the block/local scope without using the static storage class specifier (as in Program 9-16), it is placed on the stack. The stack is an area of memory that starts out small and grows automatically up to a predefined limit. It is possible that the default size of a stack is too small to accommodate an array of structures. In such a case, there will be stack overflow run-time error. The following solutions can be used to fix this problem:

- a. Reduce the array size. For example, Program 9-16 executes fine till the size of the array library is kept 60 (in TC 4.5). If the size of the array is further increased, there will be stack overflow run-time error.

- b. Use the storage class specifier static while declaring the array so that it is not stored on the stack.

- 3. If Program 9-16 is executed using the Borland Turbo C 3.0 compiler, the following error will occur:

> scanf: Floating point formats not linked
> Abnormal program termination

The reason behind this error is that older Borland compilers like Borland Turbo C 3.0 for DOS attempt at keeping the size of a program compact by using the smaller versions of the scanf function if the program does not use floating point values. However, these compilers get fooled if the floating point values are in an array of structures (as in Program 9-16). The problem can be solved by adding the following lines of code:

```
#include<math.h>
float dummy=cos(0.0); //This statement is an executable statement and should not be placed in the global scope. It should be placed in the local scope after the non-executable statements.
```

The piece of code in Program 9-17 illustrates the usage of the above dummy statement to rectify the problem of the scanf function in Borland Turbo C 3.0 or other older compilers:

| Line | Prog 9-17.c | Output window (Borland Turbo C 3.0) |
|---|---|---|
| 1 | //Array of structures | Enter the information of book: |
| 2 | #include<stdio.h> | Enter the title of the book: The law and the lawyer |
| 3 | #include<conio.h> | Enter the author's name: M K Gandhi |
| 4 | #include<math.h> | Enter the number of pages in the book: 200 |
| 5 | #define MAXBOOKS 10 | Enter the price of the book: 25 |
| 6 | struct book | Do you want to enter more(Y/N): Y |
| 7 | { | Enter the information of book 2: |
| 8 | char title[30]; | Enter the title of the book: Rise and fall of great powers |
| 9 | char author[30]; | Enter the author's name: Paul Kennedy |
| 10 | int pages; | Enter the number of pages in the book: 250 |
| 11 | float price; | Enter the price of the book: 150 |
| 12 | }; | Do you want to enter more(Y/N): N |
| 13 | main() | |
| 14 | { | |
| 15 | struct book library[MAXBOOKS]; | Following are the books in the library: |

```
int count=0,i;
char ch;
float dummy=cos(0.0);
while(1)
{
    printf("\nEnter the information of book %d\n",count+1);
    printf("Enter the title of the book\n");
    gets(library[count].title);
    printf("Enter the author's name\n");
    gets(library[count].author);
    printf("Enter the number of pages in the book\n");
    scanf("%d",&library[count].pages);
    printf("Enter the price of the book\n");
    scanf("%f",&library[count].price);
    flushall();
    count++;
    if(count==MAXBOOKS)
    {
        printf("Capacity full\n");
        break;
    }
    else
    {
        printf("Do you want to enter more(Y/N)\n");
        ch=getche();
        printf("\n");
        if(ch=='y'||ch=='Y')
            continue;
        else
            break;
    }
}
printf("\nFollowing are the books in the library\n");
for(i=0;i<count;++i)
{
    printf("%s by %s: %d pages is of Rs. %6.2f\n",library[i].title,library[i].author,library[i].pages,library[i].price);
}
}
}
}
```

The law and the lawyer by M K Gandhi: 200 pages is of Rs. 125.00
Rise and fall of great powers by Paul Kennedy, 250 pages is of Rs. 150.00

Remarks: • The dummy statement float dummy=cos(0.0); is used to load the floating point version of the scanf function. • Addition of this statement removes the problem of the scanf function associated with the usage of floating point values in an array of structures in older compilers like Borland Turbo C 3.0

### Program 9-17 | A program that solves the problem of the scanf function associated with the usage of floating values in an array of structures in older compilers like Borland Turbo C 3.0

## 9.5 Structures within a Structure (Nested Structures)

A structure can be nested within another structure. Nested structures are used to create complex data types. Consider the example of structure type phonebook_entry created in Table 9.2(c). A record in a phone book consists of the fields: name of a person and his mobile number. The field 'name of a person' is a composite field that further consists of a person's first name and his last name. To construct such a type, which consists of composite fields, nested structures are used. The program segment in Program 9-18 illustrates the use of nested structures.

| Line | Prog 9-18.c | Output window |
| :--- | :--- | :--- |
| 1 | //Nested structures | Enter the details of the first person: |
| 2 | #include<stdio.h> | Enter the first name of the person: Parul |
| 3 | #include<conio.h> | Enter the last name of the person: Sood |
| 4 | struct name | Enter the mobile number: 9882687681 |
| 5 | { | Enter the details of the second person: |
| 6 | char first_name[20]; | Enter the first name of the person: Rajni |
| 7 | char last_name[20]; | Enter the last name of the person: Bansal |
| 8 | }; | Enter the mobile number: 9412345890 |
| 9 | struct phonebook_entry | Records in the phone book are: |
| 10 | { | ---------------------------------------- |
| 11 | struct name person_name; | Parul Sood : 9882687681 |
| 12 | char mobile_no[15]; | Rajni Bansal: 9412345890 |
| 13 | }; | Remark: |
| 14 | main() | • As the structure member person_name |
| 15 | { | is of type struct name, the dot operator |
| 16 | struct phonebook_entry p1,p2; | is applied twice to access its members |
| 17 | printf("Enter the details of the first person.\n"); | (as shown in line numbers 35-38) |
| 18 | printf("Enter the first name of the person.\n"); | |
| 19 | gets(p1.person_name.first_name); | |
| 20 | printf("Enter the last name of the person.\n"); | |
| 21 | gets(p1.person_name.last_name); | |
| 22 | printf("Enter the mobile number.\n"); | |
| 23 | gets(p1.mobile_no); | |
| 24 | | |
| 25 | printf("Enter the details of the second person.\n"); | |
| 26 | printf("Enter the first name of the person.\n"); | |
| 27 | gets(p2.person_name.first_name); | |
| 28 | printf("Enter the last name of the person.\n"); | |
| 29 | gets(p2.person_name.last_name); | |
| 30 | printf("Enter the mobile number.\n"); | |
| 31 | gets(p2.mobile_no); | |
| 32 | | |
| 33 | printf("\nRecords in the phone book are.\n"); | |
| 34 | printf("----------------------------------------\n"); | |
| 35 | printf("%s %s:%s\n\t%s\n\t%s\n\t%s\n\t%s\n", p1.person_name.first_name, | |
| 36 | p1.person_name.last_name, p1.mobile_no, | |
| 37 | p1.person_name.first_name, p1.person_name.last_name, | |
| 38 | p2.person_name.last_name, p2.mobile_no); | |
| 39 | } | |

### Program 9-18 | A program that illustrates the use of nested structures

The important points about nested structures are as follows:

- 1. The nested structures contain the members of other structure types. The structure types used in the structure definition should be complete.
