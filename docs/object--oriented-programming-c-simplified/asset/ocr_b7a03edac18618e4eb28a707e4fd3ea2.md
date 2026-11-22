causes control to come out from switch. If break were not in case 2, also then default would got executed too.

```
/*PROG 3.37 TO CHECK GIVEN CHARACTER IS VOWEL OR NOT USING SWITCH CASE VER 3*/

#include <iostream.h>
#include <ctype.h>

void main( )
{
    char ch;
    cout << "Enter any character \n";
    cin >> ch;
    ch=tolower(ch);
    switch(ch)
    {
    default :
        cout << "Not a vowel\n";
        break;
    case 'a' :
    case 'e' :
    case 'i' :
    case 'o' :
    case 'u' :
        cout << "It's a vowel\n";
    }
}
OUTPUT :
Enter any character
e
It's a vowel
```

![](bbox=[0.326, 0.702, 0.672, 0.802])

# Figure 3.38. Output screen of program.

EXPLANATION : We have used inbuilt function tolower to convert a character from uppercase to lowercase. This is than stored back in ch. Header file ctype.h need to be