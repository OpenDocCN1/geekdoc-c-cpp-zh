# SOFTWARE MAINTENANCE CASE STUDY: Substituting Binary Search for Linear Search

This certainly looks like a recursive solution. There are two base cases: when we find the item and when we know it isn’t there. What is the general case? There are two: when we look in the first half and when we look in the last half. So the two statements “Search...” become calls to the same binary search algorithm with changing parameters. Here are the revised program and the results:

```
// This program reads words from a file, storing
// them into an array. The array is sorted.
// The user is prompted to enter a word. The program
// reports whether the word was in the array
// of words.
//****************************************************
#include <iostream>
#include <fstream> // For ifstream
#include <string> // For string class
using namespace std;

void sort(string grades[], int numGrades);
// Post: Values in grades have been put into numeric order

bool BinarySearch(string words[], string aWord, int first,
int last);
// Post: Returns true if aWord is in words, false otherwise

int main()
{
ifstream inFile;
inFile.open("Words.in");
string words[30];
int numWords = 0;
string aWord;
inFile >> words[0];
while (inFile)
{
numWords++;
inFile >> words[numWords];
}
sort(words, numWords);
cout << "Enter a word; enter Quit to stop processing" << endl;
cin >> aWord;
while (aWord != "Quit")
{
if (BinarySearch(words, aWord, 0, numWords))
cout << aWord << " was found" << endl;
else
cout << aWord << " was not found" << endl;
}
```