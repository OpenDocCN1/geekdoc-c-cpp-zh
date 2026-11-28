

numbers of positive and negative values in the matrix. The function should return the number of values equal to zero.

- Matrix kazaam. This function should take in one argument, a matrix. It should return a second (new) matrix that is a copy of the first, but with all positive entries multiplied by 2, and all negative entries multiplied by -3. It should return the number of original values that were negative. The input matrix should not be changed.

## 15. Write a program that provides a simple spreadsheet

The program should allow the user to enter numeric values, text, or formulas into any cell. As new data is entered, the spreadsheet should be updated and redisplayed. The program should run until the user quits.

The maximum size of the spreadsheet should be 9 x 9 cells. Rows should be labeled with numbers, starting from 1, and columns should be labeled with letters, starting from A. Cells should be referenced by a letter number pair, with no space or symbol between; for example, E9. Lowercase and uppercase letters to reference cells are allowed and must be recognized.

The program cannot prompt what type of entry is being made into a cell. It should prompt only for an input. If the user types data consisting only of numeric values, for example 4.53, then the program must recognize that input as a number. All numbers should be considered real numbers. If the user types input describing a formula (discussed below), then the program must recognize that input as a formula. Everything else defaults to text.

The display of the spreadsheet should be aligned in an easy-to-read 9 x 9 grid. If text entries or other displayed content go beyond the given display size, the display should be truncated. When entering a new input for a cell, the program must display the old (previous) input.

Optional: include formulas in the program. Formulas are of the form =AVERAGE(A2,A5). This formula would return the average value from the four cells A2, A3, A4, and A5. Three formulas are required: AVERAGE, SUM, and RANGE. RANGE should return the difference between the largest and smallest value in the input. SUM should return the cumulative total. The input must be a horizontal or vertical 1D range of cells, described by the end points. The formula should compute a result using only values within the given range of cells; it should ignore empty cells and those containing text or another formula. If there are no values within the given range of cells, the result should default to zero.

## Input/Output

In order to do something interesting, most programs have to get input from somewhere and send output to somewhere. This is commonly called input/output, or I/O for short. There are several different situations in which I/O occurs. User I/O involves interactions between a program and a user, typically through a keyboard and display. File I/O involves interactions between a program and the file storage system. Device I/O involves interactions between a program and a piece of hardware, such as a sensor or peripheral component. Regardless of the particular situation, all these I/O transactions make use of a similar set of concepts. These concepts include streams, buffers, pipes, file attributes and functions, and device drivers. The goal of this chapter is to introduce the reader to these concepts.

It is assumed that the reader is familiar with basic user I/O, such as reading input from a keyboard and printing text to a terminal display. The reader is likely also familiar with basic file I/O, such as reading and writing text to a file. It is common for a student to first learn text-based I/O; unfortunately, this can bias the student toward thinking of all I/O as text-based. The goal of this chapter is to provide a broader picture into the aspects of generic I/O. It is important to remember that text is only one type of data. When considering generic I/O, we should remember to think of the data as raw bytes. It is up to the sender or receiver of the data to interpret the bytes.

### 5.1 • Streams

An I/O transaction occurs when a program receives bytes from a source or sends bytes to a destination. Example sources that send bytes to a program include a keyboard, mouse, file, and sensor. Example destinations to which a program sends bytes include a display, file, printer, and actuator. Programs can also send bytes to other programs, acting as sources or destinations.

Most modern operating systems, including Unix, use the stream model to control I/O. In this model, any input or output transaction can be viewed as a flow of bytes from a source to a destination. The flow of bytes is commonly referred to as a stream. The operating system creates and manages streams based upon the function calls made by the program. The program has some control over how the stream is operated, but in general it is managed by the operating system.

An I/O connection can be established using the fopen() function. For example, consider the following code:

```
FILE *fpt;
fpt=fopen("output.txt","w");
fprintf(fpt,"This is a test.");
fclose(fpt);
```

Figure 5.1 shows a step-by-step diagram of the process. When fopen() is called, a stream connection is established between the program and the file. When fprintf() is called, bytes are passed along the stream from the program to the file. When fclose() is called, the stream connection is broken. As we will see in Section 5.5, all I/O transactions use streams in the same manner.

### 5.1.1 Transporting Bytes on Streams

There are several functions that can be used to transport bytes on streams. These include the familiar fprintf() and fscanf() functions. For example:

```
#include <stdio.h>
main()
{
FILE *fpt;
fpt=fopen("data.txt","w");
fprintf(fpt,"Fortytwo 42 bytes of data on the wall...");
fclose(fpt);
}
```

![](img/3bfbcfb46d240f555427c57f41220558_149_0.png)

Figure 5.1 The steps in creating, using, and closing a stream.

In this example, bytes are being sent down a stream using the fprintf() function. For the rest of the examples in this section, we will assume that this code has been successfully executed, so that the file data.txt exists and is available for access. For example, consider the following code:

```
#include <stdio.h>
main()
{
FILE *fpt;
char text[80];
fpt=fopen("data.txt","r");
fscanf(fpt,"%s",text);
printf("%s\n",text);
fclose(fpt);
}
```

In this example, bytes are being transported on a stream using the fscanf() function. Assuming this code is stored in a file called demo-fscanf.c, then compiling and executing it would produce the following output:

```
ahover@video> gcc -o demo-fscanf demo-fscanf.c
ahover@video> demo-fscanf
Forty-two
ahover@video>
```

The generic functions for transporting bytes on streams are fread() and fwrite(). The fread() function reads bytes from a source into the program. For example:

```
#include <stdio.h>
main()
{
    FILE *fpt;
    char text[80];
    fpt=fopen("data.txt","r+");
    fread(text,1,15,fpt);
    text[15]=0;
    printf("%s\n",text);
    fclose(fpt);
}
```

Assuming this code is stored in a file called demo-fread.c, then compiling and executing it would produce the following output:

```
ahover@video> gcc -o demo-fread demo-fread.c
ahover@video> demo-fread
FortyTwo 42 byte
ahover@video>
```

The first parameter to the fread() function provides the address at which the received bytes are to be stored. In the above example, the program is storing bytes in the variable text, which is an array of 80 char. The second and third parameters in the fread() function indicate how many bytes are to be received. The parameters adopt the style of an array, indicating the number of cells (the third parameter) and the size in bytes of each cell (the second parameter). In the above example, the program is receiving 15 cells of data, where each cell is 1 byte in size. The fourth parameter in the fread() function is the file pointer to the stream on which bytes are being received.

The fread() function reads bytes from the source regardless of what the bytes represent. Note that in the above example, the value of text[15] had to be set to zero so that the bytes in the array could be interpreted as a string (all strings must end with a NULL byte). The fread() and fwrite() functions do not assume that the bytes being moved represent text. Since they do not perform cleanup or modifying operations to the bytes, they are sometimes referred to as “raw” byte movers. However, this gives an unfortunate connotation as it implies that these functions are doing something sinisterly different than the more familiar fscanf() and fprintf() functions. It is in fact the opposite that is true. The fprintf() and fscanf() functions are actually specialized functions intended to work only with ASCII formatted text data. They manipulate the bytes according to a set of rules for formatting text, before either sending or receiving the bytes on the stream. For example, consider the following code:

