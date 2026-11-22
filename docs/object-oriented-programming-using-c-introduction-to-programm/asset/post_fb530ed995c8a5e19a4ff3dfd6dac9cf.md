
Figure 13-29 shows a function that writes objects to an output file. In the first shaded statement, outFile is declared as an ofstream object. The user is prompted, and the overloaded extraction operator for the Student class is used in a while loop that continues until the user types the end-of-file key combination. Within the loop, the Student object that was read from the keyboard is written to the outFile object (see the third shaded statement). Then the user is prompted again for data entry. Figure 13-30 shows a typical execution, and Figure 13-31 shows the resulting data file when viewed in a text editor.

```
#include<iostream>
#include<fstream>
#include<string>
#include<iomanip>
using namespace std;
int main()
{
    Student aStudent;
    ofstream outfile;
    outfile.open("Students2.txt");
    cout << "Enter ID, name, and grade point average" <<
    endl;
    cout << "Enter end-of-file key combination to end ";
    while (cin >> aStudent)
    {
        outfile << aStudent << endl;
        cout << "Enter ID, name, and grade point average" <<
        endl;
        cout << "Enter end-of-file key combination to end ";
    }
    outfile.close();
    return 0;
}
```

Figure 13-29 Program that writes objects to an output file

![](img/931ae0131a3043a96531f0f62c6ccd8c_669_0.png)

Figure 13-30 Typical execution of program in Figure 13-29

![](img/931ae0131a3043a96531f0f62c6ccd8c_669_1.png)

Figure 13-31 Data file created by execution shown in Figure 13-30

Whenever you open a file, it is a good idea to check whether the file has actually been opened, and to notify the user if it has not. However, in some of the programs in this book, the check step is left out to keep the examples short.

You can read an object from a file as easily as you can write one—as long as the object's class contains an overloaded extraction operator. Figure 13-32 shows an application that reads a file containing Student objects. The shaded while statement continues to read objects from the file until an end-of-file is encountered. In this application, each Student is read, the word "Student" is displayed followed by the Student data. Figure 13-33 shows the output when the file that was created in the execution in Figure 13-30 is used.

```
#include<iostream>
#include<fstream>
#include<string>
#include<iomanip>
using namespace std;
int main()
{
    Student aStudent;
    ifstream inFile;
    inFile.open("Students2.txt");
    cout << endl << "Output from disk:" << endl;
    while (inFile >> aStudent)
    {
        cout << "Student: " << aStudent;
    }
    inFile.close();
    return 0;
}
```

Figure 13-32 Reading Student records from a file

![](img/931ae0131a3043a96531f0f62c6ccd8c_670_0.png)

Figure 13-33 Execution of program in Figure 13-32 using the data file created in Figure 13-30

## TWO TRUTHS AND A LIE: WRITING AND READING OBJECTS

- 1. In a class you create, the >>-ins functions that read data from the keyboard with cin and write data to the screen with cout << can also be used with ifstream objects to read from and write to files.
- 2. You can read any object from a file whether it contains member functions, friend functions, both, or neither.
- 3. You can use a while statement to continuously read objects from a file from beginning to end.

## WORKING WITH RANDOM ACCESS FILES

All the files you have been working with so far in this chapter have been sequential files. That means that when records were written to a file, each record was written to the file in the order in which it was entered. Likewise, when records were read from the file, each was read in the order in which it was stored.

Businesses use sequential files for many purposes. For example, when a credit card company bills customers at the end of a billing period, each customer's record is processed in turn, and a bill is produced. When payroll calculations are performed at the end of a pay period, each employee's record is processed in turn, and a payment is produced. Applications of this type are examples of sequential processing, also called batch processing because the records are processed in batches. It doesn't matter much which customer's bill is produced first, or which employee's paycheck, because all must be produced and distributed by a single deadline. Sequential file processing is very efficient when all or nearly all of the records in a file must be accessed. For example, if you want a report that lists every student in a college, it is efficient to start at the beginning of the file and display one student after the other. Similarly, if you want a count of the number of students in a college, or their average grade point average, you might as well start at the beginning of the file, and access each record in turn for the necessary data.

For other applications, sequential processing is not a reasonable option. For example, an airline might maintain records for tens of thousands of flights a month. If you request information about a flight 875 on the 25th of the month, it would be very inefficient if the file that holds flight information had to be read sequentially starting with flight 101 on the first of the month. Similarly, if you want to know the grade point average for a specific student, you could read a student file sequentially, test each record for a matching ID number, and display the grade point average, but if there are thousands of student records, the process is inefficient and could take a very long time. When you want to find only one record out of thousands or millions, you do not want to use sequential access. Instead, you want applications to use random access processing or direct access processing to find a record immediately without reading every record in sequence. Figure 13-34 shows the difference in how sequential access and random access work for finding a student with ID number 777.

Finding record 777 using sequential access:

![](img/931ae0131a3043a96531f0f62c6ccd8c_671_0.png)

Finding record 777 using direct access:

![](img/931ae0131a3043a96531f0f62c6ccd8c_671_1.png)

Figure 13-34 How sequential and direct access work

Fortunately, C++ provides methods for reading a file starting from any specific byte location. The seekg() function alters an input file's read position to the byte number indicated by the argument. For example, because file positions start with 0, the following statement starts reading a file named inFile from the 200th byte:

```
inFile.seekg(199);
```

Similarly, the seekp() function changes an output file's write position to the one indicated by the argument. If position is a variable that holds 450, then the following statement reads a file named outFile to begin writing at the 451st position:

```
outFile.seekp(position);
```

> You can remember the difference between seekg() and seekp() by remembering that g stands for get and p stands for put.

One way to take advantage of the capability to move the starting file position is to create records that are fixed length records and to store them so each resides at a location that is a multiple of its key field. For example, suppose student records are 100 bytes long. Then suppose that student 0 is stored at the beginning of the file, student 1 is stored at byte 100 and student 2 is stored at byte 200, and so on. Each student's starting address in the file is 100 times the student's ID number. When you want to search for student 777, you simply multiply that ID number by 100, position the file pointer at byte 77700, and read the record stored there.

> You can call seekg() and seekp() multiple times in a program. However, if a file has been read until the end, you must call the file stream object's clear() method to clear the eof flag.

One technique for setting up a file for direct access is to first create an “empty” file with enough room to store all the potential records of a specific type. For example, if Student records are 100 bytes long and there might eventually be 1,000 student records, then a file is created with 100,000 bytes. The file is not actually empty. Instead it contains 1,000 default student records. Then records can be added to the correct file positions (for example, Student 777 and location 77700). After the file has been created, an application can locate a student when needed by accessing the file location implied by the Student class key field.

The next three sections will demonstrate this process using the Student class shown in Figure 13-35. This class is identical to the one in Figure 13-28 except two public file members have been added to the class as shown in the shaded sections of the figure: a default constructor and a getStuId() function.
