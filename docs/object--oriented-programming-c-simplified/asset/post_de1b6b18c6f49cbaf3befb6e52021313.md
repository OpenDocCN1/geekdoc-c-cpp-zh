
EXPLANATION : The function gcount returns the number of characters extracted by the last unformatted function, getline. cin.gcount() returns the number of characters extracted from keyboard by getline function and assigned to str. It also counts the null character, so length-1 is used here.

![](img/c847567204fa5bd1eb37c1263c328704_563_0.png)

The prototype of this function lies in iostream.h (iostream::gcount (member function)).

/*PROG 11.24 DEMO OF eatwhite FUNCTION */
#include <iostream.h>
#include <conio.h>
void main( )
{
    ifstream file("num.txt");
    char ch;
    file.get(ch);
    while(file.eof( ) == 0)
    {
        cout.put(ch);
        file.eatwhite( );
        file.get(ch);
    }
    file.close( );
    getch( );
}
OUTPUT :
Thisisdemoofeatwhite

EXPLANATION : As explained earlier, the function eatwhite eats whites spaces like spaces, tabs, etc., and advances the get pointer. Here we assume that file num.txt contains "This is demo of eat white". We read the file sequentially by character using get. Whenever any white space character is found, function eatwhite eats it and advances the get pointer. The output is all characters except space and tab.

/*PROG 11.25 GIVING new NAME TO cout AND cin */
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr( );
    ostream print(1);
    iostream_withassign scan;
    scan = cin;
    print << "...................." << endl;
    print << "ENTER YOUR NAME" << endl;
    print << "...................." << endl;
    char str[15];
    scan.getline(str, 15);
    print << endl << "...................." << endl;
    print << "HELLO " << str << endl;
    print << endl << "...................." << endl;
    getch( );
}

OUTPUT :

ENTER YOUR NAME
----------------------------------------
Hari Pandey
----------------------------------------
HELLO Hari Pandey
----------------------------------------

EXPLANATION : Here 1 represents the standard output stream. We have created an object of the ostream class and passed 1 as an argument. Now print can be treated as cout. cin is an object of iostream_withassign, so we create an object scan of this type and assign cin to it. Now scan can be treated as cin.

## 11.5 MANIPULATORS

Manipulators are functions used to manipulate input/output formats. Manipulators are of two types :

- (a) One which takes arguments.
- (b) Second which does not take any argument.

One type of manipulator we have seen is endl, which is used to insert a new line into a stream. All built-in manipulators used to insert a new line are defined in the header file iomanip.h. The file iostream.h provides some manipulators that do not take any argument.

Most of the built-in manipulators are similar to their setf counterparts, like width, precision, fill, etc. The advantage here is that manipulators can be put directly into the stream as :

cout << setw(5) << 123;
cout << x << endl;
cout << hex << x;

All manipulators that do not take any argument have the following syntax :

ostream & mani_name(ostream &)
{
}

For example, the most commonly used manipulator endl is defined as :

ostream endl(ostream &);

When we write cout << endl;

It is interpreted internally as cout.operator<<(endl);

Again, as endl takes a reference of ostream as an argument, writing endl(cout) is equivalent to writing cout << endl;

### Table 11.3 : List of Most Commonly Used Built-in Manipulator

| S.No. | Manipulator | Meaning |
|---|---|---|
| 1 | setw(int n) | Sets the output width of n characters |
| 2 | setfill(char x) | The manipulator sets the stream's fill character |
| 3 | setprecision(int n) | Sets the precision for floating-point numbers |
| 4 | hex | Converts to hexadecimal |
| 5 | oct | Converts to octal |
| 6 | dec | Converts to decimal |
| 7 | left | Left justify, right padding |
| 8 | right | Right justify, left padding |
| 9 | endl | Inserts a new line and flushes the output stream |
| 10 | uppercase | Displays A-F for hex and E for scientific |
| 11 | showpos | Inserts a plus sign in a non-negative generated numeric field |
| 12 | scientific | Inserts floating-point values in scientific format |
| 13 | fixed | Inserts floating-point values in fixed-point format |
| 14 | setiosflags(flags f) | Sets the formatting flags specified by f. The setting remains in effect until changed. |
| 15 | resetiosflags(flags f) | Clears the formatting flags specified by f. The setting remains in effect until changed. |

