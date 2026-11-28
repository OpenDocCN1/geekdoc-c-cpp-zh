
## A HANDY CHART

There are numerous character literals, or escape sequence codes, to choose from. We therefore thought it would be good for you to have a handy chart available, for those times when you need to insert a code.

| ESCAPE SEQUENCE CODE | CHARACTER |
| :--- | :--- |
| `\\` | Backslash |
| `\'` | Single Quote |
| `\"` | Double Quote (Speech Marks) |
| `\?` | Question Mark |
| `\a` | Alert/Alarm |
| `\b` | Backspace |
| `\f` | Form Feed |
| `\n` | New Line |
| `\r` | Carriage Return |
| `\t` | Horizontal Tab |
| `\v` | Vertical Tab |
| `\0` | Null Character |
| `\uxxxx` | Unicode (UTF-8) |
| `\Uxxxxxxxx` | Unicode (UTF-16) |

## UNICODE CHARACTERS (UTF-8)

Unicode characters are symbols or characters that are standard across all platforms. For example, the copyright symbol, that can be entered via the keyboard by entering the Unicode code, followed by ALT+X. In the case of the copyright symbol enter: 00A9 Alt+X. In C++ code, you would enter:

```cpp
#include <iostream>
using namespace std;
int main ()
{
    cout << "\\u00A9";
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_118_0.png)

## UNICODE CHARACTER TABLE

A complete list of the available Unicode characters can be found at www.unicode-table.com/en/. Hover your mouse over the character to see its unique code to enter in C++.

![](img/b81521b57a17d06e8550659ac0dc5b51_118_1.png)

## Defining Constants

Constants are fixed values in your code. They can be any basic data type but as the name suggests their value remains constant throughout the entire code. There are two separate ways to define a constant in C++, the #define pre-processor and const.

## #DEFINE

The pre-processors are instructions to the compiler to pre-process the information before it goes ahead and compiles the code. #include is a pre-processor as is #define.

### STEP 1

You can use the #define pre-processor to define any constants you want in our code. Start by creating a new C++ file complete with the usual headers:

```cpp
#include <iostream>
using namespace std;

int main ()
{
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_119_0.png)

### STEP 3

Note the capitals for defined constants, it's considered good programming practise to define all constants in capitals. Here, the assigned values are 50, 40 and 60, so let's call them up:

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60

int main ()
{
	cout << "Length is: " << LENGTH << "\n";
	cout << "Width is: " << WIDTH << "\n";
	cout << "Height is: " << HEIGHT << "\n";
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_119_1.png)

### STEP 2

Now let's assume your code has three different constants: length, width and height. You can define them with:

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60

int main ()
{
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_119_2.png)

### STEP 4

Build and run the code. Just as expected, it displays the values for each of the constants created. It's worth noting that you don't need a semicolon when you're defining a constant with the #define keyword.

![](img/b81521b57a17d06e8550659ac0dc5b51_119_3.png)

### STEP 5

You can also define other elements as a constant. For example, instead of using \n for a newline in the cout statement, you can define it at the start of the code:

```cpp
#include <iostream>
using namespace std;
#define LENGTH 50
#define WIDTH 40
#define HEIGHT 60
#define NEWLINE '\n'
int main ()
{
    cout << "Length is: " << LENGTH << NEWLINE;
    cout << "Width is: " << WIDTH << NEWLINE;
    cout << "Height is: " << HEIGHT << NEWLINE;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_120_0.png)

### STEP 6

The code, when built and executed, does exactly the same as before, using the new constant NEWLINE to insert a newline in the cout statement. Incidentally, creating a newline constant isn't a good idea unless you're making it smaller than \n or even the endl command.

![](img/b81521b57a17d06e8550659ac0dc5b51_120_1.png)

### STEP 7

Defining a constant is a good way of initialising your base values at the start of your code. You can define that your game has three lives, or even the value of PI without having to call up the C++ math library:

```cpp
#include <iostream>
using namespace std;
#define PI 3.14159
int main ()
{
    cout << "The value of Pi is: " << PI << endl;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_120_2.png)

### STEP 8

Another method of defining a constant is with the const keyword. Use const together with a data type, variable and value: const type variable = value. Using Pi as an example:

