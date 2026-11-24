
This would close the file associated with the FILE pointer file_pointer. Look at the following segment of a program.

```
FILE *p1, *p2;
p1 = fopen("INPUT", "w");
p2 = fopen("OUTPUT", "w");
...
fclose(p1);
fclose(p2);
```

This program opens two files and closes them after all operations on them are complete. Once a file is closed, its file pointer can be reused for another file.

As a matter of fact all files are closed automatically whenever a program terminates normally. However, closing a file as soon as you are done with it is a good programming habit.

## 12.4 INPUT/OUTPUT OPERATIONS ON FILES

Once a file is opened, reading out of or writing to it is accomplished using standard I/O routines that are listed in Table 12.1.

### The getc and putc Functions

The simplest file I/O functions are getc and putc. These are analogous to getchar and putchar functions and handle one character at a time. Assume that a file is opened with mode w and file pointer fp1. Then, the statement

```
putc(c, fp1);
```

writes the character contained in the character variable c to the file associated with FILE pointer fp1. Similarly, getc is used to read a character from a file that has been opened in read mode. For example, the statement

```
c = getc(fp2);
```

would read a character from the file whose file pointer is fp2.

The file pointer moves by one character position for every operation of getc or putc. The getc will return an end-of-file marker EOF, when end of the file has been reached. Therefore, the reading should be terminated when EOF is encountered.

Example 12.1: Write a program to read data from the keyboard, write it to a file called INPUT, again read the same data from the INPUT file, and display it on the screen.

A program and the related input and output data are shown in Fig 12.1. We enter the input data via the keyboard and the program writes it, character by character, to the file INPUT. The end of the data is indicated by entering an EOF character, which is control-Z in the reference system. (This may be control-D in other systems.) The file INPUT is closed at this signal.

```
#include <stdio.h>
main()
{
    FILE *f1;
    char c;
    printf("Data Input\n\n");
    /* Open the file INPUT */
    f1 = fopen("INPUT", "w");
    /* Get a character from keyboard */
    while((c=getchar()) != EOF)
    /* Write a character to INPUT */
    putc(c,f1);
    /* Close the file INPUT */
    fclose(f1);
    printf("\nData Output\n\n");
    /* Reopen the file INPUT */
    f1 = fopen("INPUT", "r");
    /* Read a character from INPUT*/
    while((c=getc(f1)) != EOF)
    /* Display character on screen */
    printf("%c",c);
    /* Close the file INPUT */
    fclose(f1);
}
```

### Output

Data Input
This is a program to test the file handling features on this system-Z
Data Output
This is a program to test the file handling features on this system

Fig. 12.1 Character oriented read/write operations on a file

### The getw and putw Functions

The getw and putw are integer-oriented functions. They are similar to the getc and putc functions and are used to read and write integer values. These functions would be useful when we deal with only integer data. The general forms of getw and putw are:

```
putw(integer, fp);
getw(fp);
```

Example 12.2 illustrates the use of putw and getw functions.

Example 12.2 A file named DATA contains a series of integer numbers. Code a program to read these numbers and then write all 'odd' numbers to a file to be called ODD and all 'even' numbers to a file to be called EVEN.

The program is shown in Fig. 12.2. It uses three files simultaneously and therefore, we need to define three-file pointers f1, f2 and f3.

First, the DATA file containing integer values is created. The integer values are read from the terminal and are written to the file DATA with the help of the statement

```
putw(number, f1);
```

Notice that when we type -1, the reading is terminated and the file is closed. The next step is to open all the three files, DATA for reading, ODD and EVEN for writing. The contents of DATA file are read, integer by integer, by the function getw(f1) and written to ODD or EVEN file after an appropriate test. That the statement

```
(number = getw(f1)) == EOF
```

reads a value, assigns the same to number, and then tests for the end-of-file mark.

Finally, the program displays the contents of ODD and EVEN files. It is important to note that the files ODD and EVEN opened for writing are closed before they are reopened for reading.

