characters, are assigned a unique number. The most commonly used method for encoding characters is ASCII, which stands for the American Standard Code for Information Interchange. (There are other codes, such as EBCDIC, which are used by many IBM mainframes.)

When a character is stored in memory, it is actually the numeric code that is stored. When the computer is instructed to print the value on the screen, it displays the character that corresponds with the numeric code.

You may want to refer to Appendix A, which shows the ASCII character set. Notice that the number 65 (the number for A, 66 is the code for B, and so on). Program 2-11 demonstrates that when you work with characters, you are actually working with numbers.

# Program 2-11

```
// This program demonstrates the close relationship between
// characters and integers.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << endl;
   cout << static_cast<int>(letter) << endl;
   return 0;
}
```

Figure 2-4 illustrates that when you think of