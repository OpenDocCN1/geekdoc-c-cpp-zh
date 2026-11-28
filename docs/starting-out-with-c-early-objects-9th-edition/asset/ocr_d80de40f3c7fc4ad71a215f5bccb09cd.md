# Checkpoint

+   2.3 The following cout statement contains errors.
+   
+   cout << "red /n" << "blue \ n" << "yellow" \n << "green";
+   
+   Correct it so that it will display a list of colors, with one item per line.

+   2.4 What output will the following lines of code display on the screen?
+   
+   cout << "The works of Wolfgang\ninclude the following";
+   cout << "InThe Turkish March" << endl;
+   cout << "and Symphony No. 40 ";
+   cout << "in G minor." << endl;

+   2.5 On paper, write a program that will display your name on the first line, your street address on the second line, your city, state, and ZIP code on the third line, and your telephone number on the fourth line. Test your program by entering, compiling, and running it.

# 2.4 Variables and the Assignment Statement

**CONCEPT:** Variables represent storage locations in the computer’s memory. Values can be stored in them by using an assignment statement.

The concept of a variable in computer programming is somewhat different from the concept of a variable in mathematics. In programming, as you learned in Chapter 1, a variable is a named storage location for holding data. Variables allow you to store and work with data in the computer’s memory. They provide an “interface” to RAM. A value can be stored in a variable by using an assignment statement. Program 2-7 has a variable and two assignment statements.

```
Program 2-7

1 // This program has a variable.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7    int number;
8
9    number = 5;
10   cout << "The value of number is " << number << endl;
11
12   number = 7;
13   cout << "Now the value of number is " << number << endl;
14
15   return 0;
16 }

(program continues)
```