Now, let's explore the character datatype.

# Character Type

The character datatype is used to represent a single character enclosed within single quotes. This datatype follows the Unicode character set to represent the characters that can be uniquely identified by a processor. Unicode is a standard character set that supports all the characters used in various international languages. Table 3 lists the range of all the char datatype:

| Datatype | Representation | Width (bytes) | Range |
| :--- | :--- | :--- | :--- |
| char | Character | 1 | Signed: -128 to 127<br>Unsigned: 0 to 255 |

The following code snippet shows the declaration of the character type variable:

```
char ch = 'B';
```

In the preceding code snippet, the ch variable is declared and initialized with the value B. While initializing the character type variable, you must remember to enclose the character within single quotes. The char datatype can hold one character, such as a letter, digit, or punctuation mark. These characters are stored in computer memory in form of American Standard Code for Information Interchange (ASCII) value. As the ASCII value of B is 66, the value stored in the ch variable will be 66.

![](bbox=[0.21, 0.5, 0.85, 0.53])

After discussing character type variables, let's create a simple program to display the character value assigned to the char type variable ch. Listing 2 shows the declaration of the character type variable (you can find the CharEx.cpp file on the CD in the code/chapter 2 folder):

# Listing 2: Displaying the Character of the char Type Variable

```
#include <iostream.h>
#include <main()>
{
    char str = 'h';
    cout << "The character stored in the str char type variable is:" <<str;
    return 0;
}
```

Output:

The character stored in the str char type variable is:h

In Listing 2, the str char type variable is declared and assigned the h character. During the execution of the code in Listing 2, the h value is displayed.

Now, let's discuss floating point type variables.