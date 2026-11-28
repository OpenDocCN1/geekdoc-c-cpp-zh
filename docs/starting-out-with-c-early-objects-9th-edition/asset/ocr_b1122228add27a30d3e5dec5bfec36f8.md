The code will be hard to break because even the blank space will be represented by another character. So someone trying to read the code will not know where one word ends and the next one begins.

When the encode method is called, it is passed a string holding the message to be encoded. The method simply uses the ASCII code of each character in the string to compute the array index where its replacement character is located. Once each character in the string has been replaced, the string is returned.

When the decode method is called, it is passed a string holding an encoded message to be turned back into its original, or plain text, form. However, this method cannot compute an index to reverse the code. Instead, for each character in the string, it must do a search of the array to locate it. When the character is found, its array subscript can be used to compute the ASCII value of the original character. Once each character in the encoded string has been translated back to its original form, the string is returned.

In addition to creating the CodeMaker class, we will also write a client program that does the following:

+   • Creates a CodeMaker object.
+   • Has the user input a message and store it as a string.
+   • Calls the encode function, passing it the string.
+   • Displays the returned encoded string.
+   • Calls the decode function, passing it the encoded string.
+   • Displays the returned decoded string. This should equal the original message.

Program 9-8 does all of this.

# Program 9-8

```
// This program encodes and decodes secret messages.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class CodeMaker
{
   private:
      int size;
      char codeChar[94];   // Array to hold the substitutions
                           // for the 94 printable ASCII chars
      int findIt(char[], int, char);

   public:
      CodeMaker();
      string encode(string);
      string decode(string);
};

// Member function implementation section
```