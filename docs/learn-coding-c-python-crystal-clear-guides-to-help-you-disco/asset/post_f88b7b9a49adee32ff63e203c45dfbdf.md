
## STEP 5

The code above is great for opening a file with one or two lines but what if there are multiple lines? Here we opened a text file of the poem Cimmeria, by Robert E Howard:

```cpp
string line;
ifstream newfile ("c:\\users\\david\\Documents\\Cimmeria.txt");
cout << "Cimmeria, by Robert E Howard: \n" << endl;
while (getline(newfile, line))
cout << line << endl;
newfile.close();
```

![](img/e4c13757d4e90165bf028d9da386af01_128_0.png)

## STEP 6

You can no doubt see that we've included a while loop, which we cover in a few pages time. It means that while there are lines to be read from the text file, C++ getline them. Once all the lines are read, the output is displayed on the screen and the file is closed.

![](img/e4c13757d4e90165bf028d9da386af01_128_1.png)

## STEP 7

You can also see that the location of the text file Cimmeria.txt isn't in the same folder as the C++ program. When we created the first name.txt file, it was written to the same folder where the code was located; this is done by default. To specify another folder, you need to use double backslashes, as per the character literals/escape sequence code.

![](img/e4c13757d4e90165bf028d9da386af01_128_2.png)

## STEP 8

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

![](img/e4c13757d4e90165bf028d9da386af01_128_3.png)

![](img/e4c13757d4e90165bf028d9da386af01_128_4.png)

## STEP 9

The code from step 8 differs again, but only where it comes to adding the age integer. Notice that we used cin >> age, instead of the previous getline(cin, variable). The reason for this is that the getline function handles strings, not integers; so when you're using a data type other than a string, use the standard cin.

![](img/e4c13757d4e90165bf028d9da386af01_128_5.png)

## STEP 10

Here's an exercise: see if you can create code to write several different elements to a text file. You can have a user's name, age, phone number etc. Maybe even the value of Pi and various mathematical elements. It's all good practice.

![](img/e4c13757d4e90165bf028d9da386af01_128_6.png)

## Loops and Decision Making

> "The most important property of a program is whether it accomplishes the intention of its user."
> - C.A.R. Hoare (Computer scientist, developer of Quicksort)

![](img/e4c13757d4e90165bf028d9da386af01_129_0.png)

Loops and repetition are one of the most important factors of any programming language. Good use of a loop will create a program that does exactly what you want it to, and delivers the desired outcome without issues or errors.

Without loops and decision-making events within the code, your program will never be able to offer the user any choice. It's this understanding of choice that elevates your skills as a programmer, and makes for much better code.

- 130 While Loop
- 132 For Loop
- 134 Do... While Loop
- 136 If Statement
- 138 If... Else Statement

## While Loop

A while loop's function is to repeat a statement, or a group of statements, while a certain condition remains true. When the while loop starts, it initialises itself by testing the condition of the loop and the statements within, before executing the rest of the loop.

### TRUE OR FALSE?

While loops are one of the most popular form of C++ code looping. They repeatedly run the code contained within the loop while the condition is true. Once it proves false, the code continues as normal.

### STEP 1

Clear what you've done so far and create a new C++ file. There's no need for any extra headers at the moment, so add the standard headers as per usual:

```cpp
#include <iostream>
using namespace std;

int main ()
{

}
```

![](img/e4c13757d4e90165bf028d9da386af01_131_0.png)

### STEP 3

First you need to create a condition, so use a variable called num and give it the value 1. Now create the while loop, stating that as long as num is less than 30, the loop is true. Within the loop the value of num is displayed and adds 1 until it's more than 30.

![](img/e4c13757d4e90165bf028d9da386af01_131_1.png)

### STEP 2

Create a simple while loop. Enter the code below, build and run (we've added comments to the screen shot):

```cpp
{
 int num = 1;

 while (num < 30 )
 {
   cout << "Number: " << num << endl;
   num = num + 1;
 }

 return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_131_2.png)

### STEP 4

We're introducing a few new elements here. The first are the opening and closing braces for the while loop. This is because our loop is a compound statement, meaning a group of statements; note also, there's no semicolon after the while statement. You now also have return 0, which is a clean and preferred way of ending the code.

```cpp
int num = 1; // Create the condition

while (num < 30 ) // The condition remains true While num is less than 30
{
  cout << "Number: " << num << endl; // Displays the current value of num
  num = num + 1; // Adds 1 to the value of num
}

return 0; // Correctly closes the code and finishes the program
```

### STEP 5

If you didn't need to see the continually increasing value of num, you could have done away with the compound while statement and instead just added num by itself until it reached 30, and then displayed the value:

```cpp
{
 int num = 1;

 while (num < 30 )
   num++;

 cout << "Number: " << num << endl;

 return 0;
}
```

## STEP 6

It's important to remember not to add a semicolon at the end of a while statement. Why? Well, as you know, the semicolon represents the end of a C++ line of code. If you place one at the end of a while statement, your loop will be permanently stuck until you close the program.

![](img/e4c13757d4e90165bf028d9da386af01_132_0.png)

## STEP 7

In our example, if we were to execute the code the value of num would be 1, as set by the int statement. When the code hits the while statement it reads that while the condition of 1 being less than 30 is true, loop. The semicolon closes the line, so the loop repeats; but it never adds 1 to num, as it won't continue through the compound statement.

![](img/e4c13757d4e90165bf028d9da386af01_132_1.png)

## STEP 8

You can manipulate the while statement to display different results depending on what code lies within the loop. For example, to read the poem, Cimmeria, word by word, you would enter:

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
   string word;
   ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
   cout << "Cimmeria, by Robert E Howard: \n" << endl;
   while (newfile >> word)
   {
      cout << word << endl;
   }
   return 0;
}
```

## STEP 9

You can further expand the code to enable each word of the poem to appear every second. To do so, you need to pull in a new library, <windows.h>. This is a Windows only library and within it you can use the Sleep() function:

```cpp
#include <iostream>
#include <fstream>
#include <windows.h>
using namespace std;
int main ()
{
   string word;
   ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
   cout << "Cimmeria, by Robert E Howard: \n" << endl;
   while (newfile >> word)
   {
      cout << word << endl;
      Sleep(1000);
   }
   return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_132_2.png)

## STEP 10

Sleep() works in milliseconds, so Sleep(1000) is one second, Sleep(10000) is ten seconds and so on. Combining the sleep function (along with the header it needs) and a while loop enables you to come up with some interesting countdown code.

```cpp
#include <iostream>
#include <windows.h>
using namespace std;
int main ()
{
   int a = 10;
   while (a != 0)
   {
      cout << a << endl;
      a = a - 1;
      Sleep(1000);
   }
   cout << "\nBlast Off!" << endl;
   return 0;
}
```
