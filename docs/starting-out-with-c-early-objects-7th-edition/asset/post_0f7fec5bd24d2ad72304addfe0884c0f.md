
```
15 }
16 cout << "That's all the information in the file!";
17 getch();
18 return 0;
19 }
```

> **Program Screen Output (Using the same file created by Program 13-17 as input)**
> 
> Here are the people in the file.
> 
> Name: Charlie Master
> Street Address: 1141 N. 6th Street
> City, State, ZIP: Redwood City, CA 94063
> Phone Number: (415) 321-8764
> 
> Strike any key to see the next record.
> 
> Name: Meridith Norrey
> Street Address: 101 W. Lindley Lane
> City, State, ZIP: High Point, NC 27263
> Phone Number: (704) 885-9999
> 
> Strike any key to see the next record.
> 
> Name: Al Katz
> Street Address: 1313 Mockingbird Lane
> City, State, ZIP: Hollywood, CA 90028
> Phone Number: (213) 555-1212
> 
> That's all the information in the file!

> **NOTE:** Structures containing pointers cannot be correctly stored to disk using the techniques of this section. This is because a pointer contains a memory address, not the data itself. A subsequent run of the program, it cannot be guaranteed that all program variables will be stored at the same memory locations. String class objects contain hidden pointers, they cannot be a part of a structure that has to be stored.

## Checkpoint

- 1. 13.21 Describe how you set up a C++ program to have multiple files open at the same time.
- 2. 13.22 How would the number 479 be stored in a text file? (Show the character and ASCII code representation.)
- 3. 13.23 Describe the differences between the write member function and the << operator.
- 13.24 What are the purpose of the two arguments needed for the write member function?
- 13.25 What are the purpose of the two arguments needed for the read member function?
- 13.26 Describe the relationship between fields and records.
- 13.27 Assume the following structure declaration exists in a program:

```cpp
struct Invtry
{
   int num;
   char descr[NAME_SIZE];
   double qty;
   double balance;
};

Inventory file;

fstream file("invtry.dat", ios::out | ios::binary);
```

Write a statement that uses the write member function to store the contents of curr in the file.

## 13.8 Random-Access Files

### CONCEPT: Random access means nonsequentially accessing information in a file.

All of the programs created so far in this chapter have performed sequential file access. When a file is opened, the position where reading and/or writing will occur is at the beginning of the file. Data is read from the file, which causes data to be written to the end of the file. If the file is opened for output, the file’s contents are discarded and the file is written to, starting with the first byte. As data is read beginning at the first byte. As the reading or writing continues, the file stream moves sequentially through the file, allowing access sequentially through the file’s contents.

The problem with sequential file access is that in order to read a specific byte from the file, all the bytes that precede it must be read first. For instance, if a program needs information stored at the 100th byte of a file, it will have to read the first 99 bytes to reach it. If you've ever searched for a song on a cassette tape, you know how sequential access works. To find a song, you have to listen to all the songs that come before it, or fast-forward over them. There is no way to instantly jump to this position.

Although sequential access is typical, random access is useful in many circumstances. It can slow a program down tremendously. If the file is very large, locating information buried deep inside it can take a long time. With random access, a program can perform random file access. In random file access, a program can immediately access any piece of data without reading through the preceding bytes. The difference between sequential and random file access is analogous to the difference between a cassette tape and a compact disc. When listening to a CD, there is no need to listen to or fast-forward over unwanted songs. You simply jump to the track that you want to listen to. This is illustrated in Figure 13-5.

## Figure 13-5

![](img/c9f24889fd2f47832bbfd58a740f2229_1366_0.png)

## The seekg and seekp Member Functions

File stream objects have two member functions that are used to move the read/write position to any byte in the file. They are seekg and seekp. The seekg function is used with files opened for input. It moves the file position used for input. It makes sense if you remember that 'g' stands for 'get' and 'p' stands for 'put.' seekp is used with files that you put information into, and seekg is used with files you get information out of.

