
## Object Serialization

Online Friendship Connections will store information about its members in files. Member information will be manipulated by a C++ program and will be stored in objects of appropriately designed classes. These objects may involve pointers to other objects, forming a network of objects whose structure must somehow be preserved when the data are stored to a file. This structure is then reconstructed when the data is read back from the file at a later time. The process of transforming complex networks of objects interconnected through pointers into a form that can be stored in a disk file (or on some other medium outside of central memory) is called object serialization.

## Designing the Classes Needed by the Program

A simple class that stores a portion of the information submitted by members of Online Friendship Connections might include a first name, middle initial, last name, and the age of a member. In addition to the usual getter and setter functions, we need member functions for serializing the object: that is, a member function that converts the object into data stored in a file:

```
void store(ofstream &outFile);
```

We also need a member function for deserializing an object: that is, one that reads from a file data previously placed there by store, recovers its structure, and sets the data members of the object correctly:

```
void load(ifstream &inFile);
```

After adding a constructor and a display member function, we come up with the following class:

## Contents of serialization.h

```
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class Person
{
   string fname, lname;
   char mi;
   int age;
public:
   string getFname() const {return fname;}
   string getLname() const {return lname;}
   char getMi() const {return mi;}
   int getAge() const {return age;}
   void setName(string name){fname = name;}
   void setName(string name){lname = name;}
   void setMi(char ch){mi = ch;}
   // Read data from file
   void load(ifstream &inFile);
   // store data to file
   void store(ofstream &outFile);
   // Constructor
   Person(string fname = "", char mi = 0,
          string lname = "", int age = 0);
   void display()
   {
       cout << fname << " " << mi << " " << lname << endl
            << "Age : " << age << endl;
   }
};
```

## Determining a Serialization Scheme

We cannot just write the contents of a Person object to a disk file because the string members contain pointers to arrays of characters which need to be stored so that the string objects can be reconstructed at a later time when the object is deserialized. Because strings have varying lengths, Person objects will occupy varying amounts of space on the disk when they are deserialized. A simple but effective serialization scheme is to first write all the members of the object that take up constant space, and then write each member whose space requirement may vary on the disk, preceded by the number of bytes that the member occupies. For the Person class, we can use the scheme shown in Figure 13-5.

### Figure 13-5

| mi |
| --- |
| age |
| fname.length() |
| fname.data() |
| lname.length() |
| lname.data() |

The code for the store function is then very straightforward and can be seen in the listing of the file serialization.cpp. To design the load function, we note that we need to reconstruct the fname and lname strings by first reading their data portions into an in-memory buffer that is an array of character. To do this for fname, we first read the number of bytes occupied by its data portion from the file:

```
int firstNameLength;
inFile.read(reinterpret_cast<char *>(&firstNameLength), sizeof(int));
```

We must then read that many bytes into a buffer and null terminate the buffer to turn it into a C-string:

```
inFile.read(buffer, firstNameLength);
buffer[firstNameLength] = '\0';
```

Finally, we convert the C-string to a string object by assigning it to the fname member. The C++ string has a convert constructor that automatically converts C-strings to string objects to make such assignments possible.

```
fname = buffer;
```

The buffer array is used as a temporary holding place. Making it an instance member of the class would allocate space for it in every object and would waste a lot of memory. A better idea to make it a static member of the class, so that the scratch space can be shared by all members of the object. However, we note that it is only used by the load member function. For this reason, we make it local static. That way, space for the buffer is allocated once instead of being allocated anew for each call to load. Static local variables were described in Chapter 6.

The rest of the member functions needed to implement the Person class are shown in the listing of the serialization.cpp file.

## Contents of serialization.cpp

```
1 #include "serialization.h"
2
3 Person::Person(string fname, char mi,
4             string lname, int age)
5 {
6   this->fname = fname;
7   this->lname = lname;
8   this->mi = mi;
9   this->age = age;
10 }
11
12 //***************************************************************
13 // Stores mi, age, then length of fname, *
14 // then data for fname, then length of lname, *
15 // then data for lname *
16 //***************************************************************
17 void Person::store(ofstream &outFile)
18 {
19   outFile.write(&mi, sizeof(mi));
20   outFile.write(reinterpret_cast<char *>(&age),
21               sizeof(age));
22
23   // Write length and data for fname and lname
24   int firstNameLength = fname.length();
25   outFile.write(reinterpret_cast<char *>(&firstNameLength),
26               sizeof(int));
27   outFile.write(fname.data(), firstNameLength);
28
29   int lastNameLength = lname.length();
30   outFile.write(reinterpret_cast<char *>(&lastNameLength),
31               sizeof(int));
32   outFile.write(lname.data(), lastNameLength);
33 }
```

```
//********************************************************************
//  Reads the data in the format written by *
//  Person::store *
//********************************************************************
void Person::load(ifstream &inFile)
{
   const int BUFFER_SIZE = 256;
   static char buffer[256]; //used to read names

   inFile.read(&mi, sizeof(mi));
   inFile.read(reinterpret_cast<char *>(&age), sizeof(age));

   // First get length and data for fname
   int firstNameLength;
   inFile.read(reinterpret_cast<char *>(&firstNameLength),
               sizeof(int));

   // Read the data for fname into a local buffer
   inFile.read(buffer, firstNameLength);

   // Null terminate the buffer
   buffer[firstNameLength] = '\0';
   fname = buffer; //take advantage of convert constructor

   // Do the same thing for length and data for lname
   int lastNameLength;
   inFile.read(reinterpret_cast<char *>(&lastNameLength),
               sizeof(int));
   inFile.read(buffer, lastNameLength);
   buffer[lastNameLength] = '\0';
   lname = buffer;
}
```

We need two separate programs to demonstrate the serialization capabilities of the Person class. Program 13-20, which generates no screen output, creates an array of two objects, serializes them, and writes them to a file.

## Program 13-20

```
// This program demonstrates object serialization.
#include "serialization.h"
int main()
{
   // Array of objects to store in file
   Person people[ ] =
   { Person("Joseph", 'X', "Puff", 32),
     Person("Louise", 'Y', "Me", 28)
   };

   // Open a file and store the array of people
   ofstream outFile("MorePeople.dat", ios::binary);
   if (!outFile)
   {
      cout << "The output file cannot be opened";
```

### Program 13-20 (continued)

```
15         exit(1);
16     }
17
18     // Store the people data in the file
19     people[0].store(outFile);
20     people[1].store(outFile);
21     cout << " Data has been written to the file "
22         << " MorePeople.dat";
23
24     // Close file
25     outFile.close();
26     return 0;
27 }
```

Program 13-21 opens the file created by Program 13-20, deserializes the two objects in the file, and displays them on the screen.

## Program 13-21

```
1 //This program demonstrates object deserialization.
2 #include "serialization.h"
3 int main()
4 {
5    const int NUM_PEOPLE = 2;
6    Person people[NUM_PEOPLE];
7
8    // Open a file and load the array of people
9    ifstream inFile("MorePeople.dat", ios::binary);
10   if(!inFile)
11   {
12      cout << "The input file cannot be opened";
13      exit(1);
14   }
15
16   // Read the data from the file
17   for (int k = 0; k < NUM_PEOPLE; k++)
18      people[k].load(inFile);
19
20   // Display the data
21   for (int k = 0; k < NUM_PEOPLE; k++)
22      people[k].display();
23
24   // Close the file
25   inFile.close();
26   return 0;
27 }
```

## Program Output

```
Joseph X Puff
Age : 32
Louise Y Me
Age : 28
```
