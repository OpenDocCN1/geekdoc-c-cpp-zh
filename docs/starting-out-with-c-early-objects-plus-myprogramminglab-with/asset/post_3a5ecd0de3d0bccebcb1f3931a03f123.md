
Here is an example of seekp's usage:

```
file.seekp(20L, ios::beg);
```

The first argument is a long integer representing an offset into the file. This is the number of the byte you wish to move to. In this example, 20L is used. (Remember, the L suffix forces the compiler to treat the number as a long integer.) This statement moves the file's write position to byte number 20. (All numbering starts at 0, so byte number 20 is actually the 21st byte.)

The 2nd argument is called the mode flag, and it designates where to calculate the offset from. The flag ios::beg means the offset is calculated from the beginning of the file. Alternatively, the offset can be calculated from the end of the file or the current position in the file. Table 13-5 lists the flags for all three of the random-access modes.

| Mode Flag | Description |
|---|---|
| ios::beg | The offset is calculated from the beginning of the file. |
| ios::end | The offset is calculated from the end of the file. |
| ios::cur | The offset is calculated from the current position. |

Table 13-6 shows examples of seekp and seekg using the various mode flags.

| Statement | How It Affects the Read/Write Position |
|---|---|
| file.seekp(32L, ios::beg); | Sets the write position to the 33rd byte (byte 32) from the beginning of the file. |
| file.seekp(-10L, ios::end); | Sets the write position to the 11th byte (byte 10) from the end of the file. |
| file.seekp(120L, ios::cur); | Sets the write position to the 121st byte (byte 120) from the current position. |
| file.seekg(2L, ios::beg); | Sets the read position to the 3rd byte (byte 2) from the beginning of the file. |
| file.seekg(-100L, ios::end); | Sets the read position to the 101st byte (byte 100) from the end of the file. |
| file.seekg(40L, ios::cur); | Sets the read position to the 41st byte (byte 40) from the current position. |
| file.seekg(0L, ios::end); | Sets the read position to the end of the file. |

Notice that some of the examples in Table 13-6 use a negative offset. Negative offsets result in the read or write position being moved backward in the file, while positive offsets result in a forward movement.

Assume the file letters.txt contains the following data:

```
abcdefghijklmnopqrstuvwxyz
```

## Program 13-14

```
// This program demonstrates the seekg function.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   // Variable to access file
   char ch;

   // Open the file for reading
   fstream file("letters.txt", ios::in);

   if (!file)
   {
      cout << "Error opening file.";
      return 0;
   }

   // Get fifth byte from beginning of alphabet file
   file.seekg(5L, ios::beg);
   file.get(ch);
   cout << " Byte 5 from beginning: " << ch << endl;

   // Get tenth byte from end of alphabet file
   file.seekg(-10L, ios::end);
   file.get(ch);
   cout << " Byte 10 from end: " << ch << endl;

   // Go forward three bytes from current position
   file.seekg(3L, ios::cur);
   file.get(ch);
   cout << " Byte 3 from current: " << ch << endl;

   // Close file
   file.close();
   return 0;
}
```

### Program Screen Output

```
Byte 5 from beginning: f
Byte 10 from end: q
Byte 3 from current: u
```

Program 13-15 shows another example of the seekg function. It opens the people.dat file created by Program 13-12. The file contains two records. Program 13-15 displays record 1 (the second record) first, then displays record 0.

## Program 13-15

