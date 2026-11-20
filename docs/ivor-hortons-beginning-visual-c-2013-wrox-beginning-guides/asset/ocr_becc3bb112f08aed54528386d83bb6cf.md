Because the last argument is '\n' (newline or end line character) and the second argument is MAX, characters are read from cin until the '\n' character is read, or when MAX - 1 characters have been read, whichever occurs first. The maximum number of characters read is MAX - 1 rather than MAX to allow for the '\n' character to be appended to the characters stored in the array. The '\n' character is generated when you press the Return key and is therefore usually the most convenient character to end input. You can specify something else by changing the last argument. The '\n' isn't stored in the array name, but as I said, '\0' is stored at the end of the input string in the array.

# TRY IT OUT Programming with Strings

This program reads a string from the keyboard and counts its characters.

```
// Ex4_04.cpp
// Counting string characters
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   const int MAX(80);              // Maximum array dimension
   char buffer[MAX];               // Input buffer
   int count {};                   // Character count

   cout << "Enter a string of less than "
        << MAX << " characters:\n";
   cin.getline(buffer, MAX, '\n'); // Read a string until \n

   while(buffer[count] != '\0')    // Increment count as long as
      count++;                     // the current character is not null

   cout << endl
        << "The string \" << buffer << " has " << count << " characters.",
   cout << endl;
   return 0;
}
```

Typical output from this program is as follows:

Enter a string of less than 80 characters:
Radiation fades your genes
The string "Radiation fades your genes" has 26 characters.

# How It Works

This program defines a character array buffer and reads a string into it from the keyboard after prompting for the input. Input ends when the user presses Enter, or when MAX-1 characters have been read.