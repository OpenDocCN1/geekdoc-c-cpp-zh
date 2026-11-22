
```cpp
class Student
{
    friend ostream& operator<<(ostream&, Student);
    friend istream& operator>>(istream&, Student&);
private:
    int stuId;
    string name;
    double gpa;
public:
    Student(int, string, double);
    int getStuId();
};
ostream& operator<<(ostream& out, Student stu)
{
    out << stu.stuId << " " << stu.name << " " <<
    stu.gpa << endl;
    return out;
}
istream& operator>>(istream& in, Student& stu)
{
    in >> stu.stuId >> stu.name >> stu.gpa;
    return in;
}
Student::Student(int id = 0, string nm = "",
                 double gpa = 0.0)
{
    stuId = id;
    name = nm;
    this->gpa = gpa;
}
int Student::getStuId()
{
    return stuId;
}
```

Figure 13-35 Student class including default constructor and an ID number accessor

## SETTING UP A FILE FOR DIRECT ACCESS

The first step to creating a usable direct access application is to create a base file with default Student records. Assume that 1,000 Student records might exist, and that each might have an ID number from 0 through 999. You want to create 1,000 file positions into which you will be able to insert up to 1,000 potential Student objects. Figure 13-36 shows such an application.

```cpp
#include<iostream>
#include<fstream>
#include<string>
int main()
{
    const int MAX_RECORDS = 1000;
    Student aStudent;
    ofstream outFile;
    outFile.open("Students3.dat", ios::out | ios::binary);
    for(int x = 0; x < MAX_RECORDS; x++)
        outFile.write(reinterpret_cast <const char*>(&aStudent),
                      sizeof(Student));
    outFile.close();
    return 0;
}
```

Figure 13-36 Application that writes 1,000 empty Student records to a file

The application in Figure 13-36 declares a constant for the maximum number of records, defines a Student object (using the default constructor), and declares an output file. The file is opened for output and uses ios::binary. Then the loop writes 1,000 default records to the file.

The Students3.dat file is declared to be a binary file because that format is required for fixed-length records of objects. For example, in a text file, a student ID number 4 would occupy one byte, but a student ID number 55 would occupy two bytes, and a student ID number 812 would occupy three bytes. Even if everything else in the three records was identical, each record would have a different length, making it impossible to calculate a disk location based on fixed record length. When the values are stored in binary format however, each value occupies the amount of storage allowed for an integer in your system—usually four bytes. The same logic applies to all the other data types.

The shaded statement in Figure 13-36 introduces two new program elements.

- First, the write() method is used with the outFile objects instead of the overloaded insertion operator because write() uses the binary version of data instead of the text version. When write() is used, each value is stored in its binary format and each record is created to have a fixed length. The write() function takes two arguments, the address of the object to write (in this case &aStudent), and the number of bytes to use (in this case, the size of a Student object, or sizeof(Student)).
- Second, the reinterpret_cast operator is used. The write() method was created to accept an argument that is a constant character pointer. The creators of C++ could not have overloaded a version of write() to accept an argument of type Student pointer, because your Student class had not yet been conceived. Therefore, you use reinterpret_cast<const char*> to convert the pointer to your Student object to the type that the write() method can use.

You can give a filename extension you want. The Students3.dat file has a .dat extension instead of a .txt extension because it is not a text file, but is a data file.

## WRITING RECORDS TO A FILE RANDOMLY

Once the output file has been created with 1,000 "empty" output records, you can add records at specific file locations. Figure 13-37 shows a program that opens the Students3.dat file and prompts the user for an ID number. While the user does not enter the QUIT value, the rest of the student data is accepted and a Student object is created. Then the seekp() function is used to locate a position equal to one less than the student ID number (because the lowest ID number is 1 and the file starts at position 0) times the size of each Student record. The Student is written to the binary file and the user is prompted for the next ID number. Figure 13-38 shows a typical execution of the program.

```cpp
#include<iostream>
#include<fstream>
#include<string>
using namespace std;
int main()
{
 fstream outFile;
 const int QUIT = 0;
 int idNum;
 string name;
 double gpa;
 outFile.open("Students3.dat", ios::out | ios::binary);
 cout << "Enter student ID number or " <<
 QUIT << " to quit ";
 cin >> idNum;
 while(idNum != QUIT)
 {
 cout << "Enter name ";
 cin >> name;
 cout << "Enter gpa ";
 cin >> gpa;
 Student aStudent(idNum, name, gpa);
 outFile.seekp((idNum - 1) * sizeof(aStudent));
 outFile.write(reinterpret_cast<const char*>(&aStudent),
 sizeof(Student));
 cout << "Enter student ID number or " <<
 QUIT << " to quit ";
 cin >> idNum;
 }
 outFile.close();
 return 0;
}
```