```
Program
#include <stdio.h>
main()
{
    FILE *f1, *f2, *f3;
    int number, i;
    printf("Contents of DATA file\n\n");

    f1 = fopen("DATA", "w"); /* Create DATA file */
    for(i = 1; i <= 30; i++)
    {
        scanf("%d", &number);
        if(number == -1) break;
        putw(number, f1);
    }
    fclose(f1);

    f1 = fopen("DATA", "r");
    f2 = fopen("ODD", "w");
    f3 = fopen("EVEN", "w");
    /* Read from DATA file */
    while((number = getw(f1)) != EOF)
    {
        if(number % 2 == 0)
            putw(number, f3); /* Write to EVEN file */
        else
            putw(number, f2); /* Write to ODD file */
    }
    fclose(f1);
    fclose(f2);
    fclose(f3);

    f2 = fopen("ODD", "r");
    f3 = fopen("EVEN", "r");
    printf("\n\nContents of ODD file\n\n");
    while((number = getw(f2)) != EOF)
        printf("%4d", number);
    printf("\n\nContents of EVEN file\n\n");
    while((number = getw(f3)) != EOF)
        printf("%4d", number);
    fclose(f2);
    fclose(f3);
}
```

### Output

Contents of DATA file
111 222 333 444 555 666 777 888 999 000 121 232 343 454 565 -1

Contents of ODD file
111 333 555 777 999 121 343 565

Contents of EVEN file
222 444 666 888 0 232 454

### Fig. 12.2 Operations on integer data.

### The fprintf and fscanf Functions

So far, we have seen functions, that can handle only one character or integer at a time. Most compilers support two other functions, namely fprintf and fscanf, that can handle a group of mixed data simultaneously.

The functions fprintf and fscanf perform I/O operations that are identical to the family of printf and scanf functions, except of course that they work on files. The first argument of these functions is a file pointer which specifies the file to be used. The general format of fprintf is

```
fprintf(fp, "control string", list);
```

where fp is a file pointer associated with a file that has been opened for writing. The control string contains output specifications for the items in the list. The list may include variable, constants and strings. Example:

```
fprintf(f1, "%s %d %f", name, age, 7.5);
```

Here, name is an array variable of type char and age is an int variable. The general format of fscanf is

```
fscanf(fp, "control string", list);
```

This statement would cause the reading of the items in the list from the file specified by fp according to the specifications contained in the control string. Example:

```
fscanf(f2, "%s %d", item, &quantity);
```

Like scanf, fscanf also returns the number of items that are successfully read. When the end of file is reached, it returns the value EOF.

Example 12.3 Write a program to open a file named INVENTORY and store it in the following data:

| Item name | Number | Price | Quantity |
|-----------|--------|-------|----------|
| AAA-1     | 111    | 17.50 | 115      |
| BBB-2     | 125    | 36.00 | 75       |
| C-3       | 247    | 31.75 | 104      |

Extend the program to read this data from the file INVENTORY and display the inventory table with the value of each item.

The program is given in Fig. 12.3. The filename INVENTORY is supplied through the keyboard. Data is read using the function fscanf from the file stdin, which refers to the keyboard and it is then written to the file that is being pointed to by the file pointer fp. Remember that the file pointer fp points to the file INVENTORY.

After closing the file INVENTORY, it is again reopened for reading. The data from the file, along with the item values are written to the file stdout, which refers to the screen. While reading from a file, care should be taken to use the same format specifications with which the contents have been written to the file.

```
Program
#include <stdio.h>
main()
{
    FILE *fp;
    int number, quantity, i;
    float price, value;
    char item[10], filename[10];
    printf("Enter file name\n");
    scanf("%s", filename);
    fp = fopen(filename, "w");
    printf("Input Inventory data\n\n");
    printf("Item Name Number Price Quantity\n");
    for(i = 1; i <= 3; i++)
    {
        fscanf(stdin, "%s %d %f %d", item, &number, &price, &quantity);
        fprintf(fp, "%s %d %f %d", item, number, price, quantity);
    }
    fclose(fp);
    fprintf(stdout, "\n\n");
    fp = fopen(filename, "r");
    printf("Item name Number Price Quantity Value\n");
    for(i = 1; i <= 3; i++)
    {
        fscanf(fp, "%s %d %f %d", &item, &number, &price, &quantity);
        value = price * quantity;
        fprintf(stdout, "%-8s %7d %8.2f %8d %11.2f\n", item, number, price, quantity, value);
    }
    fclose(fp);
}
```
