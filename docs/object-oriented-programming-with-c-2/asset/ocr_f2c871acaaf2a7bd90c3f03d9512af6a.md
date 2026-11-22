```
// Finding the no. of occurrences of c in str begins
count = 0;
for(i = 0; str[i] != '\0'; i++)
    if(str[i] == ch)
        count++;
// Finding the no. of occurrences of c in str ends
cout << "No. of Occurrences of " << ch << " in " << str << " = " << count;
return 0;
}
```

Input-Output:
Enter a character
m
Enter a string
Programming
No. of Occurrences of m in Programming = 2

# Explanation

In Program 9.7, str is declared to be a string variable of size 20. It can thus accommodate 20 characters and is to collect a string (input). ch is declared to be a variable of char type and it is to collect a character (input), the no. of occurrences of which in str is to be found. i and count are declared to be variables of int type. The variable i is to traverse the characters in str and count is to collect the no. of occurrences of ch in str (output).

After a string is accepted into str , a for loop is set up to traverse each character of the string. Within the body of the loop, each character of the string is checked against ch for equality. In case of a match, the variable count is incremented. When the loop exits, the variable count will have the no. of occurrences of the given character in the given string.

**To count the no. of upper case, lower case letters, digits and special characters in a string:** There is only one input to the program, i.e., a string of characters. We use an array of char type to collect a string and we keep separate counters which are incremented when a character in the string is found to lie within the range of respective category of characters during the course of traversing of the string from the first character till the last character is encountered.

# Program 9.8 To Count The No. of Upper Case, Lower Case Letters, Digits and Special Characters in a String

```
#include <iostream.h>
#include <ctype.h>
#include <string.h>
int main(void)
{
    char str[40];
    int uc, lc, dc, sc, length, i;
```