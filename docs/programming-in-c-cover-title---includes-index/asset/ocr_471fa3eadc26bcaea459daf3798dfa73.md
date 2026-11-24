Program 2 | Develop a phonebook application. It should be able to store, modify and list entries present in the phonebook. A phonebook entry consists of the name of a person and his contact information. The name of a person consists of his first name and family name. The contact information consists of the landline number and the mobile number of the person

```
Line | PE 9-2.c
1 #include<stdio.h>
2 #include<string.h>
3 #include<stdlib.h>
4 #include<conio.h>
5 typedef struct name //<<Definition of struct type name
6 {
7 char fname[20];
8 char lname[20];
9 }NAM; //<<struct type name is aliased as NAM
10 typedef struct contact //<< Definition of struct type contact
11 {
12 char landline[2];
13 char mobile[2];
14 }CON; //<<struct type contact is aliased as CON
15 typedef struct phonentry //<<Definition of struct type phonentry
16 {
17 NAM name;
18 CON contact;
19 }PENT; //<<struct type phonentry is aliased as PENT
20 void printmenu() //<<Function printmenu prints various options
21 {
22 printf("*********************************************\n");
23 printf("1.Press 1 to add records in phone book\n");
24 printf("2.Press 2 to delete a record\n");
25 printf("3.Press 3 to list available records\n");
26 printf("4.Press 4 to search a record\n");
27 printf("5.Press 5 to exit\n");
28 printf("*********************************************\n");
29 }
30 void addrrecord(PENT book[], int * count) //<<Function addrrecord adds a record in phone book and increments the count
31 {
32 char ch;
33 clrscr();
34 printf("*********************************************\n");
35 printf(" ADD RECORDS\n");
36 printf("*********************************************\n");
37 printf("Enter the first name of the person\n");
38 gets(book[*count].name.fname);
39 printf("Enter the last name of the person\n");
40 gets(book[*count].name.lname);
41 printf("Enter the landline number\n");
42 gets(book[*count].contact.landline);
43 printf("Enter the mobile number\n");
44 gets(book[*count].contact.mobile);
45 (*count)++;
```