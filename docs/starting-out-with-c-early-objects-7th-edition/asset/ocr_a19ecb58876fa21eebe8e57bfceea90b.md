In the statement above, the name of the array is the sentence. The second argument is the size of the array. cin will read up to one character less than this number, leaving room for the null terminator. This eliminates the need for using the new manipulator or the width function. The statement above will read up to 19 characters. The null terminator will automatically be placed in the array after the last character. (Program 3-29 shows the getline function being used to read a sentence of up to 80 characters.

# Program 3-29

```
// This program demonstrates cin's getline function
// to read a line of text into a C-string.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 80;
   char sentence[SIZE];

   cout << "Enter a sentence: ";
   cin.getline(sentence, SIZE);
   cout << "You entered: " << sentence << endl;
   return 0;
}
```

Program Output with Example Input Shown in Bold
Enter a sentence: To be, or not to be, that is the question.[Enter]
You entered: To be, or not to be, that is the question.

Later chapters cover more on C-strings and how they differ from string objects.

# Checkpoint

3.26 Will the following string constant fit in the space allocated for name? Why or why not?

char name[7] = "Sunday";