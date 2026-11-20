The first argument buffer specifies the starting address of the location in memory where the data is to be stored. The expression sizeof (buffer) specifies the size of the data, in bytes, to be read.

The program in the following example further explains how to create binary files and read data from a binary file.

# EXAMPLE E-1

```
//Creating and reading binary files
#include <iostream>
#include <fstream>
using namespace std;
struct studentType
{
   char firstName[15];
   char lastName[15];
   int ID;
};
int main()
{
   //create and initialize an array of students' IDs
   int studentIDs[5] = {11111, 22222, 33333,
                        44444, 55555}; //Line 1
   //declare and initialize the struct newStudent
   studentType newStudent = {"John", "Wilson",
                             "77777"}; //Line 2
   ofstream outFile; //Line 3
   //open the output file as a binary file
   outFile.open("ids.dat", ios::binary); //Line 4
   //write the array in the binary format
   outFile.write(reinterpret_cast<const char *> (studentIDs),
                 sizeof(studentIDs)); //Line 5
   //write the newStudent data in the binary format
   outFile.write(reinterpret_cast<const char *> (&newStudent),
                 sizeof(newStudent)); //Line 6
   outFile.close(); //close the file //Line 7
   ifstream inFile; //Line 8
   int arrayID[5]; //Line 9
   studentType student; //Line 10
```