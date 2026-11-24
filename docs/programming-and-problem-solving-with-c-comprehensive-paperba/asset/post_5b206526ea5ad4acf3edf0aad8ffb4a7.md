
## SOFTWARE MAINTENANCE CASE STUDY: Substituting Binary Search for Linear Search

MAINTENANCE TASK: In Chapter 13, we presented two algorithms that are often applied to values in an array: sorting and searching. If the values in an array are sorted, there is a better searching algorithm: binary search. Replace the sequential search used in the searching example in Chapter 13 with a binary search.

CHANGES: Here is a skeleton of that program to remind us of the processing. The function prototype and function call that are to be replaced are shaded. These clearly must be changed.

```
bool Search(string words[], int numWords, string aWord);
// Post: Returns true if aWord is in words; false otherwise

main ()
{
   // Declarations and definitions
   while (inFile)
   {
      numWords++;
      inFile >> words[numWords];
   }

   cout << "Enter a word; enter Quit to stop processing" << endl;
   cin >> aWord;
   while (aWord != "Quit")
   {
      if (Search(words, numWords, aWord))
         cout << aWord << " was found" << endl;
      else
         cout << aWord << " was not found" << endl;
      cout << "Enter a word; enter Quit to stop processing" << endl;
      cin >> aWord;
   }
}
```

Are there any other places that require changing? Yes: The words in the array must be sorted if the binary search algorithm is to be used. We can use the selection sort algorithm we coded in Chapter 13. The only change required is to change the data type of the values to be sorted from int to string.

BINARY SEARCH ALGORITHM: Now let’s look at the binary search algorithm itself. Think of how you might go about finding a name in a phone book, and you can get an idea of a faster way to search. Let’s look for the name “David.” We open the phone book to the middle and see that the names there begin with M. M is larger than D, so we search the first half of the phone book, the section that contains A to M. We turn to the middle of the first half and see that the names there begin with G. G is larger than D, so we search the first half of this section, from A to G. We turn to the middle page of this section, and find that the names there begin with C. C is smaller than D, so we search the second half of this section—that is, from D to G—and so on, until we are down to the single page that contains the name “David.” This algorithm is illustrated in FIGURE 18.4.

How can we translate this by-hand algorithm into operations on an array? We can define two integer values first and last that bracket where in the array the item for which we are looking might be. We then compute the index of the middle item [middle] in the bracketed portion of the array and compare the value at that place to the one for which we are looking. If the values are the same, we have found what we are looking for. If the value in that place is greater, we then look in the array from first to middle-1.

![](img/072322c3be4443731901ac3fb2a79d1a_1000_0.png)

### FIGURE 18.4 A Binary Search of the Phone Book

If the value in that place is less, we look in the array from middle+1 to last. How do we know when the value isn't there? When first is greater than last, we know the item is not in the array. Let's express the algorithm in terms of our problem: searching for a word in an array of words.

```
BinarySearch (in string words[], aWord, first, last)
Return value: Boolean

IF first > last
    Return false
ELSE
    Set middle to (first + last) / 2
    IF words[middle] is equal to aWord
        Return true
ELSE
   IF words[middle] comes after aWord
      Search words[first]..words[middle-1]
   ELSE
      Search words[middle+1]..words[last]
```

This certainly looks like a recursive solution. There are two base cases: when we find the item and when we know it isn't there. What is the general case? There are two: when we look in the first half and when we look in the last half. So the two statements "Search ..." become calls to the same binary search algorithm with changing parameters. Here is the revised program and the results.

```
// This program reads words from a file, storing
// them into an array. The array is sorted.
// The user is prompted to enter a word. The program
// reports whether or not the word was in the array
// of words.
//
#include <iostream>
#include <fstream>   // For ifstream
#include <string>    // For string class
using namespace std;

void sort(string grades[], int numGrades);
// Post: Values in grades have been put into numeric order

bool BinarySearch(string words[], string aWord, int first, int last);
// Post: Returns true if aWord is in words; false otherwise

int main ()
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
       cout << "Enter a word; enter Quit to stop processing" << endl;
       cin >> aWord;
   }
   return 0;
}

void sort(string grades[], int numGrades)
// Post: Straight selection sort has been used to sort the values
{
    string temp;
    int passCount; // Outer loop control variable
    int searchIndex; // Inner loop control variable
    int minIndex; // Index of minimum so far
    for (passCount = 0; passCount < numGrades - 1; passCount++)
    {
        minIndex = passCount;
        // Find the index of the smallest component
        // in grades[passCount..numGrades-1]
        for (searchIndex = passCount + 1; searchIndex < numGrades;
            searchIndex++)
        if (grades[searchIndex] < grades[minIndex])
            minIndex = searchIndex;
        // Swap data[minIndex] and data[passCount]
        temp = grades[minIndex];
        grades[minIndex] = grades[passCount];
        grades[passCount] = temp;
    }
}

bool BinarySearch(string words[], string aWord, int first, int last)
// Binary search is used
{
    int middle;
    if (first > last)
        return false;
else
{
   middle = (first + last) / 2;
   if (words[middle] == aWord)
      return true;
   else
      if (words[middle] > aWord)
         return BinarySearch(words, aWord, first, middle-1);
      else
         return BinarySearch(words, aWord, middle+1, last);
}
```

Input file: Words.in

```
red
blue
gold
yellow
black
silver
purple
green
violet
orange
white
```

Interactive input:

```
Enter a word; enter Quit to stop processing
green
green was found
Enter a word; enter Quit to stop processing
gray
gray was not found
Enter a word; enter Quit to stop processing
red
red was found
Enter a word; enter Quit to stop processing
white
white was found
Enter a word; enter Quit to stop processing
Quit
```

## 18.5 Recursion Using Pointer Variables

The recursive algorithm for printing a one-dimensional array could have been implemented much more easily using iteration. Now we look at two algorithms that cannot be handled more easily with iteration: printing a linked list in reverse order and creating a duplicate copy of a linked list. We call the external pointer to the list `listPtr`.

### Printing a Dynamic Linked List in Reverse Order

![](img/072322c3be4443731901ac3fb2a79d1a_1004_0.png)

Printing a linked list in order from first to last is easy. We set a running pointer (`ptr`) equal to `listPtr` and cycle through the list until `ptr` becomes NULL.

```
Print List (in listPtr)
Get ptr to listPtr
WHILE ptr is not NULL
  Print ptr->component
  Set ptr to ptr->link
```

To print the list in reverse order, we must print the value in the last node first, then the value in the next-to-last node, and so on. Another way of expressing this process is to say that we do not print a value until the values in all the nodes following it have been printed. We might visualize the process as the first node's turning to its neighbor and saying, “Tell me when you have printed your value. Then I’ll print my value.” The second node says to its neighbor, “Tell me when you have printed your value. Then I’ll print mine.” That node, in turn, says the same to its neighbor, and so on, until there is nothing to print.

Because the number of neighbors gets smaller and smaller, we seem to have the makings of a recursive solution. The end of the list is reached when the running pointer is NULL. When that happens, the last node can print its value and send the message back to the one before it. That node can then print its value and send the message back to the one before it, and so on.

```
RevPrint (in listPtr)
IF listPtr is not NULL
  RevPrint rest of nodes in list
  Print current node in list
```
