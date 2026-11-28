# Program 3-22 (continued)

```
10  cout << "This program has paused. Press Enter to continue.";
11  cin.get(ch);
12
13  cout << "It has paused a second time. Please press Enter again.";
14  ch = cin.get();
15
16  cout << "It has paused a third time. Please press Enter again.";
17  cin.get();
18
19  cout << "Thank you! \\n";
20  return 0;
21 }
```

# Program Output with Example Input Shown in Bold

This program has paused. Press Enter to continue.[Enter]
It has paused a second time. Please press Enter again.[Enter]
It has paused a third time.  Please press Enter again.[Enter]
Thank you!

> NOTE: The cin.get function can be used to keep the output screen visible when a programs runs in an IDE that closes the output window when a program terminates.

# Mixing cin >> and cin.get

Mixing cin >> with cin.get can cause an annoying and hard-to-find problem. For example, look at the following code segment. The lines are numbered for reference.

```
1 char ch;                     // Define a character variable
2 int number;                  // Define an integer variable
3 cout << "Enter a number: ";
4 cin >> number;               // Read an integer
5 cout << "Enter a character: ";
6 ch = cin.get();              // Read a character
7 cout << "Thank You!\\n";
```

These statements allow the user to enter a number but not a character. It will appear that the cin.get statement on line 6 has been skipped. This happens because cin >> and cin.get use slightly different techniques for reading data.

In the example code segment, when line 4 is executed, the user enters a number and then presses the [Enter] key. Let's suppose the number 100 is entered. Pressing the [Enter] key causes a newline character ('\\n') to be stored in the keyboard buffer right after the 100, as shown in Figure 3-6.