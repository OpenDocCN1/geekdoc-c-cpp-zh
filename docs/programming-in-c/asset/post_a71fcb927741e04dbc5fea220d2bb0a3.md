
```c
if(ret==EOF)
{
    onscrno=0;
    continue;
}
ori=strlwr(empl.name);
if(strcmp(sear,ori)==0)
{
    clrscr();
    printf("\nEmployee Name :%s\n",empl.name);
    printf("Employee Code :%s\n",empl.code);
    printf("Date of Birth :%s\n",empl.dob);
    printf("Qualification :%s\n",empl.qual);
    strcpy(yob,"19");
    strncat(yob,empl.dob+6,2);
    yob[4]=0;
    nyob=atoi(yob);
    age = today.da_year - nyob;
    printf("Age Of Employee :%d\n",age);
    getch();
    onscrno=0;
    llfound=1;
}
fclose(fp);
if(!llfound)
{
    printf("\n%s Not found in emp.dat\n",nam);
    getch();
}
return(0);
}
```

```
Result of program on age calculation executed on 01/12/1999
Employee Name :saravanan
Employee Code :06
Date of Birth :02/06/63
Qualification :MBA
Age of Employee :36
```

#include <dos.h> is included. Look at the online help and see what it does. You will find that it defines various constants and declarations needed for DOS and 8086 specific calls. We can use it to get the system date to calculate the age of the employee. After the system date is confirmed, the menu appears. If you choose 1, it calls create_emp and asks for the number of employees. Then it accepts the records of a specified number of employees. The employee record is a structure.

After creating the records, you can opt to calculate the employees' ages by entering 2. This invokes the function calc_age. The function asks for the name of employee it must search for. If the name matches, the age will be calculated and displayed. The records are written in append mode, so you won't lose the records. Note that the structures are written to the file using fprintf and read from the file using fscanf. Note also that date is a structure with three members da_day, da_mon, da_year.

This example has demonstrated that structures can be written to a file.

## SUMMARY

In real life, the data has to be stored in files, because a large volume of data will be handled. Therefore it is important to learn how files are handled. C provides an easy way of accessing files. A pointer to the FILE has to be assigned for each file which is to be opened, to facilitate handling them. The files are to be opened in one of the modes such as read, write or append specifically. After the operation is over the file has to be closed using fclose. The file opening for reading or writing cannot be assumed to take place correctly at all times. Therefore suitable error statements are to be included in the program, and the file can be read one character at a time using the fgetc and fscanf commands. Similarly one character at a time can be written to a file using the fputc, fprintf commands. Lines can be read using fgets and written using fputs. The file copy can be implemented using a command line function. This will help in copying files at the command prompt. The first argument will be the executable file name followed by the source file and target file. There are vital differences between writing and reading in the default text mode and binary mode. The binary mode is preferred over the text mode for large applications involving digits. Two utilities were developed, one for searching for a given string in a document file and another for creating a personal file of Employees.

## REVIEW QUESTIONS

- 1. Say true or false:
  - (a) Keyboard is the standard input device.
  - (b) FILE is a typedef statement in the library function < stdio.h>
  - (c) If you are opening 2 files simultaneously you need 3 file pointers.
  - (d) Files opened in the read mode ("r"), can be used for writing.
  - (e) If file open is successful, then NULL is returned.
  - (f) getc writes one character at a time.
  - (g) An array of structures can be written to a file.
  - (h) getc and putc are formatted I/O functions.
  - (i) Command line arguments can be used under the Windows operating system.
  - (j) argc has to be 2 for file copy program involving 2 files.
  - (k) Any number of lines can be read by a single execution of fgets.
  - (l) Text files represent integers with 2 characters.
  - (m) Text files are better for storing digits.
  - (n) You have to specify a buffer name for both fprintf and fscanf.
  - (o) The buffer specifier should be inserted after the list of variables.
  - (p) The syntax of fprintf is similar to that of sprintf.
  - (q) fclose causes the buffer to be emptied.
  - (r) stderr is a standard error function with a prototype in < stdio.h>.
  - (s) EOF returns a special character.
  - (t) Only one file can remain open at any point of time.

- 2. State what the following programs do.

```
(a) #include <stdio.h>
int main()
{
    int alpha,i;
    FILE *fp;
    fp=fopen("ss.doc","wb");
    if(fp==NULL)
        printf("could not open file\n");
    else
    {
        for (i=0; i<99; i++)
            fprintf(fp," %d", 100);
        fclose (fp);
        /*now read the contents*/
        fp=fopen ("ss.doc","rb");
        for (i=0; i<100; i++)
        {
            fscanf(fp,"%d", &alpha);
            printf( " %d", alpha);
        }
        fclose (fp);
    }
}
```

