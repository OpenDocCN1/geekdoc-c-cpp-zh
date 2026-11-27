
| Statement | How It Affects the Read/Write Position |
| :--- | :--- |
| `file.seekp(32L, ios::beg);` | Sets the write position to the 33rd byte (byte 32) from the beginning of the file. |
| `file.seekp(-10L, ios::end);` | Sets the write position to the 10th byte from the end of the file. |
| `file.seekp(120L, ios::cur);` | Sets the write position to the 121st byte (byte 120) from the current position. |
| `file.seekg(2L, ios::beg);` | Sets the read position to the 3rd byte (byte 2) from the beginning of the file. |
| `file.seekg(-100L, ios::end);` | Sets the read position to the 100th byte from the end of the file. |
| `file.seekg(40L, ios::cur);` | Sets the read position to the 41st byte (byte 40) from the current position. |
| `file.seekg(0L, ios::end);` | Sets the read position to the end of the file. |

```cpp
// This program demonstrates the seekg function.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   char ch; // To hold a character

   // Open the file for input.
   fstream file("letters.txt", ios::in);

   // Move to byte 5 from the beginning of the file
   // (the 6th byte) and read the character there.
   file.seekg(5L, ios::beg);
   file.get(ch);
   cout << "Byte 5 from beginning: " << ch << endl;

   // Move to the 10th byte from the end of the file
   // and read the character there.
   file.seekg(-10L, ios::end);
   file.get(ch);
   cout << "10th byte from end: " << ch << endl;

   // Move to byte 3 from the current position
   // (the 4th byte) and read the character there.
   file.seekg(3L, ios::cur);
   file.get(ch);
   cout << "Byte 3 from current: " << ch << endl;

   file.close();
   return 0;
}
```

## Program Screen Output

```
Byte 5 from beginning: f
10th byte from end: q
Byte 3 from current: u
```

Program 12-18 shows a more robust example of the seekg function. It opens the people.dat file created by Program 12-15. The file contains two records. Program 12-18 displays record 1 (the second record) first, then displays record 0.

The program has two important functions other than main. The first, byteNum, takes a record number as its argument and returns that record's starting byte. It calculates the record's starting byte by multiplying the record number by the size of the Info structure. This returns the offset from that record from the beginning of the file. The second function, showRec, accepts an Info structure as its argument and displays its contents on the screen.

## Program 12-18

```cpp
// This program randomly reads a record of data from a file.
#include <iostream>
#include <fstream>
using namespace std;

const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;

// Declare a structure for the record.
struct Info
{
   char name[NAME_SIZE];
   int age;
   char address1[ADDR_SIZE];
   char address2[ADDR_SIZE];
   char phone[PHONE_SIZE];
};

// Function prototypes
long byteNum(int);
void showRec(Info);

int main()
{
   Info person; // To hold info about a person
   fstream people; // File stream object

   // Open the file for input in binary mode.
   people.open("people.dat", ios::in | ios::binary);
```

## Program 12-18 (continued)

```cpp
30 // Test for errors.
31 if (!people)
32 {
33 cout << "Error opening file. Program aborting.\n";
34 return 0;
35 }
36 // Read and display record 1 (the second record).
37 cout << "Here is record 1:\n";
38 people.seekg(byteNum(1), ios::beg);
39 people.read(reinterpret_cast<char *>(&person), sizeof(person));
40 showRec(person);
41 // Read and display record 0 (the first record).
42 cout << "\nHere is record 0:\n";
43 people.seekg(byteNum(0), ios::beg);
44 people.read(reinterpret_cast<char *>(&person), sizeof(person));
45 showRec(person);
46 // Close the file.
47 people.close();
48 return 0;
49 }
50 /********************************************************************
51 * Definition of function byteNum. Accepts an integer as *
52 * its argument. Returns the byte number in the file of the *
53 * record whose number is passed as the argument. *
54 ********************************************************************/
55 long byteNum(int recNum)
56 {
57 return sizeof(Info) * recNum;
58 }
59 /********************************************************************
60 * Definition of function showRec. Accepts an Info structure *
61 * as its argument, and displays the structure's contents. *
62 ********************************************************************/
63 void showRec(Info record)
64 {
65 cout << "Name: ";
66 cout << record.name << endl;
67 cout << "Age: ";
68 cout << record.age << endl;
69 cout << "Address line 1: ";
70 cout << record.address1 << endl;
71 cout << "Address line 2: ";
72 cout << record.address2 << endl;
```

```cpp
80      cout << "Phone: ";
81      cout << record.phone << endl;
82   }
```

## Program Output (Using the same file created by Program 12-19 as input)

Here is record 1:
Name: Meredith Murney
Age: 22
Address line 1: 487 Lindsay Lane
Address line 2: Hazelwood, NC  28737
Phone: (828)555-9999

Here is record 0:
Name: Charlie Baxter
Age: 42
Address line 1: 67 Kennedy Blvd.
Address line 2: Perth, SC  38754
Phone: (803)555-1234

> **WARNING!** If a program has read to the end of a file, you must call the file stream object's clear member function before calling seekg or seekp. This clears the file stream object's eof flag. Otherwise, the seekg or seekp function will not work.

## The tellp and tellg Member Functions

File stream objects have two more member functions that may be used for random file access: tellp and tellg. Their purpose is to return, as a long integer, the current byte number of a file's read and write position. As you can guess, tellp returns the write position and tellg returns the read position. Assuming pos is a long integer, here is an example of the functions's usage:

```
pos = outfile.tellp();
pos = infile.tellg();
```

One application of these functions is to determine the number of bytes that a file contains. The following example demonstrates how to do this using the tellg function.

```
file.seekg(0L, ios::end);
numBytes = file.tellg();
cout << "The file has " << numBytes << " bytes.\n";
```

First the seekg member function is used to move the read position to the last byte in the file. Then the tellg function is used to get the current byte number of the read position.

Program 12-19 demonstrates the tellg function. It opens the letters.txt file, which was also used in Program 12-17. The file contains the following characters:

abcdefghijklmnopqrstuvwxyz

## Program 12-19

```cpp
// This program demonstrates the tellg function.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    long offset; // To hold an offset amount
    long numBytes; // To hold the file size
    char ch; // To hold a character
    char again; // To hold Y or N

    // Open the file for input.
    fstream file("letters.txt", ios::in);

    // Determine the number of bytes in the file.
    file.seekg(0L, ios::end);
    numBytes = file.tellg();
    cout << "The file has " << numBytes << " bytes.\n";

    // Go back to the beginning of the file.
    file.seekg(0L, ios::beg);

    // Let the user move around within the file.
    do
    {
        // Display the current read position.
        cout << "Currently at position " << file.tellg() << endl;

        // Get a byte number from the user.
        cout << "Enter an offset from the beginning of the file: ";
        cin >> offset;

        // Move the read position to that byte, read the
        // character there, and display it.
        if (offset >= numBytes) // Past the end of the file?
            cout << "Cannot read past the end of the file.\n";
        else
        {
            file.seekg(offset, ios::beg);
            file.get(ch);
            cout << "Character read: " << ch << endl;
        }

        // Does the user want to try this again?
        cout << "Do it again? ";
        cin >> again;
    } while (again == 'Y' || again == 'y');

    // Close the file.
    file.close();

    return 0;
}
```
