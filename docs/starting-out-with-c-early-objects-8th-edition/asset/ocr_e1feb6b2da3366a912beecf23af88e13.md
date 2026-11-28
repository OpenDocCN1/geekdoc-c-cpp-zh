We must then read that many bytes into a buffer and null terminate the buffer to turn it into a C-string:

```
```cpp
inFile.read(buffer, firstNameLength);
buffer[firstNameLength] = '\0';
```
```

Finally, we convert the C-string to a string object by assigning it to the fname member. The C++ string has a convert constructor that automatically converts C-strings to string objects to make such assignments possible.

```
```cpp
frame = buffer;
```
```

The buffer array is used as a temporary holding place. Making it an instance member of the class would allocate space for it in every object and would waste a lot of memory. A better idea to make it a static member of the class, so that the scratch space can be shared by all members of the object. However, we note that it is only used by the load member function. For this reason, we make it local static. That way, space for the buffer is allocated once instead of being allocated anew for each call to load. Static local variables were described in Chapter 6.

The rest of the member functions needed to implement the Person class are shown in the listing of the serialization.cpp file.

# **Contents of serialization.cpp**

```
```cpp
1 #include "serialization.h"
2
3 Person::Person(string fname, char mi,
4             string lname, int age)
5 {
6     this->fname = fname;
7     this->lname = lname;
8     this->mi = mi;
9     this->age = age;
10 }
11
12 //********************************************************************
13 // Stores mi, age, then length of fname, *
14 // then data for fname, then length of lname, *
15 // then data for lname *
16 //********************************************************************
17 void Person::store(ofstream &outFile)
18 {
19     outFile.write(&mi, sizeof(mi));
20     outFile.write(reinterpret_cast<char *>(&age),
21                 sizeof(age));
22
23     // Write length and data for fname and lname
24     int firstNameLength = fname.length();
25     outFile.write(reinterpret_cast<char *>(&firstNameLength),
26                 sizeof(int));
27     outFile.write(fname.data(), firstNameLength);
28     int lastNameLength = lname.length();
29     outFile.write(reinterpret_cast<char *>(&lastNameLength),
30                 sizeof(int));
31     outFile.write(lname.data(), lastNameLength);
32 }
33
```
```