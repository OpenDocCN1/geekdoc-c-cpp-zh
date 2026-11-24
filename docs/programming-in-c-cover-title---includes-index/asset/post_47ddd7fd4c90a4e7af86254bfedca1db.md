

| Line | Prog 10-12.c | Output window |
|------|--------------|---------------|
| 9 | fp=fopen("abc.txt","w"); | • The successful execution of the function fputs returns a non-negative value |
| 10 | if(fp==NULL) | • The value returned by the function fputs is printed by the statement in line number 19 |
| 11 | { | |
| 12 | printf("Unable to create the file \n"); | |
| 13 | getch(); | |
| 14 | exit(); | |
| 15 | } | |
| 16 | else | |
| 17 | { | |
| 18 | i=fputs("Hello Readers", fp); | |
| 19 | printf("The value returned by the function fputs is %d\n", i); | |
| 20 | } | |
| 21 | fclose(fp); | |
| 22 | } | |

Program 10-12 | A program that illustrates the use of the function fputs

## 10.4.9 Formatted Input

The function fscanf is used to read formatted input from a stream like the function scanf is used to read formatted input from the keyboard (i.e. the stream stdin). The function fscanf is declared in the header file stdio.h as:

```c
int fscanf(FILE *stream, char *format, ...);
```

The important points about the usage of the function fscanf are as follows:

- 1. The function fscanf reads input from the stream pointed to by the argument stream.
- 2. The input will be taken according to the format specifiers present in the format string pointed to by the argument format.
- 3. The arguments of the fscanf function following the format string should denote l-values.
- 4. The function fscanf can be used to read string from a file by using %s specifier. All the rules discussed in Section 6.4 for reading strings using the scanf function are applicable.
- 5. The function fscanf returns EOF if an error occurs before the first item is read. Otherwise, it returns the number of items successfully read.

## 10.4.10 Formatted Output

The function fprintf is used to write output to a stream like the function printf is used to write output to the screen (i.e. the stream stdout). The function fprintf is declared in the header file stdio.h as:

```c
int fprintf(FILE *stream, char *format, ...);
```

The important points about the usage of the function fprintf are as follows:

- 1. The function fprintf writes the output to the stream pointed to by the argument stream.
- 2. The values of the arguments present after the format string pointed to by the argument format, will be written to the stream according to the format specifiers present in the format string.
- 3. On successful execution, the function fprintf returns the number of characters written to the stream. On error, it returns a negative value.

Program 10-13 provides a solution to the following problem and illustrates the use of the functions fprintf and fscanf.

The number of students present in a class and the marks secured by them in computing end-term examination is present in a file named marks.txt. The number of students and their marks are line separated (i.e. number of students are written in the first line and their marks are written in the next line). The marks of students are blank space separated. Sort the marks of the students and write the sorted list in the file at the end.

