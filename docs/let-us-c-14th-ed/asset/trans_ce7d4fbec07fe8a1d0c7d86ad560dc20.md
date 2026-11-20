

```
C:\>CD C:\TC\BIN
```

- (c) Run the compiler by typing:

```
C:\>TC
```

- (d) Select **新建** from the **文件** menu.

- (e) Type the program.

- (f) Save the program using **F2** under a proper name (say Program1.c).

- (g) Use **Ctrl+F9** to compile and execute the program.

- (h) Use **Alt+F5** to view the output.

A word of caution! If you run this program in Turbo C++ compiler, you may get an error—"The function printf should have a prototype". To get rid of this error, perform the following steps and then recompile the program:

- (a) Select 'Options' menu and then select 'Compiler | C++ Options'. In the dialog box that pops up, select 'CPP always' in the 'Use C++ Compiler' options.

- (b) Again select 'Options' menu and then select 'Environment | Editor'. Make sure that the default extension is 'C' rather than 'CPP'.

The installation procedure of TC compiler is very simple. However, if you install TC compiler on Windows Vista or Windows 7, the window size becomes very small. So small is the screen size that you can hardly work with it. You can increase the size of TC window to occupy the entire screen. For this you will have to download an x86 emulator called DosBox from the following link:

```
http://sourceforge.net/projects/dosbox/files/dosbox/0.74/DOSBox0.74-win32-installer.exe/download
```

Once you have downloaded this emulator carry out the following steps:

- (a) Install the DOSBox software that you have downloaded.

- (b) Create a folder called Turbo on your C: drive.

- (c) Copy entire Turbo C / Turbo C++ software in this Turbo folder.

- (d) Start DOSBox by double clicking DOSBox icon.

- (e) You would be presented with two screens. You need to use the one which has a Z> prompt in it. Type the following command at Z> prompt:

```
mount X C:\Turbo
mount D C:\Turbo\TC
D:
cd Bin
TC
```

By typing the last command "TC" you are executing the Turbo C / Turbo C++ software. This would bring up the normal blue colored TC window. To increase the window size just press Alt+Enter. Now the TC window will accommodate the entire screen.

- (f) Go to the Options Menu (Alt+O), select 'Directories' menu item, and change the 'Include' and 'Library' directory such that they contain the following entries:

```
X:\TC\INCLUDE
X:\TC\LIB
```

- (g) Once you have typed and saved program do not compile it using the usual Ctrl+F9. Instead, compile it using the Compile Menu and execute it using Run Menu.

## Compilation using NetBeans

Carry out the following steps to compile and execute programs using any Visual Studio version:

- (a) Start NetBeans from Start | All Programs | NetBeans.

- (b) Select File | New Project... from the File menu. Select Project Category as C/C++ and Project Type as C/C++ Application from the dialog that pops up. Click Next button.

- (c) Give a proper name of the project in Project Name TextBox (say Program1). Then click Finish.

- (d) Type the program.

- (e) Save the program using Ctrl + S.

- (f) Use F6 to compile and execute the program.

## A Word of Caution

All programs given in the book have been created assuming that you have installed Visual Studio on your machine. If you have installed TC / TC++, then you would be required to make some minor changes pertaining to clearing of screen and positioning of cursor. Let me show this to you using a simple program that first clears the screen then positions the cursor at 10th row, 20th column and prints a message at this location. If we were to use Visual Studio, the program would look like this...

```
#include <stdio.h>
#include <system.h>
void gotoxy ( short int col, short int row ) ;

int main()
{
    system ( "cls" ) ; /* clear existing contents on screen */
    gotoxy ( 20, 10 ) ; /* position cursor */
    printf ( "Hello" ) ;
    return 0 ;
}

void gotoxy ( short int col, short int row )
{
    HANDLE hStdout = GetStdHandle ( STD_OUTPUT_HANDLE ) ;
    COORD position = { col, row } ;
    SetConsoleCursorPosition ( hStdout, position ) ;
}
```

A similar program in Turbo C / C++ would take the following form:

```
#include <stdio.h>
#include <conio.h>
int main()
{
    clrscr() ; /* clear existing contents on screen */
    gotoxy ( 20, 10 ) ; /* position cursor */
    printf ( "Hello" ) ;
    return 0 ;
}
```