```
1 // This program demonstrates the use of a structure
2 // variable to read a record of information from a file.
3 #include <iostream>
4 #include <fstream>
5 using namespace std;
6
7 const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;
8
9 // Declare a structure for the record
10 struct Info
11 {
12 char name[NAME_SIZE];
13 int age;
14 char address1[ADDR_SIZE];
15 char address2[ADDR_SIZE];
16 char phone[PHONE_SIZE];
17 };
18
19 // Function Prototypes
20 long byteNum(int);
21 void showRec(Info);
22
23 int main()
24 {
25 // Person information
26 Info person;
27
28 // Create file object and open the file
29 fstream people("people.dat", ios::in | ios::binary);
30 if (!people)
31 {
32 cout << "Error opening file. Program aborting.\n";
33 return 0;
34 }
35
36 // Skip forward and read record 1 in the file
37 cout << "Here is record 1:\n";
38 people.seekg(byteNum(1), ios::beg);
39 people.read(reinterpret_cast<char *>(&person),
40 sizeof(person));
41 showRec(person);
42
43 // Skip backwards and read record 0 in the file
44 cout << "\nHere is record 0:\n";
45 people.seekg(byteNum(0), ios::beg);
46 people.read(reinterpret_cast<char *>(&person),
47 sizeof(person));
48 showRec(person);
49
50 // Close the file
51 people.close();
```

## Program 13-15 (continued)

```
52     return 0;
53   }
54
55
56   /********************************************************************
57   // Definition of function byteNum. Accepts an integer as   *
58   // its argument. Returns the byte number in the file of the   *
59   // record whose number is passed as the argument.             *
60   //********************************************************************
61   long byteNum(int recNum)
62   {
63     return sizeof(Info) * recNum;
64   }
65
66   /********************************************************************
67   // Definition of function showRec. Accepts an Info structure   *
68   // as its argument, and displays the structure's contents.      *
69   //********************************************************************
70   void showRec(Info record)
71   {
72     cout << "Name: ";
73     cout << record.name << endl;
74     cout << "Age: ";
75     cout << record.age << endl;
76     cout << "Address line 1: ";
77     cout << record.address1 << endl;
78     cout << "Address line 2: ";
79     cout << record.address2 << endl;
80     cout << "Phone: ";
81     cout << record.phone << endl;
82   }
```

### Program Screen Output (Using the same file created by Program 13-12 as input)

Here is record 1:
Name: Meredith Murney
Age: 22
Address line 1: 487 Lindsay Lane
Address line 2: Hazelwood, NC  28737
Phone: (704)453-9999

Here is record 0:
Name: Charlie Baxter
Age: 42
Address line 1: 67 Kennedy Blvd.
Address line 2: Perth, SC  38754
Phone: (803)555-1234

The program has two important functions other than main. The first, byteNum, takes a record number as its argument and returns that record's starting byte. It calculates the record's starting byte by multiplying the record number by the size of the Info structure. This returns the offset of that record from the beginning of the file. The second function, showRec, accepts an Info structure as its argument and displays its contents on the screen.

## The tellp and tellg Member Functions

File stream objects have two more member functions that may be used for random file access: tellp and tellg. Their purpose is to return, as a long integer, the current byte number of a file's read and write position. As you can guess, tellp is used to return the write position and tellg is used to return the read position. Assuming pos is a long integer, here is an example of the functions' usage:

```
pos = outFile.tellp();
pos = inFile.tellg();
```

Program 13-16 demonstrates the tellg function. It opens the letters.txt file, which was also used in Program 13-14. The file contains the following characters:

abcdefghijklmnopqrstuvwxyz

## Program 13-16

```
1 // This program demonstrates the tellg function.
2
3 #include <iostream>
4 #include <fstream>
5 #include <cctype> // For toupper
6 using namespace std;
7
8 int main()
9 {
10 // Variables used to read the file
11 long offset;
12 char ch,
13 char response; //User response
14
15 // Create the file object and open the file
16 fstream file("letters.txt", ios::in);
17 if (!file)
18 {
19 cout << "Error opening file.";
20 return 0;
21 }
22 // Work with the file
23 do
24 {
25 // Where in the file am I?
26 cout << "Currently at position "
27 << file.tellg() << endl;
28
29 // Get a file offset from the user.
30 cout << "Enter an offset from the "
31 << "beginning of the file: ";
32 cin >> offset;
```
