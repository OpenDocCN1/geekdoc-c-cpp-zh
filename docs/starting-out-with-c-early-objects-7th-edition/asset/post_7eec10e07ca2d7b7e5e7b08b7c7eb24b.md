
Description: 0
Price: 0.0
Quantity: 0
Description: 0
Price: 0.0
Quantity: 0
Description: 0
Price: 0.0
Quantity: 0
Description: 0
Price: 0.0
Quantity: 0
Description: 0
Price: 0.0
Quantity: 0

Program 13-24 allows the user to change the contents of an individual record in the inventory file.

## Program 13-24

```cpp
// This program allows the user to edit a specific
// record in the inventory file.
#include <stdio.h>
#include <stdlib.h>

using namespace std;

const int DESC_SIZE = 31;
// declaration of inventory structure.

struct Inventory
{
    char desc[DESC_SIZE];
    int qty;
    double price;
};

int main()
{
    // Variables needed to read the file.
    Inventory record;
    long recNum;

    // Open the file.
    fstream inventory("Inventory.dat", ios::in | ios::out |
                      ios::binary);

    if (!inventory)
    {
        cout << "Error opening file.\n";
        return 0;
    }

    // Get the desired record and read it into record.
    cout << "Which record do you want to edit?";
    cin >> recNum;
    inventory.seekg(recNum * sizeof(record), ios::beg);
    inventory.read(reinterpret_cast<char *> (&record),
                   sizeof(record));
}

// Get new data from user and edit in-memory record.
cout << "\nDescription: ";
cin.getline(record.description, 51);
cout << "Quantity: ";
cin >> record.quantity;
cin.ignore();
cout << "Price: ";
cin >> record.price;
cin.ignore();

// Move to the right place in file and write the record.
streampos position =
    static_cast<streampos>(recordNum * sizeof(record));
inventory.write(reinterpret_cast<char *> (&record),
                sizeof(record));

// Close the file.
inventory.close();

return 0;
}
```

Program Screen Output with Example Input Shown in Bold
Enter the number of data items to edit: 2[Enter]
Description:
Quantity: 0
Price: 0
Enter the new data
Description: hammer[Enter]
Quantity: 10[Enter]
Price: 4.67[Enter]

Checkpoint

- 11.28 Describe the difference between the seekg and the seekp functions.
- 11.29 Describe the difference between the tellg and the tellp functions.
- 11.30 Describe the meaning of the following file access flags.
  - ios::beg
  - ios::end
  - ios::cur

- 13.31 What is the number of the first byte in a file?

- 13.32 Briefly describe what each of the following statements do.

```java
File output = new File("temp.dat");
FileWriter fw = new FileWriter(output);
PrintWriter output = new PrintWriter(fw);
File input = new File("temp.dat");
FileReader fr = new FileReader(input);
BufferedReader input = new BufferedReader(fr);
```

- 13.33 Describe the mode that each of the following statements cause a file to be opened in.

```java
File output = new File("temp.dat");
FileWriter fw = new FileWriter(output);
PrintWriter output = new PrintWriter(fw);
File output = new File("temp.dat");
FileWriter fw = new FileWriter(output, true);
PrintWriter output = new PrintWriter(fw);
File output = new File("temp.dat");
```

## 13.10 Online Friendship Connections

## Case Study: Object Serialization

Online Friendship Connections is an online service that helps people meet and make new friends. People who want to join the club and make new friends will fill out a form stating their names, ages, gender, hobbies, personal interests, and other pertinent information about themselves. Then they will be assigned a unique ID number. Looking for a new friend. The service will then try to get two people together if the personal information indicates that there is a high probability of a good match.

## Object Serialization

Online Friendship Connections will store information about its members in files. Member information will be manipulated by a C++ program, and will be stored in objects of appropriately designed classes. These objects will be stored in files using object serialization. A network of objects whose structure must somehow be preserved when the data are stored and then reconstructed when the data are retrieved when the data is read back from the file at a later time. The process of transforming complex structures of objects interconnected through pointers into a form that can be stored in a disk file (or on some other medium outside of central memory) is called object serialization.

In this section, we will illustrate some of the techniques used in serializing objects by writing a program that serializes objects containing a C++ string object. Recall that C++ strings are normally implemented using pointers to dynamically allocated array of char.