| Line | Prog 10-13.c | marks.txt (before the execution of the program) |
|------|--------------|-------------------------------------------------|
| 1 | //The functions fscanf and fprintf | 10 |
| 2 | #include<stdio.h> | 23 12 89 73 46 55 62 90 78 67 |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | marks.txt (after the execution of the program) |
| 5 | #include<conio.h> | 10 |
| 6 | main() | 23 12 89 73 46 55 62 90 78 67 |
| 7 | { | List of marks in sorted order is: |
| 8 | int i, j, min, temp; | 12 22 23 45 65 67 73 78 88 90 |
| 9 | for(i=0;i<=noe-1;++i) | |
| 10 | { | Remarks: |
| 11 | min=i; | • The file marks.txt is opened in read mode |
| 12 | for(j=i+1;j<=noe;++j) | • The function fscanf in line number 33 reads the number of entries present in the file |
| 13 | if(num[j]<num[min]) | • The iterative use of the fscanf function in line number 35 reads all the entries into the array num |
| 14 | min=j; | • The function selectionsort is used to sort all the elements of the array |
| 15 | { | • In line number 36 the file is closed and in line number 38 it is reopened in the append mode |
| 16 | temp=num[min]; | • The iterative use of the function fprintf in line number 47 appends the elements of the sorted array num to the file |
| 17 | num[min]=num[j]; | • Note that instead of closing the file and then reopening it again in the append mode, it can initially be opened in the "r+" mode for reading and writing |
| 18 | num[j]=temp; | |
| 19 | } | |
| 20 | } | |
| 21 | main() | |
| 22 | { | |
| 23 | FILE *fp; | |
| 24 | char str[50],*p; | |
| 25 | int i, noe, num[50]; | |
| 26 | fp=fopen("marks.txt","r+"); | |
| 27 | if(fp==NULL) | |
| 28 | { | |
| 29 | printf("Unable to open the file\n"); | |
| 30 | getch(); | |
| 31 | exit(0); | |
| 32 | } | |
| 33 | fscanf(fp,"%d",&noe); | |
| 34 | for(i=0;i<=noe-1;++i) | |
| 35 | fscanf(fp,"%d",&num[i]); | |
| 36 | fclose(fp); | |
| 37 | selectionsort(num, noe); | |
| 38 | fp=fopen("marks.txt","a"); | |
| 39 | if(fp==NULL) | |
| 40 | { | |
| 41 | printf("Problem in accessing the file\n"); | |

| Line | Prog 10-13.c |
|------|--------------|
| 42 | printf("Unable to continue"); |
| 43 | exit(0); |
| 44 | } |
| 45 | printf("List of marks in sorted order is\n"); |
| 46 | for(i=0;i<noe;i++) |
| 47 | fprintf(fp,"%d ",num[i]); |
| 48 | fclose(fp); |
| 49 | } |

Program 10-13 | A program that illustrates the use of the functions fscanf and fprintf

## 10.4.11 Block Input

Binary files as well as text files can be efficiently read by using block input, which reads data in terms of fixed size blocks instead of reading it by characters or by lines. The block input can be done by using the function fread. The function fread is declared in the header file stdio.h as:

```c
size_t fread(void *data, size_t size, size_t n, FILE *stream);
```

The important points about the usage of the function fread are as follows:

- 1. The function fread reads up to n elements of size size into the memory block (i.e. array) pointed to by the argument data from the stream pointed to by the argument stream.
- 2. The function fread returns the number of elements read successfully, which may be less than n if a read error occurs or if end of file (i.e. EOF) is encountered.
- 3. If the argument size or n is zero (i.e. no data are to be read), the function returns zero, and the contents of the block and the state of the stream remain unchanged.

## 10.4.12 Block Output

Fixed size blocks of data can be written to a stream by using the function fwrite. The function fwrite is declared in the header file stdio.h as:

```c
size_t fwrite(void *ptr, size_t size, size_t n, FILE *stream);
```

The important points about the usage of the function fwrite are as follows:

- 1. The function fwrite writes up to n elements of size size from the memory block (i.e. array) pointed to by the argument data to the stream pointed to by the argument stream.
- 2. The function fwrite returns the number of elements successfully written, which may be less than n only if a write error occurs.
- 3. If the argument size or n is zero (i.e. no data is to be written), the function returns zero, and the state of the stream remains unchanged.

The piece of code in Program 10-14 illustrates the use of the functions fread and fwrite to perform block input and output.

| Line | Prog 10-14.c | Output window |
|------|--------------|---------------|
| 1 | //Use of fread and fwrite functions | Enter the details of a person: |
| 2 | #include<stdio.h> | Enter the first name of the person: Jane |
| 3 | #include<conio.h> | Enter the last name of the person: Ramon |
| 4 | #include<stdlib.h> | Enter the mobile number: 988700323 |
| 5 | struct name | Do you want to enter more records(Y/N) Y |

```c
{
  char first_name[20];
  char last_name[20];
};
struct phonebook_entry
{
  struct name person_name;
  char mobile_no[15];
};
main()
{
  FILE *fp;
  char ch;
  struct phonebook_entry p;
  fp=fopen("phonebook.txt","wb+");
  if(fp==NULL)
  {
    printf("\nSome problem occurred\n");
    printf("\nUnable to continue\n");
    exit();
  }
  while(1)
  {
    printf("\nEnter the details of a person\n");
    printf("\nEnter the first name of the person:\t");
    gets(p.person_name.first_name);
    printf("\nEnter the last name of the person:\t");
    gets(p.person_name.last_name);
    printf("\nEnter the mobile number:\t");
  gets(p.mobile_no);
  fwrite(&p,sizeof(p),1,fp);
  printf("\nDo you want to enter more records(Y/N)\t");
  scanf("%c",&ch);
  fflush(stdin);
  if(ch=='Y' || ch=='y')
    break;
  }
  rewind(fp);
  printf("\n\n\nPhonebook entries present in file are:\n");
  printf("%-20s %-20s %-15s\n","First Name","Last Name","Mobile \nNumber:");
  printf("---------------------------------------------------------------\n");
  while(!feof(fp))
  {
    fread(&p,sizeof(p),1,fp);
    if(feof(fp))
      break;
  else
```

Enter the first name of the person: Sandoor
Enter the last name of the person: Fekete
Enter the mobile number: 9889900099
Do you want to enter more records(Y/N) N

Phonebook entries present in the file are:
First Name   Last Name   Mobile Number
Jane         Ramon       99887700323
Sandoor      Fekete      9889900099

- Remarks:
- The function call fflush(stdin) is used to flush the buffer associated with the stream stdin
- Refer section 10.4.13 for a description on the function fflush

