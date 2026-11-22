```
cout << "Enter a name \n";
cin >> name;
cout << "\n";
for(i = 0; name[i] != '\0'; i++)
    name[i] = name[i] + 1;
cout << "Encrypted name = " << name << "\n";
for(i = 0; name[i] != '\0'; i++)
    name[i] = name[i] - 1;
cout << "Decrypted name = " << name << "\n";
return 0;
}
```

# Input-Output:

Enter a name
Nishchith
Encrypted name = Ojtidijuj
Decrypted name = Nishchith

# Explanation

In Program 9.6, name is declared to be a string variable. It can accommodate maximum 20 characters. It is to collect a name (input). i is declared to be a variable of int type and it is to access each character of the input string. In the body of the first for loop, one is added to the ASCII value of each character of the string, i.e., name[i] = name[i] + 1. As a result, each character in the string is replaced by its next character in the alphabet of C++. Encrypted name is displayed.

In the body of the second for loop, one is subtracted from the ASCII value of each character of the string, i.e., name[i] = name[i] - 1. As a result, each character in the string is replaced by its preceding character in the alphabet of C++. As a result, the original name is obtained and is displayed.

To find the number of occurrences of a character in a string: There are two inputs to the program: (a) String of characters (b) A single character. We use an array of char type to collect a string and a variable of type char to collect a character, and we keep a counter which is incremented when a character in the string is found to match with the given character during the course of traversing of the string from the first character till the last character is encountered.

# Program 9.7 To Find the No. of Occurrences of a Character in a String

```
#include <iostream.h>
#include <stdio.h>
int main(void)
{
char str[20], ch;
int i, count;
cout << "Enter a character \n";
cin >> ch;
flush(stdin);
cout << "Enter a string \n";
cin >> str;
```