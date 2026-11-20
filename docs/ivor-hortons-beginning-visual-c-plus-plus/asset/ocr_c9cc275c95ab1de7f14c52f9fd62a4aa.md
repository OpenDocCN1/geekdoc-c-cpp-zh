and ends with:

```
...
(137) normal block at 0x000335F0, 8 bytes long.
 Data: <`Dickens> 44 69 63 6B 65 6E 73 00
(136) normal block at 0x000335B8, 8 bytes long.
 Data: <Charles> 43 68 61 72 6C 65 73 00
(115) normal block at 0x000334C8, 12 bytes long.
 Data: <Invariants> 49 6E 76 61 72 69 61 6E 74 73 72 6E
(133) normal block at 0x0029FEC8, 7 bytes long.
 Data: <`Horton> 48 68 74 72 6F 6E E0 00
(132) normal block at 0x000314B8, 5 bytes long.
 Data: <`Vtor > 49 76 74 6F 72 20
Object dump complete.
```

The objects reported as being left in the free store are presented with the most recently allocated first, and the earliest last. It is obvious from the output that the Name class is allocating memory for its data members, and never releasing it. The last three objects dumped correspond to the pName array allocated in main(), and the data members of the object myName. The blocks for the complete names are allocated in main(), and they too are left lying about. The problem our class has is that we forgot the fundamental rules relating to classes that allocate memory dynamically; they should always define a destructor, a copy constructor, and the assignment operator. The class should be declared as:

```
class Name
{
public:
    Name(); // Default constructor
    Name(const char* pFirst, const char* pSecond); // Constructor
    Name(const Name& rName); // Copy constructor

    ~Name(); // Destructor

    char* getName(char* pName) const; // Get the complete name
    size_t getNameLength() const; // Get the complete name length

    // Comparison operators for names
    bool operator<(const Name& name) const;
    bool operator==(const Name& name) const;
    bool operator>(const Name& name) const;

    Name& operator=(const Name& rName); // Assignment operator

private:
    char* pFirstname;
    char* pSurname;
};
```

You can define the copy constructor as:

```
Name:: Name(const Name& rName)
{
    pFirstname = new char[strlen(rName.pFirstname)+1];// Allocate space for 1st name
```