```
// This program uses a function to copy
// a string into an array.
#include <iostream>
using namespace std;

// Function prototype.
void stringCopy(char [], char []);

int main()
{
// Define two arrays of char.
const int LENGTH = 30;
char dest[LENGTH], source[LENGTH];

// Read a string into a source array.
cout << "Enter a string with no more than "
<< LENGTH - 1 << " characters: ";
cin.getline(source, LENGTH);

// Copy it into a destination array and print.
stringCopy(dest, source);
cout << "The string you entered is:\n"
<< dest << endl;
return 0;
}

//***************************************************************
// Definition of the stringCopy function. *
// This function accepts two character arrays *
// as arguments. The contents of the second *
// array is copied into the first array. *
//***************************************************************
void stringCopy(char dest[], char source[])
{
int index = 0;

// Copy one character at a time till we come to
// the null terminator.
while (source[index] != '\0')
{
dest[index] = source[index];
index++;
}
dest[index] = '\0';
}
```

**Program Output with Example Input Shown in Bold**
Enter a string with no more than 79 characters:
**Thank goodness it's Friday!** [Enter]
The string you entered is:
**Thank goodness it's Friday!**