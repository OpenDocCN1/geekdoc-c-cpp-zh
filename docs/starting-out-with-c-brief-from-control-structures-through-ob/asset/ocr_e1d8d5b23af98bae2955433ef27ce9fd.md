There are two important points to remember about the way cin handles field widths:

+   - The field width only pertains to the very next item entered by the user.
+   - cin stops reading input when it encounters a whitespace character. Whitespace characters include the [Enter] key, space, and tab.

# Reading a “Line” of Input

cin provides a member function to read a string containing spaces. The function is called getline, and its purpose is to read an entire “line” of text, until the [Enter] key is pressed. Here is an example of how it is used:

```
cin.getline(sentence, 20);
```

The getline function takes two arguments separated by a comma. The first argument is the name of the array that the string is to be stored in. In the statement above, the name of the array is sentence. The second argument is the size of the array. cin will read up to one character less than this number, leaving room for the null terminator. This eliminates the need for using the setw manipulator. The statement above will read up to 19 characters and the null terminator will automatically be placed in the array, after the last character. Program 3-23 shows the getline member function being used to read a sentence of up to 80 characters.

# Program 3-23

```
// This program demonstrates cin's getline member function.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 81;
   char sentence[SIZE];

   cout << "Enter a sentence: ";
   cin.getline(sentence, SIZE);
   cout << "You entered " << sentence << endl;
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter a sentence: To be, or not to be, that is the question. [Enter]
You entered To be, or not to be, that is the question.

# Reading a Character

Sometimes you want to read only a single character of input. For example, some programs display a menu of items for the user to choose from. Often the selections will be denoted by the letters A, B, C, and so forth. The user chooses an item from the menu by typing a character. The simplest way to read a single character is with the >> operator, as shown in the following code.