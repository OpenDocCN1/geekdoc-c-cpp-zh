12.3 Assume the constant SIZE has value 16. What will the following program segment display?

```
```cpp
char string1[SIZE] = "Have a ";
char string2[] = "nice day";
strcat(string1, string2);
cout << string1 << endl;
cout << string2 << endl;
```
```

12.4 Write a statement that will copy the string “Beethoven” to the array composer.

12.5 Write code that uses the cin.getline function read a line of input into an array of characters, and then prints the number of ‘e’ characters in the input.

12.6 Indicate whether the following strcmp function calls will return 0, a negative number, or a positive number. Refer to the ASCII table in Appendix A if necessary.

+   A) strcmp("ABC", "abc");
+   B) strcmp("Jill", "Jim");
+   C) strcmp("123", "ABC");
+   D) strcmp("Sammy", "Sally");

12.7 Complete the if statements in the following program skeleton.

```
```cpp
#include <iostream>
using namespace std;

int main()
{
   const int LENGTH = 20;
   char iceCream[LENGTH];
   cout << "What flavor of ice cream do you like best? ";
   cout << "Chocolate, Vanilla, or Pralines and Pecan? ";
   cin.getline(iceCream, LENGTH);
   cout << "Here is the number of fat grams for a half ";
   cout << "cup serving:\n";
   // Finish the following if-else statement
   // so the program will select the ice cream entered
   // by the user
   //
   if (/* insert your code here */)
      cout << "Chocolate: 9 fat grams.\n";
   else if (/* insert your code here */)
      cout << "Vanilla: 10 fat grams.\n";
   else if (/* insert your code here */)
      cout << "Pralines and Pecan: 14 fat grams.\n";
   else
      cout << "That's not one of our flavors!\n";
   return 0;
}
```
```