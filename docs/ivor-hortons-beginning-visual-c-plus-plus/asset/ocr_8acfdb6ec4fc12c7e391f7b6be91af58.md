```
names[i] = Name(first, second);
}

int main(int argc, char* argv[])
{
    Name myName("Ivor", "Horton");      // Try a single object

    // Retrieve and store the name in a local char array
    char theName[12];
    cout << "\nThe name is " << myName.getName(theName);

    // Store the name in an array in the free store
    char* pName = new char[myName.getNameLength()+1];
    cout << "\nThe name is " << myName.getName(pName);

    const int arraysize = 10;
    Name names[arraysize];              // Try an array

    // Initialize names
    init(names, arraysize);

    // Try out comparisons
    char* phrase = nullptr;             // Stores a comparison phrase
    char* iName = nullptr;              // Stores a complete name
    char* jName = nullptr;              // Stores a complete name

    for(int i = 0; i < arraysize; i++)
    {
        jName = new char[names[i].getNameLength()+1]; // Array to hold first name
        for(int j = i+1; j<arraysize; j++)            // with all the others
        {
            if(names[i] < names[j])
                phrase = " is less than ";
            else if(names[i] > names[j])
                phrase = " is greater than ";
            else if(names[i] == names[j])             // Superfluous - but it calls operator==()
                phrase = " is equal to ";

            jName = new char[names[j].getNameLength()+1]; // Array to hold second name
            cout << endl << names[i].getName(iName) << " is< " << phrase
                 << names[j].getName(jName);
        }
    }

    cout << endl;
    return 0;
}
```

The init() function picks successive combinations of first and second names from the array of names to initialize the array Name objects. Names repeat after 25 have been generated, but you need only 10 here.