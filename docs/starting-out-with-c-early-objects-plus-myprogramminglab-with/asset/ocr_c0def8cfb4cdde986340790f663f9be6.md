The getline function takes two arguments separated by a comma. The first argument is the name of the array that the string is to be stored in. The second argument is the size of the array. When the cin.getline statement executes, cin will read up to one character less than this number, leaving room for the null terminator. This eliminates the need for using the setw manipulator or the width function. The statement above will read up to 19 characters. The null terminator will automatically be placed in the array after the last character. Program 3-30 shows the getline function being used to read a sentence of up to 80 characters.

# Program 3-30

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

Program Output with Example Input Shown in Bold
Enter a sentence: To be, or not to be, that is the question.[Enter]
You entered To be, or not to be, that is the question.

Later chapters cover more on C-strings and how they differ from string objects.

# Checkpoint

+   3.26 Will the following string literal fit in the space allocated for name? Why or why not?
+   char name[4] = "John";

+   3.27 If a program contains the definition string name; indicate whether each of the following lettered program statements is legal or illegal.
+   A) cin >> name;
+   B) cin.getline(name, 20);
+   C) cout << name;
+   D) name = "John";

+   3.28 If a program contains the definition char name[20]; indicate whether each of the following lettered program statements is legal or illegal.
+   A) cin >> name;
+   B) cin.getline(name, 20);
+   C) cout << name;
+   D) name = "John";