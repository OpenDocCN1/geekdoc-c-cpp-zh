# EXAMPLE

```
char ch;
```

```
ch = cin.get();
```

The variable ch collects the character accepted by the function get().

```
cin.get(ch);
```

The argument ch collects the character.

The put() is a member function of the ostream class. It is to display a character on the output device.

```
cout.put(ch);
```

displays the character stored in the variable ch.

# Program 17.1 To Illustrate get() and put() Member Functions

```
#include <iostream.h>
int main(void)
{
char ch;
cout << "Enter a line of text \n";
cin.get(ch);
while (ch != '\n')
{
cout.put(ch);
cin.get(ch);
}
return 0;
}
```

# Input-Output:

Enter a line of text
C++ Programming is funny
C++ Programming is funny

The getline() and write() member functions: The member function getline() enables us to accept a string up to a new line character. Even the white spaces can be part of the input string.

# EXAMPLE

```
char str[30];
```

```
cin.getline(str, 30);
```

accepts a line of text into the string variable str.