## Designing the Classes Needed by the Program

A simple class that stores a portion of the information maintained by members of Online Friendship Connections might include a first name, middle initial, last name, and the age of a member. In addition to the usual getter and setter functions, we will need a function for serializing the object; that is, a member function that converts the object into data stored in a file.

```cpp
void serialize(ofstream&);
```

We also need a member function that deserializes an object; that is, one that reads from a file data previously placed there by store, recovers its structure, and sets the data members of the object correctly:

```cpp
void deserialize(ifstream&);
```

After adding a constructor and a display member function, we come up with the following class:

```cpp
// Contents of serialization.h
#include <iostream>
#include <fstream>
#include <cstring>
#include <cstdlib>
using namespace std;

class Person
{
    string fname, lname;
    char mi;
    int age;
public:
    Person() { }
    string getFname() { return fname; }
    string getLname() { return lname; }
    int getAge() { return age; }
    void setFname(string name) { fname = name; }
    void setLname(string name) { lname = name; }
    void setAge(char *age) { this->age = atoi(age); }
    void write(fstream &out)
    // read data from file
    void loadDataFromFile(fstream &infile);
    // store data to file
    void storeDataToFile(fstream &outfile);
    // constructor
    Person(string fname = "", char mi = 0,
           string lname = "", int age = 0);
    void display()
    {
        cout << fname << " " << lname << " " << age << endl;
    }
}
```

## Determining a Serialization Scheme

We cannot just write the contents of a Person object to a disk file because the string members contain pointers to memory that will not exist when the object is read back in. The string objects can be reconstructed at a later time when the object is deserialized. Because serialization involves writing the contents of an object, it will occupy varying amounts of space on the disk when they are deserialized. A simple but inefficient approach would be to first write all the members of the object that take up constant space, and then write each member whose space requirement may vary on the disk, preceded by the number of bytes that the member occupies. For the Person class, we can use the scheme shown in Figure 13-6.

## Figure 13-6

| Member |
| :--- |
| int |
| age |
| fname_length() |
| fname_data() |
| lname_length() |
| lname_data() |

The code for the store function is then very straightforward and can be seen in the listing of the file serialization.cpp. To design the load function, we note that we need to read the data from the file into memory by first reading their data portions into an in-memory buffer that is an array of characters of this size. Next, we first read the number of bytes occupied by the data portion from the file.

```cpp
int readlength()
{
    int length;
    file.read((char*)(&length), sizeof(int));
    return length;
}

// must read that many bytes into a buffer and then read the buffer to turn it into a C-string
void readbuffer(char* buffer, int length)
{
    file.read(buffer, length);
}
```

Finally, we convert the C-string to a string object by assigning it to the fname member of the current object. This conversion is done automatically by converting C-strings to string objects to make such assignments possible.

The buffer array is used as a temporary holding place. Making it an instance member of class Person would mean that every object would waste a lot of memory. A better idea is to make it a static member of the class, so that the scratch space can be shared by all members of the object. However, we note that it is only used by the load member function. For this reason, we use a local static variable instead of a member for the buffer. This is done so that the buffer is allocated once instead of being allocated again for each call to load. Static local variables were described in Chapter 4.

## Contents of serialization.cpp

```cpp
#include "serialization.h"

Person::Person(string fname, char mi,
               string lname, int age)
{
    this->fname = fname;
    this->lname = lname;
    this->mi = mi;
    this->age = age;
}

/////////////////////////////////////////////////////////////
// Stores mi, age, then length of fname, *
// then data for fname, then length of lname, *
// then data for lname *
///////////////////////////////////////////////////////////
void Person::operator<<(ostream& outFile)
{
    outFile.write(reinterpret_cast<char *>(&mi), sizeof(mi));
    outFile.write(reinterpret_cast<char *>(&age),
                  sizeof(age));
    // Write length of data for fname and lname.
    int firstNameLength = fname.length();
    outFile.write(reinterpret_cast<char *>(&firstNameLength),
                  sizeof(int));
    outFile.write(fname.data(), firstNameLength);
    int lastNameLength = lname.length();
    outFile.write(reinterpret_cast<char *>(&lastNameLength),
```
