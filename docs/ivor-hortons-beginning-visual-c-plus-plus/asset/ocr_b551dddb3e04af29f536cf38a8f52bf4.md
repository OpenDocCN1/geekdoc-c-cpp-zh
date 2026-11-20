```
strcpy(pFirstname, rName.pFirstname);       // and copy it.
pSurname = new char[strlen(rName.pSurname)+1]; // Same for the surname...
strcpy(pSurname, rName.pSurname);
}
```

The destructor just needs to release the memory for the two data members:

```
Name::~Name()
{
    delete[] pFirstname;
    delete[] pSurname;
}
```

In the assignment operator, you must make the usual provision for the left and right sides being identical:

```
Name& Name::operator=(const Name& rName)
{
    if (this == &rName)       // If lhs equals rhs
        return *this;         // just return the object

    delete[] pFirstname;
    pFirstname = new char[strlen(rName.pFirstname)+1]; // Allocate space for 1st name
    strcpy(pFirstname, rName.pFirstname);              // and copy it.
    delete[] pSurname;
    pSurname = new char[strlen(rName.pSurname)+1];     // Same for the surname...
    strcpy(pSurname, rName.pSurname);
    return *this;
}
```

You also should make the default constructor work properly. If the default constructor doesn't allocate memory in the free store, you have the possibility that the destructor will erroneously attempt to delete memory that was not allocated in the free store. You need to modify it to:

```
Name::Name()
{
#ifdef CONSTRUCTOR_TRACE
    // Trace constructor calls
    cout << "\\nDefault Name constructor called.";
#endif

    // Allocate array of 1 for empty strings
    pFirstname = new char[1];
    pSurname = new char[1];

    pFirstname[0] = pSurname[0] = '\\0';      // Store null character
}
```

If you add statements to main() to delete the memory that is allocate dynamically there, the program should run without any messages relating to memory leaks. In main() you need to add the following statement to the end of the inner loop that is controlled by j:

```
delete[] jName;
```