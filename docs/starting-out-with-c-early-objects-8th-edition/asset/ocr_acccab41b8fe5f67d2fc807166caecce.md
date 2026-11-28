# Program 6-32 (continued)

```
21 for (char letter = 'A'; letter <= 'Z'; letter+=2)
22 {
23 SetConsoleTextAttribute (screen, color); // Set the color
24 printSpaces(letter-'A'); // Indent
25 cout << letter // Print 2 letters
26 << static_cast<char>(letter+1) << endl;
27 color +=2; // Choose next color
28 if (color > 14)
29 color = 10;
30
31 Sleep(280); // Pause between characters to watch them appear
32 }
33 // Restore normal text attribute (i.e. white)
34 SetConsoleTextAttribute(screen, 7);
35 return 0;
36 }
37
38 /********************************************************************
39 * printSpaces
40 * Prints n spaces where n is passed as an
41 * argument to the function.
42 ********************************************************************/
43 void printSpaces(int n)
44 {
45 for (int space = 1; space <= n; space++)
46 cout << " ";
47 }
```

Run the program and view the results. The output display should look like the one below, but in color of course.

Now, can you modify the program to make the letters appear to climb UP the stairs? The program will still print starting with the top line and move down the screen, but the final display should look like this:

![](bbox=[0.275, 0.675, 0.5, 0.93])

![](bbox=[0.665, 0.675, 0.89, 0.925])

If you have trouble figuring this out, the solution can be found in the Program 6-32B. cpp file on the book's companion website.