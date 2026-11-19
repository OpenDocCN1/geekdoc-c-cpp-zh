cin.unget() method to step back one character on every other cin.get() through the user's input data.

```
#include <iostream>
using namespace std;

int main ( ) {
char x = ' ';
int count = 0;
cout << "Enter input characters ";
while (x != '\n')
{
x = cin.get();
if (x != '\n')
{
cout << x << endl;
count++;
if (count%2)
cin.unget();
}
}
cout << "The count of input characters is " << count << endl;
return 0;
}
```

A user dialog with this program running on Windows is as follows:

```
Enter input characters asd
a
a
s
s
d
d
The count of input characters is 6
```

# 6.2 Arrays of Characters

Arrays of characters can be defined in a C++ program, just like arrays of other variable types. Such arrays share with arrays of other types the same rules for handling arrays. They are defined using the variable type char and one or more pairs of square brackets