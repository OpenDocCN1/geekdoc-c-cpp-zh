
indicates that the function takes two C-strings as parameters (recall that char * is the type of C-string) and returns an integer result. The value of the result is set according to the following convention:

- The result is zero if the two strings are equal on a character by character basis
- The result is negative if string1 comes before string2 in alphabetical order
- The result is positive if string1 comes after string2 in alphabetical order

Here is an example of the use of strcmp to determine if two strings are equal:

```
if (strcmp(string1, string2) == 0)
    cout << "The strings are equal";
else
    cout << "The strings are not equal";
```

Program 12-4, which incorrectly tested two C-strings with a relational operator, can be correctly rewritten with the strcmp function, as shown in Program 12-5.

## Program 12-5

```
1 // This program correctly tests two C-strings for
2 // equality with the strcmp function.
3 #include <iostream>
4 #include <cstring>
5 using namespace std;
6
7 int main()
8 {
9 // Two arrays for two strings
10 const int LENGTH = 40;
11 char firstString[LENGTH], secondString[LENGTH];
12
13 // Read two strings
14 cout << "Enter a string: ";
15 cin.getline(firstString, LENGTH);
16 cout << "Enter another string: ";
17 cin.getline(secondString, LENGTH);
18
19 // Compare the strings for equality with strcmp
20 if (strcmp(firstString, secondString) == 0)
21 cout << "You entered the same string twice.\n";
22 else
23 cout << "The strings are not the same.\n";
24
25 return 0;
26 }
```

Program Output with Example Input Shown in Bold
Enter a string: Alfonso[Enter]
Enter another string: Alfonso[Enter]
You entered the same string twice.

The function strcmp is case sensitive when it compares strings. If the user enters “Dog” and “dog” in Program 12-5, it will report they are not the same. Some compilers provide nonstandard versions of strcmp that perform case-insensitive comparisons. Such functions work identically to strcmp except the case of the characters is ignored.

Program 12-6 is a more practical example of how strcmp can be used. It asks the user to enter the number of the computer part they wish to purchase. The part number contains digits, letters, and a hyphen, so it must be stored as a string. Once the user enters the part number, the program displays its price.

## Program 12-6

```
// This program uses strcmp to compare the string entered
// by the user with the valid part numbers.
#include <iostream>
#include <cstring>
#include <iomanip>
using namespace std;

int main()
{
   // Price of items
   const double A_PRICE = 49.0, B_PRICE = 69.95;

   // Character array for part number
   const int PART_LENGTH = 8;
   char partNum[PART_LENGTH];

   // Instruct the user to enter a part number
   cout << "The computer part numbers are:\n";
   cout << "\tBlu-ray Disk Drive, part number S147-29A\n";
   cout << "\tWireless Router, part number S147-29B\n";
   cout << "Enter the part number of the item you\n";
   cout << "wish to purchase: ";

   // Read a part number of at most 8 characters
   cin >> setw(9);
   cin >> partNum;

   // Determine what user entered using strcmp
   // and print its price
   cout << showpoint << fixed << setprecision(2);
   if (strcmp(partNum, "S147-29A") == 0)
      cout << "The price is $" << A_PRICE << endl;
   else if (strcmp(partNum, "S147-29B") == 0)
      cout << "The price is $" << B_PRICE << endl;
   else
      cout << partNum << " is not a valid part number.\n";

   return 0;
}
```

### Program 12-6 (continued)

```
Program Output with Example Input Shown in Bold
The computer part numbers are:
  Blu-ray Disk Drive, part number S147-29A
  Wireless Router, part number S147-29B
Enter the part number of the item you
wish to purchase: S147-29A[Enter]
The price is $49.00
```

## Using ! with strcmp

Some programmers prefer to use the logical NOT operator with strcmp when testing strings for equality. Since 0 is considered logically false, the ! operator converts that value to true. The expression !strcmp(string1, string2) will return true when both strings are the same and false when they are different. The two following statements have exactly the same effect when executed.

```
if(strcmp(str1, str2) == 0) cout << "equal";
if(!strcmp(str1, str2)) cout << "equal";
```

## Sorting Strings