```cpp
#include <iostream>
using namespace std;
int main ()
{
    const double PI = 3.14159;
    cout << "The value of Pi is: " << PI << endl;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_120_3.png)

### STEP 9

Because you're using const within the main block of code, you need to finish the line with a semicolon. You can use either, as long as the names and values don't clash, but it's worth mentioning that #define requires no memory, so if you're coding to a set amount of memory, #define is your best bet.

![](img/b81521b57a17d06e8550659ac0dc5b51_120_4.png)

### STEP 10

Const works in much the same way as #define. You can create static integers and even newlines:

```cpp
#include <iostream>
using namespace std;
int main()
{
    const int LENGTH = 50;
    const int WIDTH = 40;
    const char NEWLINE = '\n';
    int area;
    area = LENGTH * WIDTH;
    cout << "Area is: " << area << NEWLINE;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_120_5.png)

## File Input/Output

The standard iostream library provides C++ coders with the cin and cout input and output functionality. However, to be able to read and write from a file you need to utilise another C++ library, called fstream.

## FSTREAMS

There are two main data types within the fstream library that are used to open a file, read from it and write to it, ofstream and ifstream. Here's how they work.

### STEP 1

The first task is to create a new C++ file and along with the usual headers you need to include the new fstream header:

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_121_0.png)

### STEP 2

Begin by asking a user for their name and writing that information to a file. You need the usual string to store the name, and getline to accept the input from the user.

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
string name;
ofstream newfile;
newfile.open("name.txt");
cout << "Enter your name: " << endl;
getline(cin, name);
newfile << name << endl;
newfile.close();
}
```

### STEP 3

We've included comments in the screenshot of step 2 to help you understand the process. You created a string called name, to store the user's inputted name. You also created a text file called name.txt (with the ofstream newfile and newfile.open lines), asked the user for their name and stored it and then written the data to the file.

![](img/b81521b57a17d06e8550659ac0dc5b51_121_1.png)

### STEP 4

To read the contents of a file, and output it to the screen, you need to do things slightly differently. First you need to create a string variable to store the file's contents (line by line), then open the file, use getline to read the file line by line and output those lines to the screen. Finally, close the file.

```cpp
string line;
ifstream newfile ("name.txt");
cout << "Contents of the file: " << endl;
getline(newfile, line);
cout << line << endl;
newfile.close();
```

![](img/b81521b57a17d06e8550659ac0dc5b51_121_2.png)

### STEP 5

The code above is great for opening a file with one or two lines but what if there are multiple lines? Here we opened a text file of the poem Cimmeria, by Robert E Howard:

```cpp
string line;
ifstream newfile ("c:\\users\\david\\Documents\\Cimmeria.txt");
cout << "Cimmeria, by Robert E Howard: \n" << endl;
while (getline(newfile, line))
cout << line << endl;
newfile.close();
```

![](img/b81521b57a17d06e8550659ac0dc5b51_122_0.png)

### STEP 6

You can no doubt see that we've included a while loop, which we cover in a few pages time. It means that while there are lines to be read from the text file, C++ getlines them. Once all the lines are read, the output is displayed on the screen and the file is closed.

![](img/b81521b57a17d06e8550659ac0dc5b51_122_1.png)

### STEP 7

You can also see that the location of the text file Cimmeria.txt isn't in the same folder as the C++ program. When we created the first name.txt file, it was written to the same folder where the code was located; this is done by default. To specify another folder, you need to use double-back slashes, as per the character literals/escape sequence code.

![](img/b81521b57a17d06e8550659ac0dc5b51_122_2.png)

### STEP 8

Just as you might expect, you can write almost anything you like to a file, for reading either in Notepad or via the console through the C++ code:

```cpp
string name;
int age;
ofstream newfile;
newfile.open("name.txt");
cout << "Enter your name: " << endl;
getline(cin, name);
newfile << name << endl;
cout << "\nHow old are you: " << endl;
cin >> age;
newfile << age << endl;
newfile.close();
```

![](img/b81521b57a17d06e8550659ac0dc5b51_122_3.png)

### STEP 9

The code from step 8 differs again, but only where it comes to adding the age integer. Notice that we used cin >> age, instead of the previous getline(cin, variable). The reason for this is that the getline function handles strings, not integers; so when you're using a data type other than a string, use the standard cin.

![](img/b81521b57a17d06e8550659ac0dc5b51_122_4.png)

### STEP 10

Here's an exercise: see if you can create code to write several different elements to a text file. You can have a user's name, age, phone number etc. Maybe even the value of Pi and various mathematical elements. It's all good practice.

![](img/b81521b57a17d06e8550659ac0dc5b51_122_5.png)
