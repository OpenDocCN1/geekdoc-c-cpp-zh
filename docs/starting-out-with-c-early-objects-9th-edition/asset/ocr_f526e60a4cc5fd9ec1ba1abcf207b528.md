# Program 3-23

```
// This program displays the user's name surrounded by stars.
// It uses the + operator and several string class member functions.
#include <iostream>
#include <string> // Header file needed to use string objects
using namespace std;

int main()
{
   string firstName, lastName, fullName;
   string stars;
   int numStars;

   cout << "Please enter your first name: ";
   getline(cin, firstName);

   cout << "Please enter your last name: ";
   getline(cin, lastName);

   fullName = firstName + " " + lastName;

   numStars = fullName.length();
   stars.assign(numStars, '*');

   cout << endl;
   cout << stars << endl;
   cout << fullName << endl;
   cout << stars << endl;
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Please enter your first name: Mary Lou[Enter]
Please enter your last name: St. Germaine[Enter]
**********************************
Mary Lou St. Germaine
**********************************

# Using C-Strings

In C, and in C++ prior to the introduction of the string class, strings were stored as a set of individual characters. A group of contiguous 1-byte memory cells was set up to hold them, with each cell holding just one character of the string. A group of memory cells like this is called an array. You will learn more about arrays in Chapter 8, but for now all you need to know is how to set one up and use it to hold and work with the characters that make up a string.

Because this was the way to create a string variable in C, a string defined in this manner is called a C-string. Here is a statement that defines word to be an array of characters that will hold a C-string and initializes it to "Hello".

```
char word[10] = "Hello";
```