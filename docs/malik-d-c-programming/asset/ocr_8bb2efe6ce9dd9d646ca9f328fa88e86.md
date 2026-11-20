```
void writeTotal(ofstream& outtext, int lc, int list[])
{
    int index;

    outtext << endl << endl;
    outtext << "The number of lines = " << lc << endl;

    for (index = 0; index < 26; index++)
        outtext << static_cast<char> + static_cast<int>('A')

    << " " count = " << list[index] << endl;
} //end writeTotal
```

We now declare the algorithm for the function main.

+   MAIN ALGORITHM
+   1. Declare the variables.
+   2. Open the input file.
+   3. If the input file does not exist, exit the program.
+   4. Open the output file.
+   5. Initialize the variables, such as lineCount and the array letterCount.
+   6. Read the first character.
+   7. While (not end of input file):
+      7.1. Process the next line; call the function copyText.
+      7.2. Increment the line count. (Increment the variable lineCount.)
+      7.3. Read the next character.
+   8. Output the line count and letter counts. Call the function writeTotal.
+   9. Close the files.

# COMPLETE PROGRAM LISTING

```
//**********************************************************************
// Author: D. S. Malik
//
// Program: Line and Letter Count
// This programs reads a text, outputs the text as is, and also
// prints the number of lines and the number of times each
// letter appears in the text. An uppercase letter and a
// lowercase letter are treated as being the same; that is,
// they are tallied together.
//**********************************************************************
```