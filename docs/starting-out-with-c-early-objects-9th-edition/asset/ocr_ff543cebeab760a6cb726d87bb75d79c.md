# # Reading a Line of Input

Still another way in which using C-strings differs from using string objects is that you must use a different set of functions when working with them. To read a line of input, for example, you must use cin.getline rather than getline. These two names look a lot alike, but they are two different functions and are not interchangeable. Like getline, cin.getline allows you to read in a string containing spaces. It will continue reading until it has read the maximum specified number of characters, or until the [Enter] key is pressed. Here is an example of how it is used:

```
cin.getline(sentence, 20);
```

The getline function takes two arguments separated by a comma. The first argument is the name of the array the string will be stored in. The second argument is the size of the array. When the cin.getline statement executes, cin will read up to one character less than this number, leaving room for the null terminator. This eliminates the need for using the setw manipulator or the width function. The statement above will read up to 19 characters. The null terminator will automatically be placed in the array after the last character. Program 3-28 shows the getline function being used to read a sentence of up to 80 characters.

```
// This program demonstrates cin's getline function
// to read a line of text into a C-string.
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

```
Enter a sentence: To be, or not to be, that is the question. [Enter]
You entered To be, or not to be, that is the question.
```

Later chapters cover more on C-strings and how they differ from string objects.

# ## Checkpoint

3.24 Will the following string literal fit in the space allocated for name? Why or why not?
char name[4] = "John";