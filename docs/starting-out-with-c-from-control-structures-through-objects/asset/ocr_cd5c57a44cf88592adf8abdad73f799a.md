# Program 10-9

```
// This program uses the return value of strcmp to
// alphabetically sort two strings entered by the user.
#include <iostream>
#include <string>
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
   {
      cout << name1 << endl << name2 << endl;
   }
   else if (strcmp(name1, name2) > 0)
   {
      cout << name2 << endl << name1 << endl;
   }
   else
      cout << "You entered the same name twice!\n";

   return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter a name (last name first): **Smith, Richard [Enter]**
Enter another name: **Jones, John [Enter]**
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

Table 10-3 provides a summary of the C-string handling functions that we have discussed. All of the functions listed require the cstring header file.

# Table 10-3

| Function | Description |
| :--- | :--- |
| strlen | Accepts a C-string or a pointer to a C-string as an argument. Returns the length of the C-string (not including the null terminator.)<br>_Example Usage:_ `len = strlen(name);` |
| strcat | Accepts two C-strings or pointers to two C-strings as arguments. The function appends the contents of the second string to the first C-string. (The first string is altered, the second string is left unchanged.)<br>_Example Usage:_ `strcat(string1, string2);` |