/*PROG 11.26 DEMO OF BUILT-IN MANIPULATORS VER 1*/
#include <iostream.h>
#include <iomanip.h>
#include <conio.h>
void main( )
{
    clrscr( );
    cout << setw(5) << 345 << endl;
    cout << setw(5) << 45 << endl;
    cout << 5 << endl;
    cout << setfill('$') << setw(10)
    << "hello" << setw(10) << 345.678 << endl;
    getch( );
}
OUTPUT :
345
45
5
$$$$$hello$$$345.678

EXPLANATION : The following two cout statements set the width to 5 and display the data that follows :

cout << setw(5) << 345 << endl;
cout << setw(5) << 45 << endl;

![](img/c847567204fa5bd1eb37c1263c328704_566_0.png)

### Figure 11.13. Implementation of setw function

The next cout displays 5 as it has no width set. The next cout statement

cout << setfill('$') << setw(10)
<< "hello" << setw(10) << 345.678 << endl;

first sets width 10 and fill character '$' for displaying the string "hello". Next, width of 10 for displaying 345.678.

![](img/c847567204fa5bd1eb37c1263c328704_567_0.png)

### Figure 11.14. Diagrammatic implementation of built-in manipulators

/* PROG 11.27 DEMO OF BUILT-IN MANIPULATORS VER 2*/
#include <iostream.h>
#include <iomanip.h>
#include <conio.h>
void main( )
{
    int x = 456;
    float y = 23.45456;
    char *s = "Manipulator";
    clrscr( );
    cout << "*";
    cout << setw(15) << setfill('$') << setiosflags(ios::left)
    << "*" << endl;
    cout << setfill('*') << setw(15) << setiosflags(ios::left)
    << "*" << endl;
    cout << setprecision(3) << y << endl;
    cout << setfill('#') << setw(15) << setiosflags(ios::left)
    << setprecision(3) << y << endl;
    cout << setw(15) << '*' << endl;
    cout << endl << "*";
    cout << setw(15) << setfill('-') << setiosflags(ios::left)
    << "*" << endl;
    cout << "DEMO FINISH" << endl;
    cout << "*";
    cout << setw(15) << setfill('-') << setiosflags(ios::left)
    << "*" << endl;
    getch( );
}

OUTPUT :
----------------------------------------
THE DEMO SHOWN BELOW
----------------------------------------
456$$$$$$$$$$$$$$$
23.455***********
Manipulator&&&&
----------------
DEMO FINISH
----------------

EXPLANATION : The following cout statement

cout << setfill('$') << setw(15) << setiosflags(ios::left)
<< x << endl;

sets the width to 15, sets the fill character to '$', and sets the output to left-justified, which causes the value of x to be printed.

![](img/c847567204fa5bd1eb37c1263c328704_568_0.png)

The next cout statement is given as :

cout << setfill('*') << setw(15) << setiosflags(ios::left)
<< setprecision(3) << y << endl;

![](img/c847567204fa5bd1eb37c1263c328704_568_1.png)

The next cout statement

cout << setfill('&') << setw(15) << setiosflags(ios::left)
<< s << endl;

![](img/c847567204fa5bd1eb37c1263c328704_569_0.png)

### Figure 11.17. Implementation of manipulator for string.

/*PROG 11.28 DEMO OF BUILT-IN MANIPULATORS VER 3*/
#include <iostream.h>
#include <conio.h>
void main( )
{
    int dec_enter;
    clrscr( );
    cout << "_____________________" << endl;
    cout << "ENTER ANY NUMBER IN DECIMAL :- " << endl;
    cout << "_____________________" << endl;
    cin >> dec_enter;
    cout << "_____________________" << endl;
    cout << "DECIMAL VALUE :- ";
    cout << dec << dec_enter << endl;
    cout << "_____________________" << endl;
    cout << "OCTAL VALUE :- ";
    cout << oct << dec_enter << endl;
    cout << "_____________________" << endl;
    cout << "HEXADECIMAL :- ";
    cout << hex << dec_enter << endl;
    cout << "_____________________" << endl;
    getch( );
}
OUTPUT :
ENTER ANY NUMBER IN DECIMAL : -
