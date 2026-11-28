Every character, even the blank, has an ASCII code associated with it. Notice that the uppercase letters ‘A’-‘Z’ have different codes than the lowercase letters ‘a’-‘z’. Notice also that the ASCII code of a character representing a digit, such as ‘1’ or ‘2’, is not the same as the value of the digit itself. A complete table showing the ASCII values for all characters can be found in Appendix A.

When two characters are compared, it is actually their ASCII values that are being compared. ‘A’ < ‘B’ because the ASCII value of ‘A’ (65) is less than the ASCII value of ‘B’ (66). Likewise, ‘1’ < ‘2’ because the ASCII value of ‘1’ (49) is less than the ASCII value of ‘2’ (50). However, as Table 4-11 shows, lowercase letters have higher numbers than uppercase letters, so ‘a’ > ‘Z’. Program 4-19 shows how characters can be compared with relational operators.

# Program 4-19

```
// This program demonstrates how characters can
// be compared with the relational operators.
#include <iostream>
using namespace std;

int main()
{
   char ch;

   // Get a character from the user
   cout << "Enter a digit or a letter: ";
   ch = cin.get();

   // Determine what the user entered
   if (ch >= '0' && ch <= '9')
      cout << "You entered a digit.\n";
   else if (ch >= 'A' && ch <= 'Z')
      cout << "You entered an uppercase letter.\n";
   else if (ch >= 'a' && ch <= 'z')
      cout << "You entered a lowercase letter.\n";
   else
      cout << "That is not a digit or a letter.\n";
   return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter a digit or a letter: **t**[Enter]
You entered a lowercase letter.

**Program Output with Different Example Input Shown in Bold**
Enter a digit or a letter: **V**[Enter]
You entered an uppercase letter.