```
(b) #include <stdio.h>
int main()
{
    int alpha;
    FILE *fr, *fw, *fa;
    fr=fopen("ss.doc","r");
    fa=fopen("as.doc","a");
    do
    {
        alpha=fgetc(fr);
        fputc(alpha, fa);
        putchar(alpha);
    }while(alpha!=EOF);
    fclose (fr);
    fclose (fa);
}
```

```
(c) #include <stdio.h>
#include<string.h>
int main()
{
    int i;
    char alpha[80];
    FILE *fr,*fw;
    fw=fopen ("ws.doc","wb");
    for(i=0; i<3; i++)
    {
    printf("Enter a line up to 80 characters\n");
    gets (alpha);
    fputs (alpha, fw);
    }
    fclose (fw);
    fr=fopen ("ws.doc", "rb");
    while (fgets (alpha, 40, fr) !=NULL)
    {
    puts (alpha);
    fclose (fr);
    }
}
```

3. Extend the personal file of employees for the following:

- (a) to modify employee record
- (b) to delete employee records
- (c) to sort employee records on their name
- (d) to maintain a leave record for each employee
- (e) to calculate the superannuation of each employee

## CHAPTER 17
C Preprocessor

### Chapter Objectives

In this chapter we will learn the following:

- #Include directive
- #Define – Macro
- #Undef
- Conditional compilation directives

In all the program examples seen so far, certain files were included before the main function. These are the header files for library functions such as scanf, printf, gets, strlen, etc. They are provided by “C” language for ease of programming. They are standard library functions. This will reduce programming efforts as well as faults in the program segments commonly used by programmers. The library functions are included in the program during “pre-processing”. The word “Pre-processor” means that processing is carried out before the compilation of the program written by us. We have quite often used #include and #define. The former includes the contents of files such as <stdio.h> during compilation, while #define replaces the symbolic name with actual values before actual compilation. Thus pre-processing is nothing but the operations or processing carried out before actually processing a program. Let us see in details the various pre-processor directives used in “C”.

### #INCLUDE DIRECTIVE

The file following the #include statement is to be included in the program. For instance, when we use standard library function printf() we include <stdio.h>. The file stdio.h contains the declarations or the prototype for the printf() function. Now that we know function and function prototypes it is easy for us to visualize. The library functions may be elsewhere. The header file contains prototypes for one or more library functions. For instance, stdio contains prototypes for scanf(), printf, getchar, putchar etc., with one function corresponding to each one of them. But for the `include` statement, the compiler would not have recognized `printf`. Therefore the contents of the `printf()` function are to be included in our program file before actual compilation.

We can write this in the following forms:

```
#include <filename>
#include "filename"
```

Such lines will be replaced by the contents of the file before compilation. The file may be in the user area or may be in the header file. If the right specifications for the filename are given the system will find the file and include it. If we write the include statement as `#include <stdio.h>` or `#include <prg.cpp>`, the system looks for the file only in the specified directories, namely h and cpp respectively. On the other hand, if we specify `#include "stdio.h"` or `#include "prg.cpp"`, the system would look for the file in the current directory as well as the specified list of directories.

The statement `#include` is not only applicable to library functions and their prototypes, but also applicable to programmer developed files. If there is a large program file, it can be divided function-wise and stored in different files. All these files are to be included in the file containing `main()` by using `#include`. `#include` is a directive or pre-processor directive to the compiler. Programmers can also combine all function declarations, definitions, variable declaration etc. in case of a large program file in a separate file, which can be included in every file containing part of the program.

### #DEFINE - MACRO

We have used this kind of statement a number of times to increase the flexibility of programming. The syntax is as given below:

```
#define symbolic_name replacement_constant
```

Eg. #define MAX 10

Wherever MAX is found, the compiler will replace it as 10. This may also happen before the program is actually compiled, and such statements are also called macros or macro definitions. MAX is called a macro template and 10, its corresponding macro expansion. We know the rules of macro definition:

- (a) No semicolon at the end of the statement
- (b) a macro template is usually written in capital letters for ease of identification
- (c) no commas in between.

The advantages of such macro definitions are clear:

- (i) No accidental change of constants
- (ii) If a constant occurs at a number of places like the size of an array, the rate of interest etc, and if we want to increase the size of the array or in the other case, the rate of interest later, then we would need to makes change at a number of places in the program code. Using macros, simplifies the procedure, as a change carried at the top would be reflected throughout the program.

We can use macros for substituting complex statements such as those given below:

```
#define INPUT(a) scanf("%f", &a);
```
