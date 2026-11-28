```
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

# Determining a Serialization Scheme

We cannot just write the contents of a Person object to a disk file because the string members contain pointers to arrays of characters which need to be stored so that the string objects can be reconstructed at a later time when the object is deserialized. Because strings have varying lengths, Person objects will occupy varying amounts of space on the disk when they are deserialized. A simple but effective serialization scheme is to first write all the members of the object that take up constant space, and then write each member whose space requirement may vary on the disk, preceded by the number of bytes that the member occupies. For the Person class, we can use the scheme shown in Figure 13-5.

# Figure 13-5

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
inFile.read(addr(&firstNameLength), sizeof(int));
```