
objects. These two case studies illustrate how to search and sort arrays of structures. Both studies develop programs for DLC, Inc., a fictional company that publishes books, DVDs, and audio CDs. DLC's inventory data, used by both programs, is stored in an array of structures.

## Creating an Abstract Array Data Type—Part 2

The `IntList` class, begun as a case study in Chapter 8, is extended to include array searching and sorting capabilities.

## 9.8 Tying It All Together: Secret Messages

Now that you know how to search through an array to locate a desired item, we can write a program to encode and decode secret messages. We will use a simple substitution cipher. This means that for each character in a message, a different character will be substituted. For example, if we substitute f for c, e for a, and x for t, then the word cat would be written ftx. Can you guess what this message says?

http://apcentral.collegeboard.com

You'll know if you run the message through the program decoder.

For this program we'll create a CodeMaker class that has encode and decode functions. When a CodeMaker object is created, the constructor will open the code.dat file that contains the character substitutions. The code.dat file is included with the program source code file, on the student CD. Be sure to place it in the project directory so the program can open and use it. There is one substitution character for each of the printable ASCII characters, which are represented by the decimal numbers 32 through 126. The program will read in these characters and store them in a one-dimensional array of characters, using the ASCII code of the original character, minus 32, as the index for the stored substitution character. So, for example, the character for ASCII character 32, a blank, will be stored in array element 0. The substitution for ASCII character 33, an exclamation point, will be in array element 1, and so forth.

The code will be hard to break because even the blank space will be represented by another character. So someone trying to read the code will not know where one word ends and the next one begins.

When the encode method is called, it is passed a string holding the message to be encoded. The method simply uses the ASCII code of each character in the string to compute the array index into its replacement character that is located. Once each character in a string has been replaced, the string is returned.

When the decode method is called, it is passed a string holding an encoded message to be turned back into its original, or plain text, form. However, this method cannot compute an index to reverse the code. Instead, for each character in the string, it must do a search of the array to locate it. When the character is found, the array subscript can be used to determine the ASCII code for that character. Once each character in the encoded string has been translated back to its original form, the string is returned.

In addition to creating the CodeMaker class, we will also write a client program that does the following:

- Have the user input a message and store it as a string.
- Call the encode function, passing it the string.
- Display the returned encoded string.
- Call the decode function, passing it the encoded string.
- Display the returned decoded string. This should equal the original message.

Program 9-8 does all of this.

### Program 9-8

```cpp
// This program encodes and decodes secret messages.
#include <iostream>
#include <fstream>
#include <cctype>
#include <cstring>
using namespace std;

class CodeMaker
{
    private:
        int size;
        char codeChar[94]; // Array to hold the subscripting
                           // for the 94 printable ASCII chars
        int findChar(char [], char);

    public:
        CodeMaker(); // Constructor
        void encode(string&);
        string decode(string&);
};

// Member function implementation section
/************************************************************
 * CodeMaker::CodeMaker - the Constructor                    *
 * ---------------------------------------------------------- *
 * This function opens the file containing the ASCII chars   *
 * from a file and stores them in the codeChar array.         *
 * It also sets member variable size.                        *
 ************************************************************/
CodeMaker::CodeMaker()
{
    size = 94;
    ifstream inFile;
    inFile.open("code.dat"); // Open the file
    for (int ascii = 32; ascii <= 127; ascii++) // Read in data
        inFile >> codeChar[ascii - 32];
    inFile.close(); // Close the file
}
```

```cpp
/*
 * CodeMaker::encode
 *
 * This method encodes and returns a clear text string.*/
string CodeMaker::encode(string s)
{
int ascii;
char newchar;
string encoded = ""; // Will hold the encoded string
for (unsigned pos = 0; pos < s.length(); pos++)
{
// Get the original character's ASCII code
ascii = (int)s[pos];
// Get the new replacement character
newchar = codeChar[ascii - 32];
// Concatenate it onto the end of the new string
encoded += newchar;
}
return encoded;
}

/*
 * CodeMaker::decode
 *
 * This method converts an encoded string back to *
 * clear text and returns it.*/
string CodeMaker::decode(string s)
{
int index;
char originalChar;
string decodedText = "";
}
```

```cpp
for (int i = 0; i < s.length(); i++)
{
    // Get the next character from the string
    char nextChar = s[i];

    // Call method to find it in the array and return its index
    index = find(codeChar, size, nextChar);

    // Get the original character by computing its ASCII code
    originalChar = (char) index + 32;

    // Concatenate this character onto the end of the
    // decoded text string being constructed
    decodedText += originalChar;
}

return decodedText;
```

/*---------------------------------------------*/
 * This method performs a linear search on *
 * a character array looking for a value. *
 * @param A[] the array to search *
 * @param size the size of the array *
 * @param value the value to search for *
 * @return CodeWarrior's findit (char A[], int size, char value)
 */
int find(char A[], int size, char value)
{
    int position = -1;
    int index = 0;
    bool found = false;

    while (index < size && !found)
    {
        if (A[index] == value) // If the value is found
            found = true; // Set the flag
        else
            position = index; // Record the value's subscript
        index++; // Go on to the next element
    }

    return position; // Return the position, or -1
}
```

```java
/* The client program that uses the CodeMaker class.*/
import java.io.*;
import java.net.*;
public class CodeMakerClient
{
   public static void main (String[] args)
   {
      String originalText, secretCode, finalText;
      CodeMaker coder = new CodeMaker();

      // Get text from the user
      System.out.print ("Enter the message to be encoded:\n");
      originalText = SavitchIn.readLine();

      // Send the text to be encoded and display the result
      secretCode = coder.encode(originalText);
      System.out.println ("Here is the encoded message:\n" + secretCode + "\n");

      // Send the encoded text back to be decoded
      finalText = coder.decode(secretCode);
      System.out.println ("Here is the decoded message:\n" + finalText + "\n");
      return;
   }
}
```

Program Output with Example Input Shown in Bold
Enter the message to be encoded.
I can write a secret message.[Enter]
Here is the encoded message.
sdA1099jy[091014[04[10423904f
Here is the decoded message.
I can write a secret message.

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. The ______ search algorithm steps sequentially through an array, comparing each item with the search value.
- 2. The ______ search algorithm repeatedly divides the portion of an array being searched in half.
- 3. The ______ search algorithm is adequate for small arrays but not large