Here is an example of seekg's usage:

```
$ python seeky.py 100 beg
The first argument is a long integer
representing an offset into the file. This is
the number of bytes you wish to move to. In
this example, 200 is used. (Remember, the 1
suffix forces the compiler to treat the number
as a long integer.) The second argument is
the file's position to byte number 20. (All
numbering starts at 0, so byte number 20 is
actually the 21st byte.)
```

The mode flag specifies where to calculate the offset from. The flag is: beg means the offset is calculated from the beginning of the file. end means the offset is calculated from the end of the file or the current position in the file. Table 13-8 lists the flag for all three of the random-access modes.

## Table 13-8 File Positioning Flags

| Mode Flag | Description |
| :--- | :--- |
| beg | The offset is calculated from the beginning of the file. |
| end | The offset is calculated from the end of the file. |
| cur | The offset is calculated from the current position. |

Table 13-9 shows examples of seekg and seekp using the various mode flags.

## Table 13-9 File Seek Operations

| Statement | How it Affects the Read/Write Position |
|---|---|
| `fseek(fp,10L,SEEK_SET);` | Sets the file position to the 13th byte (byte 12) from the beginning of the file. |
| `fseek(fp,-10L,SEEK_END);` | Sets the write position to the 11th byte (byte 10) from the end of the file. |
| `fseek(fp,120L,SEEK_SET);` | Sets the write position to the 121th byte (byte 120) from the beginning of the file. |
| `fseek(fp,0L,SEEK_END);` | Sets the read position to the 1st byte (byte 0) from the end of the file. |
| `fseek(fp,-10L,SEEK_END);` | Sets the read position to the 10th byte (byte 10) from the end of the file. |
| `fseek(fp,0L,SEEK_SET);` | Sets the read position to the 1st byte (byte 0) from the beginning of the file. |
| `fseek(fp,0L,SEEK_END);` | Sets the read position to the end of the file. |

Notice that some of the examples in Table 13-9 use a negative offset. Negative offsets result in the read or write position being moved backward in the file, while positive offsets move it forward in the file.

Assume that a file named letters.txt contains the following data:

```
abcdefghijklmnopqrstuvwxyz
```

Program 13-19 uses the `fseek` function to jump around to different locations in the file, retrieving a character after each stop.

## Program 13-19

```
/* file program demonstrates the seek function.
#include <conio.h>
#include <stdio.h>
#include <stdlib.h>
void main(void)
{
    FILE *fptr;
    int i;
    char ch;
    /* Variable to access file.
    /* Open the file for reading.
    if ((fptr = fopen("data.txt", "r")) == NULL)
    {
        printf("File open error!\n");
        exit(1);
    }
    /* The first line has beginning of alphabetic file.
    fseek(fptr, 0L, SEEK_SET);
    fgetc(fptr);
    fseek(fptr, 0L, SEEK_SET);
    /* The second line has beginning of alphabetic file.
    fseek(fptr, 0L, SEEK_SET);
    fgetc(fptr);
    fseek(fptr, 0L, SEEK_SET);
    /* The third line has beginning of alphabetic file.
    fseek(fptr, 0L, SEEK_SET);
    fgetc(fptr);
    fseek(fptr, 0L, SEEK_SET);
    return 0;
}
```

```
/* Seek forward three bytes from current position.
    fseek(fptr, 3L, SEEK_CUR);
    fgetc(fptr);
    fseek(fptr, 0L, SEEK_CUR);
    /* Close file.
    fclose(fptr);
    /* Pause.
    return 0;
}
```

```
Program Source Output
Byte 5 from beginning = E
Byte 5 from current = E
Byte 5 from current = 0
```

Program 13.20 shows another example of the seekg function. It opens the people.dat file created by Program 13.17. The file contains two records. Program 13.20 displays record 1, the second record first, then displays record 0.
