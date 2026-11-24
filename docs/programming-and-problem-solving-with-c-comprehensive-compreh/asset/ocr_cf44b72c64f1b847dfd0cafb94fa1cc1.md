```
//********************************************************************
// Rich Uncle Program
// Percentage of characters in the file that belong to five categories:
// uppercase characters,lowercase characters, decimal digits, blanks,
// and end-of-sentence punctuation marks
// Assumptions: Input file is not empty and percentages are based
// on total number of characters in the file
//********************************************************************

#include <fstream>
#include <iostream>
#include <iomanip>
#include <cctype>

using namespace std;

int main()
{
// Prepare files for reading and writing
ifstream text;
char character;

// Declare and initialize counters
int uppercaseCounter = 0; // Number of uppercase letters
int lowercaseCounter = 0; // Number of lowercase letters
int blankCounter = 0; // Number of blanks
int digitCounter = 0; // Number of digits
int punctuationCounter = 0; // Number of end - '.', '?', '!'
int allElseCounter = 0; // Remaining characters

string inFileName; // User-specified Input file name
cout << "Enter the name of the file to be processed" << endl;
cin >> inFileName;
text.open(inFileName.c_str());
if (!text)
{
cout << "File did not open successfully." << endl;
return 1;
}
}
```