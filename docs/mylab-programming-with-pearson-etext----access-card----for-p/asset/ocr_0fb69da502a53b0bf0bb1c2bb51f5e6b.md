"Enter the number of candy bars in a package\n"

Be sure to notice that string constants are placed inside of double quotes, while constants of type char are placed inside of single quotes. The two kinds of quotes mean different things. In particular, 'A' and "A" mean different things. 'A' is a value of type char and can be stored in a variable of type char. "A" is a string of characters. The fact that the string happens to contain only one character does not make "A" a value of type char. Also notice that, for both strings and characters, the left and right quotes are the same.

The use of the type char is illustrated in the program shown in Display 2.4. Notice that the user types a space between the first and second initials. Yet the program skips over the blank and reads the letter B as the second input character. When you use cin to read input into a variable of type char, the computer skips over all blanks and line breaks until it gets to the first nonblank character and reads that nonblank character into the

# DISPLAY 2.4 The Type char

```
#include <iostream>
using namespace std;
int main( )
{
   char symbol1, symbol2, symbol3;

   cout << "Enter two initials, without any periods:\n";
   cin >> symbol1 >> symbol2;
   cout << "The two initials are:\n";
   cout << symbol1 << symbol2 << endl;
   cout << "Once more with a space:\n";
   symbol3 = ' ';
   cout << symbol1 << symbol3 << symbol2 << endl;
   cout << "That's all.";
   return 0;
}
```

# Sample Dialogue

Enter two initials, without any periods:
J B
The two initials are:
JB
Once more with a space:
J B
That's all.