Because strcmp returns information on the relative alphabetic order of the two strings being compared, it can be used to sort lists of C-strings. Program 12-7 is a simple illustration of this: it asks the user to enter two names, which are then printed in ascending alphabetic order.

## Program 12-7

```
// This program uses the return value of strcmp to
// alphabetically order two strings entered by the user.
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
    // Two arrays to hold two strings
    const int NAME_LENGTH = 30;
    char name1[NAME_LENGTH], name2[NAME_LENGTH];
    // Read two strings
    cout << "Enter a name (last name first): ";
    cin.getline(name1, NAME_LENGTH);
    cout << "Enter another name: ";
    cin.getline(name2, NAME_LENGTH);
```

### Program 12-7 (continued)

```
// Print the two strings in alphabetical order
cout << "Here are the names sorted alphabetically:\n";
if (strcmp(name1, name2) < 0)
    cout << name1 << endl << name2 << endl;
else if (strcmp(name1, name2) > 0)
    cout << name2 << endl << name1 << endl;
else
    cout << "You entered the same name twice!\n";
return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter a name (last name first): Smith, Richard[Enter]
Enter another name: Jones, John[Enter]
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

Table 12-1 summarizes the string-handling functions discussed here, as well as others. (All the functions listed require the cstring header file.)

## Table 12-1 (See your C++ reference manual for more information on these functions.)

| Function | Description |
| :--- | :--- |
| strlen | Accepts a C-string as an argument. Returns the length of the C-string (not including the null terminator). Example Usage: len = strlen(name); |
| strcat | Accepts two C-strings as arguments. The function appends the contents of the second string to the first C-string. (The first string is altered, the second string is left unchanged.) Example Usage: strcat(string1, string2); |
| strcpy | Accepts two C-strings as arguments. The function copies the second C-string to the first C-string. The second C-string is left unchanged. Example Usage: strcpy(string1, string2); |
| strncpy | Copies at most n characters of string2 to string1. If string2 has fewer than n characters, then string1 is padded with '\0' characters until a total of n characters have been written to it. If string2 has n or more characters, then the first n characters are copied and string1 is not null-terminated. Example Usage: strncpy(string1, string2, n); |
| strcmp | Accepts two C-string arguments. If string1 and string2 are the same, this function returns 0. If string2 is alphabetically greater than string1, it returns a negative number. If string2 is alphabetically less than string1, it returns a positive number. Example Usage: if (strcmp(string1, string2)) |
| strstr | Searches for the first occurrence of string2 in string1. If an occurrence of string2 is found, the function returns a pointer to it. Otherwise, it returns a NULL pointer (address 0). Example Usage: cout << strstr(string1, string2); |

## The strstr Function

The last function in Table 12-1 is strstr, which searches for a string inside of a string. For instance, it could be used to search for the string “seven” inside the larger string “Four score and seven years ago.” The function’s first argument is the string to be searched, and the second argument is the string to look for. If the function finds the second string inside the first, it returns the address of the occurrence of the second string within the first string. Otherwise it returns the address 0, or the NULL address. Here is an example:

```
char array[] = "Four score and seven years ago";
char *strPtr;
cout << array << endl;
strPtr = strstr(array, "seven"); // search for "seven"
cout << strPtr << endl;
```

In the preceding program segment strstr will locate the string “seven” inside the string “Four score and seven years ago.” It will return the address of the first character in “seven”, which will be stored in the pointer variable strPtr. If run as part of a complete program, the segment will display the following:

```
Four score and seven years ago
seven years ago
```

The strstr function can be useful in any program that must locate information inside one or more strings. Program 12-8, for example, stores a database of product numbers and descriptions in an array of C-strings. It allows the user to look up a product description by entering all or part of its product number.

## Program 12-8

```
// This program uses the strstr function to search an array
// of strings for a name.
#include <iostream>
#include <cstring> // For strstr
using namespace std;

int main()
{
   const int   N_ITEMS = 5,      // Maximum number of items
               S_LENGTH = 31;    // maximum length of description

   // Array of product descriptions
   char prods[N_ITEMS][S_LENGTH] = {"TV327  31 inch Television",
                                    "CD257  CD Player",
                                    "TA677  Answering Machine",
                                    "CS109  Car Stereo",
                                    "PC955  Personal Computer"};
```

(program continues)
