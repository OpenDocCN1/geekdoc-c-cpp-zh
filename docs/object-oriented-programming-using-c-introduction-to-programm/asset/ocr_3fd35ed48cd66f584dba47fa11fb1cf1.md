> According to computer jargon, the direction of the brackets in extraction operator cin >> is important. For example, the statement cin >> age; places a value in the variable age.

responses to program prompts—statements that request input from the user, often explaining what is expected. You create prompts by using the cout object; you retrieve user responses by using the cin object. The cin (pronounced “see in”) object fetches values from the keyboard; it is used with the extraction operator (>>). Like cout, cin is contained in the iostream header file.

Figure 1-11 shows a program that declares a variable that stores an age; prompts the user for a value; and then echoes, or repeats, the user’s input as output.

> Just as with the insertion operator, the extraction operator with spaces is important.

```
#include<iostream>
using namespace std;
int main()
{
   int age;
   cout << "How old are you? ";
   cin >> age;
   cout << "Your age is " << age << endl;
   return 0;
}
```

Figure 1-11 A program with a prompt, input, and output

> A space often appears within the quotes at the end of a prompt. The purpose of the space is cosmetic. As the program user enters a data value, that value appears on the monitor immediately to the right of the prompt. A space after the prompt, yet before the data, makes the screen easier to read.

In the program shown in Figure 1-11, after the prompt is given, the program pauses until a user types a number and presses Enter. Then the age is echoed. Figure 1-12 shows a typical execution of the program.

> You compiler might automatically pause and produce a phrase similar to “Press any key to continue”. This phrase appears on the screen when output shown in this book.

![](bbox=[0.21, 0.68, 0.68, 0.8])

Figure 1-12 Typical execution of the program in Figure 1-11

Similarly to how a single cout object can display multiple values, one cin object may be used to enter more than one value, as in the following example:

```
int score1, score2, score3;
cout << "Please enter three scores. Use a space between them. ";
cin >> score1 >> score2 >> score3;
```