Figure 13-37 Application that randomly writes students to a file

In a professional application you would want to ensure that the user does not enter an ID number that is out of range—that is, negative or greater than 999. However, that check has been left out of this example to keep it simple.

![](img/931ae0131a3043a96531f0f62c6ccd8c_676_0.png)

Figure 13-38 Typical execution of the program in Figure 13-37

By default, string objects have a capacity for 15 characters. In Chapter 5, you learned that when you enter a longer name, one advantage of the string class is that the allocated memory is adjusted automatically. However, that extra memory remains allocated to the object. If you enter a short name after entering a long one, you can check the length of the string and force the user to re-enter it if it is too long, or use a character array of a fixed, and perhaps larger, size to hold the name. Checking the size of the entered name is omitted from this example to keep it short so you can concentrate on the process of writing randomly to a file.

## RANDOMLY READING THE FILE

After the program in Figure 13-37 has stored students on the file randomly, you can access them using the same techniques. Figure 13-39 shows a program in which the user can enter an ID number. The seekg() function is used to position the file pointer at one less than the ID number times the size of each record. The record there is accessed and displayed. Figure 13-40 shows a typical execution in which some of the records that were entered earlier are accessed in random order. When the user enters an ID number for which there is no data, the empty record is displayed. Instead, you could alter the program to issue an error message when the student ID number is 0.

```cpp
#include<iostream>
#include<fstream>
#include<string>
int main()
{
    Student aStudent;
    fstream inFile;
    const int QUIT = 0;
    int idNum;
    inFile.open("Students3.dat", ios::in | ios::binary);
    inFile.read(reinterpret_cast <char*>(&aStudent),
        sizeof(Student));
    cout << "Enter ID number of student to view or " <<
        QUIT << " to quit.";
    cin >> idNum;
    while (idNum != QUIT)
    {
        inFile.seekg((idNum - 1) * sizeof(aStudent));
        inFile.read(reinterpret_cast <char*>(&aStudent),
            sizeof(Student));
        cout << "aStudent: " << endl;
        cout << "Enter ID number of student to view or " <<
            QUIT << " to quit.";
        cin >> idNum;
    }
    inFile.close();
    return 0;
}
```

Figure 13-39 Program that accesses Students3.dat file randomly

![](img/931ae0131a3043a96531f0f62c6ccd8c_677_0.png)

Figure 13-40 Typical execution of program in Figure 13-39

## PART TWO TRUTHS AND A LIE: WORKING WITH RANDOM ACCESS FILES

- Sequential file processing is most efficient when all or nearly all of the records in a file must be accessed.
- Random access processing is most appropriate for many iterative applications.
- The put() function alters a file's read or write position to the byte number indicated by the argument.

The file size statement #2 is the lie. (The seekg() function alters the file's read position but does not increase the file's size; statement #1 is true because random access files always occupy the same amount of storage on disk regardless of the number of records they contain.)

## YOU DO IT

## USING stream FUNCTIONS AND MANIPULATORS

In the next set of steps, you declare an array of doubles, assign values with different numbers of significant digits, and then display all the values several times, experimenting with width, precision, and the fixed manipulator.

- Open a new file in your C++ editor. Enter the statements to include the files you need, start the main() function, and declare the variables and constants you will use. You will use a field size of 10 for display, and an array of size 5 to hold five double values.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
int main()
{
    int x;
    const int FIELD_SIZE = 10;
    const int ARRAY_SIZE = 5;
    double values[ARRAY_SIZE];
```

- Set the first array element to a number with three positions, one of which is to the right of the decimal point. Then, in a loop, set each subsequent array element to one-tenth of the previous one. This stores the values 234.234, 23.4234, 0.0234, and 0.00234 in the array.

```cpp
values[0] = 23.4;
for (x = 0; x < (ARRAY_SIZE - 1); ++x)
    values[x+1] = values[x] * 0.10;
```

- To confirm that the array values are what you expect, display each in a field of size 10. You must use the width() function to reset the field width for each output.

```cpp
for (x = 0; x < ARRAY_SIZE; ++x)
{
    cout.width(FIELD_SIZE);
    cout << values[x] << endl;
}
```
