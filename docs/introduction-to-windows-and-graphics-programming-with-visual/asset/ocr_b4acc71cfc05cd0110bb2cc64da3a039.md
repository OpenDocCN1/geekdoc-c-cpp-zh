CLHello.sln to load the project into Visual C++ and in the file CLHello.cpp you will find the coding in Table 1.2.
The “clear” function does not require any input and so its input argument list is shown as “(void)” in line 04. It also is not generating a return value and thus its overall declaration is “void clear (void)”. This declaration takes place before the description of the “main” function beginning on line 05 so that the statement clear() within main() can be recognized. For convenience, we have placed the definition of the function clear at the end of main(). The function clear is re-declared at

# Table 1.2 Listing of CLHello.cpp

```
01 /*A Hello World example with a screen clearing function*/
02 #include <stdio.h>
03 #include <conio.h>
04 void clear (void);
05 void main (void)
06 {
07     int inc = 0;
08     _getch();
09     printf ("\n");
10     while (inc < 10)
11     {
12         printf ("\n Hello World ! \n");
13         inc++;
14     }
15     printf ("\n\nStrike any key to clear...\n");
16     _getch();
17     printf ("\n");
18     clear();
19     printf ("Strike any key to end...\n");
20     _getch();
21 }
22 void clear (void)
23 {
24     int i = 0;
25     for (i; i < 25; i++)
26     {
27         printf ("\n");
28     }
29 }
```