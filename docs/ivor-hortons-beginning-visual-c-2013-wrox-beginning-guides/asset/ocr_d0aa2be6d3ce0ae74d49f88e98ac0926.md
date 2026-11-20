```
// Ex4_10.cpp
// Counting string characters using a pointer
#include <iostream>
#include <cstring>
using std::cout;
using std::endl;

int main()
{
   const int MAX (80);          // Maximum array dimension
   char buffer[MAX];            // Input buffer
   char pbuffer {buffer};       // Pointer to array buffer

   cout << endl                             // Prompt for input
        << "Enter a string of less than "
        << MAX << " characters:"
        << endl;
   cin.getline(pbuffer, MAX, '\n'); // Read a string until \n
   while(*pbuffer)                    // Continue until \0
      pbuffer++;
   cout << endl
        << "The string \"" << buffer
        << "\" has " << pbuffer - buffer << " characters.";
   cout << endl;
   return 0;
}
```

Here's an example of output from this example:

```
Enter a string of less than 80 characters:
The tigers of wrath are wiser than the horses of instruction.
The string "The tigers of wrath are wiser than the horses of
instruction." has 61 characters.
```

# How It Works

The program uses the pointer pbuffer rather than the array name buffer. You don't need the count variable because the pointer is incremented in the while loop until '\0' is found. When '\0' is found, pbuffer will contain the address of that position in the string. The count of the number of characters in the string is therefore difference between the address in pbuffer, and the address of the beginning of the array denoted by buffer.

You could have incremented the pointer in the loop by writing the loop like this:

```
while(*pbuffer++);          // Continue until \0
```

Now the loop contains no statements, only the test condition. This would work adequately, except that the pointer would be incremented after '\0' was encountered, so the address would be one more than the last position in the string. You would therefore need to express the count of the number of characters in the string as pbuffer-buffer-1.