So if you are using Turbo C / Turbo C++ compiler then you will have to make the changes shown above to make the programs work.

## Appendix B – Precedence Table

![](img/ba4d03fb54edbb0717add6d6c33d7c02_577_0.png)

### B Precedence Table

| Description | Operator | Associativity |
| :--- | :--- | :--- |
| Function expression | ( ) | Left to Right |
| Array Expression | [ ] | Left to Right |
| Structure operator | -> | Left to Right |
| Structure operator | . | Left to Right |
| Unary minus | - | Right to left |
| Increment/Decrement | ++ -- | Right to Left |
| One's complement | ~ | Right to left |
| Negation | ! | Right to Left |
| Address of | & | Right to left |
| Value of address | * | Right to left |
| Type cast | ( type ) | Right to left |
| Size in bytes | sizeof | Right to left |
| Multiplication | * | Left to right |
| Division | / | Left to right |
| Modulus | % | Left to right |
| Addition | + | Left to right |
| Subtraction | - | Left to right |
| Left shift | << | Left to right |
| Right shift | >> | Left to right |
| Less than | < | Left to right |
| Less than or equal to | <= | Left to right |
| Greater than | > | Left to right |
| Greater than or equal to | >= | Left to right |
| Equal to | == | Left to right |
| Not equal to | != | Left to right |
| Bitwise AND | & | Left to right |
| Bitwise exclusive OR | ^ | Left to right |
| Bitwise inclusive OR | \| | Left to right |
| Logical AND | && | Left to right |
| Logical OR | \|\| | Left to right |
| Conditional | ?: | Right to left |
| Assignment | = | Right to left |
| Assignment | *= /= %= | Right to left |
| Assignment | += -= &= | Right to left |
| Assignment | ^= \|= | Right to left |
| Assignment | <<= >>= | Right to left |
| Comma | , | Right to left |

Figure B.1

## Appendix C – Chasing the Bugs

![](img/ba4d03fb54edbb0717add6d6c33d7c02_582_0.png)

### C Chasing The Bugs

Programmers are great innovators of our times. However, there is no shortage of horror stories about programs that took twenty times to 'debug' as they did to 'write'. Many a time programs had to be rewritten all over again because the bugs present in them could not be located. Bugs are C programmer's birthright. But how do we chase them away. No sure-shot way for that. I thought if I make a list of more common programming mistakes, it might be of help. They are not arranged in any particular order. But as you would realize, surely a great help!

- (a) Omitting the ampersand before the variables used in scanf(). For example,

```
int choice ;
scanf( "%d", choice ) ;
```

Here, the & before the variable choice is missing. Another common mistake with scanf() is to give blanks either just before the format string or immediately after the format string as in,

```
int choice ;
scanf( " %d ", &choice ) ;
```

Note that this is not a mistake, but till you don't understand scanf() thoroughly, this is going to cause trouble. Safety is in eliminating the blanks.

- (b) Using the operator = instead of the operator ==. For example, the following while loop becomes an infinite loop since every time, instead of checking the value of i against 10, it assigns the value 10 to i. As 10 is a non-zero value the condition will always be treated as true, forming an infinite loop.

```
int i = 10 ;
while ( i = 10 )
{
printf ( "got to get out" ) ;
i++ ;
}
```

- (c) Ending a loop with a semicolon. Observe the following program:

```
int j = 1 ;
while ( j <= 100 ) ;
{
printf ( "\nCnopguard" ) ;
j++ ;
}
```

Here, inadvertently, we have fallen in an indefinite loop. Cause is the semicolon after **while**. This semicolon is treated as a null statement by the compiler as shown below.

```
while ( j <= 100 )
;
```

This is an indefinite loop since the null statement keeps getting executed indefinitely as j never gets incremented.

- (d) Omitting the **break** statement at the end of a **case** in a **switch** statement. Remember that, if a **break** is not included at the end of a **case**, then execution will continue into the next case.

```
int ch = 1 ;
switch ( ch )
{
case 1 :
printf ( "\nGoodbye" ) ;
```

