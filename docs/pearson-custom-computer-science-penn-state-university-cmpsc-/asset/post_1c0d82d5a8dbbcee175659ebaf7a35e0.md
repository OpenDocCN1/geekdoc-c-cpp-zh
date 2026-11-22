
```cpp
// Array of products
char products[NUM_PRODS][LENGTH] = 
{
	"TV327 31-inch Television",
	"CD257 CD Player",
	"TA677 Answering Machine",
	"CS109 Car Stereo",
	"PC955 Personal Computer" };

char lookUp[LENGTH]; // To hold user's input
char *strPtr = nullptr; // To point to the found product
int index; // Loop counter

// Prompt the user for a product number.
cout << "\tProduct Database\n";
cout << "Enter a product number to search for: ";
cin.getline(lookUp, LENGTH);

// Search the array for a matching substring
for (index = 0; index < NUM_PRODS; index++)
{
	strPtr = strstr(products[index], lookUp);
	if (strPtr != nullptr)
		break;
}

// If a matching substring was found, display the product info.
if (strPtr != nullptr)
	cout << products[index] << endl;
else
	cout << "No matching product was found.\n";

return 0;
}
```

### Program Output with Example Input Shown In Bold

```
Product Database
Enter a product to search for: CS [Enter]
CS109 Car Stereo
```

### Program Output with Different Example Input Shown In Bold

```
Product Database
Enter a product to search for: AB [Enter]
No matching product was found.
```

Table 3 summarizes the string-handling functions discussed here, as well as the strcmp function. (All the functions listed require the cstring header file.)

In Program 6, the for loop in lines 30 through 35 cycles through each C-string in the array calling the following statement:

```
strPtr = strstr(prods[index], lookUp);
```

The strstr function searches the string referenced by prods[index] for the name entered by the user, which is stored in lookUp. If lookUp is found inside prods[index], the function returns its address. In that case, the following if statement causes the for loop to terminate:

```
if (strPtr != nullptr)
   break;
```

Outside the loop, the following if else statement in lines 38 through 41 determines whether the string entered by the user was found in the array. If not, it informs the user that no matching product was found. Otherwise, the product names and descriptions are displayed:

```
if (strPtr == nullptr)
   cout << "No matching product was found.\n";
else
   cout << prods[index] << endl;
```

## The strcmp Function

Because C-strings are stored in char arrays, you cannot use the relational operators to compare two C-strings. To compare C-strings, you should use the library function strcmp. This function takes two C-strings as arguments and returns an integer that indicates how the two strings compare to each other. Here is the function's prototype:

```
int strcmp(char *string1, char *string2);
```

The function takes two C-strings as parameters (actually, pointers to C-strings) and returns an integer result. The value of the result is set accordingly:

- The result is zero if the two strings are equal on a character-by-character basis
- The result is negative if string1 comes before string2 in alphabetical order
- The result is positive if string1 comes after string2 in alphabetical order

Here is an example of the use of strcmp to determine if two strings are equal:

```
if (strcmp(string1, string2) == 0)
   cout << "The strings are equal.\n";
else
   cout << "The strings are not equal.\n";
```

Program 7 shows a complete example.

## Program 7

```cpp
1 // This program tests two C-strings for equality
2 // using the strcmp function.
3 #include <iostream>
4 #include <cstring>
5 using namespace std;
int main()
{
   // Two arrays for two strings.
   const int LENGTH = 40;
   char firstString[LENGTH], secondString[LENGTH];

   // Read two strings.
   cout << "Enter a string: ";
   cin.getline(firstString, LENGTH);
   cout << "Enter another string: ";
   cin.getline(secondString, LENGTH);

   // Compare the strings for equality with strcmp.
   // (strcmp(firstString, secondString) == 0)
   cout << "You entered the same string twice.\n";
   else
       cout << "The strings are not the same.\n";

   return 0;
}
```

### Program Output with Example Input Shown In Bold

Enter a string: Alfonso [Enter]
Enter another string: Alfonso [Enter]
You entered the same string twice.

The strcmp function is case sensitive when it compares strings. If the user enters “Dog” and “dog” in Program 7, it will report they are not the same. Most compilers provide non-standard versions of strcmp that perform case-insensitive comparisons. For instance, some compilers provide a function named stricmp that works identically to strcmp except the case of the characters is ignored.

Program 8 is a more practical example of how strcmp can be used. It asks the user to enter the part number of the stereo they wish to purchase. The part number contains digits, letters, and a hyphen, so it must be stored as a string. Once the user enters the part number, the program displays the price of the stereo.

## Program 8

```cpp
// This program uses strcmp to compare the string entered
// by the user with the valid stereo part numbers.
#include <iostream>
#include <cstring>
#include <iomanip>
using namespace std;

int main()
{
   // Price of parts.
   const double A_PRICE = 249.0,
                B_PRICE = 299.0;

   // Character array for part number.
   const int PART_LENGTH = 8;
   char partNum[PART_LENGTH];

   // Instruct the user to enter a part number.
   cout << "The stereo part numbers are:\n"
   << "\tBoom Box, part number S147-29A\n"
   << "\tShelf Model, part number S147-29B\n"
   << "Enter the part number of the stereo you\n"
   << "wish to purchase: ";

   // Read a part number of at most 8 characters.
   cin >> partNum;

   // Determine what user entered using strcmp
   // and print its price.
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

### Program Output with Example Input Shown In Bold

The stereo part numbers are:
Boom Box, part number S147-29A
Shelf Model, part number S147-29B
Enter the part number of the stereo you
wish to purchase: **S147-29B [Enter]**
The price is $299.00

### Using ! with strcmp

Some programmers prefer to use the logical NOT operator with strcmp when testing strings for equality. Because 0 is considered logically false, the ! operator converts that value to true. The expression !strcmp(string1, string2) returns true when both strings are the same, and false when they are different. The two following statements perform the same operation:

```
if (strcmp(firstString, secondString) == 0)
if (!strcmp(firstString, secondString))
```

## Sorting Strings

Programs are frequently written to print alphabetically sorted lists of items. For example, consider a department store computer system that keeps customers' names and addresses in a file. The names do not appear in the file alphabetically but in the order the operator entered them. If a list were to be printed in this order, it would be very difficult to locate any specific name. The list would have to be sorted before it was printed.

Because the value returned by strcmp is based on the relative alphabetic order of the two strings being compared, it can be used in programs that sort strings. Program 9 asks the user to enter two names, which are then printed in alphabetic order.

## Program 9

```cpp
// This program uses the return value of strcmp to
// alphabetically sort two strings entered by the user.
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
   // Two arrays to hold two strings.
   const int NAME_LENGTH = 30;
   char name1[NAME_LENGTH], name2[NAME_LENGTH];

   // Read two strings.
   cout << "Enter a name (last name first): ";
   cin.getline(name1, NAME_LENGTH);
   cout << "Enter another name: ";
   cin.getline(name2, NAME_LENGTH);

   // Print the two strings in alphabetical order.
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

Enter a name (last name first): Smith, Richard [Enter]
Enter another name: Jones, John [Enter]
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

Table 3 provides a summary of the C-string handling functions that we have discussed. All of the functions listed require the cstring header file.

## Table 3

| Function | Description |
| :--- | :--- |
| strlen | Accepts a C-string or a pointer to a C-string as an argument. Returns the length of the C-string (not including the null terminator).<br>Example Usage: len = strlen(name); |
| strcat | Accepts two C-strings or pointers to two C-strings as arguments. The function appends the contents of the second string to the first C-string. (The first string is altered, the second string is left unchanged.)<br>Example Usage: strcat(string1, string2); |
