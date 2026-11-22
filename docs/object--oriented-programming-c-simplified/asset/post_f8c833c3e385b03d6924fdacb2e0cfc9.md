
```cpp
clrscr();
cout << "_____________________" << endl;
cout << "STRING WITHOUT SETTING WIDTH\n";
cout << "_____________________" << endl;
cout << "<5" << endl;
cout << endl << "_____________________" << endl;
cout << "STRING AFTER SETTING WIDTH AND PADDING" << endl;
cout << "_____________________" << endl;
cout << "RIGHT JUSTIFIED" << endl;
cout << "_____________________" << endl;
cout.fill('&');
cout.setf(ios::right, ios::adjustfield);
cout.width(15);
cout << "Hello" << endl;
cout << "_____________________" << endl;
cout << "LEFT JUSTIFIED" << endl;
cout << "_____________________" << endl;
cout.fill('&');
cout.setf(ios::left, ios::adjustfield);
cout.width(15);
cout << "Hello" << endl;
cout << "_____________________" << endl;
getch();
}
```

### OUTPUT

```
____________________________
STRING WITHOUT SETTING WIDTH
____________________________
Hello
STRING AFTER SETTING WIDTH AND PADDING
RIGHT JUSTIFIED
____________________________
&&&&&&&&&&&Hello
LEFT JUSTIFIED
____________________________
Hello&&&&&&&&&&&
____________________________
```

### EXPLANATION
For the following settings :

```cpp
cout.fill('&');
cout.setf(ios::right, ios::adjustfield);
cout.width(15);
```

cout.setf(ios::right, ios::adjustfield);

![](img/c847567204fa5bd1eb37c1263c328704_555_1.png)

cout.fill('&');

![](img/c847567204fa5bd1eb37c1263c328704_555_2.png)

### Figure 11.7. Implementation of ios flags

Now, by changing ios::right to ios::left we get the output as :

![](img/c847567204fa5bd1eb37c1263c328704_555_3.png)

cout.setf(ios::left, ios::adjustfield);

![](img/c847567204fa5bd1eb37c1263c328704_555_4.png)

cout.fill('&');

![](img/c847567204fa5bd1eb37c1263c328704_555_5.png)

### Figure 11.8. Implementation of ios flags

## PROG 11.17 DEMO OF FORMATTING FLAGS VER 2

```cpp
/**PROG 11.17 DEMO OF FORMATTING FLAGS VER 2*/
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout << "<-------------------------------------------->" << endl;
    cout << "<THE FIRST FORMATTED FLAG>" << endl;
    cout << "<-------------------------------------------->" << endl;
    cout.fill('+');
    cout.width(10);
    cout.setf(ios::internal, ios::adjustfield);
    cout << -7.89 << endl;
    cout << "<-------------------------------------------->" << endl;
    cout << "<SECOND FORMATTED FLAG>" << endl;
    cout << "<-------------------------------------------->" << endl;
    cout.fill('X');
    cout.precision(3);
    cout.width(15);
    cout.setf(ios::internal, ios::adjustfield);
    cout.setf(ios::scientific, ios::floatfield);
    cout << -32.43567 << endl;
    cout << endl << "<-------------------------------------------->" << endl;
    getch();
}
```

### OUTPUT

```
---------------------------------------
THE FIRST FORMATTED FLAG
---------------------------------------
-++++++7.89
---------------------------------------
SECOND FORMATTED FLAG
---------------------------------------
-XXXXXX.244e+01
---------------------------------------
```

### EXPLANATION
The program is simple to understand. For the argument ios::scientific the output is usually compiler dependent. For the following statement :

```cpp
cout.fill('+');
cout.width(10);
cout.setf(ios::internal, ios::adjustfield);
cout << -7.89 << endl;
```

Output displayed is as shown below :

![](img/c847567204fa5bd1eb37c1263c328704_557_0.png)

### Figure 11.9. Implementation of flags: used in C++

The following statement used to flash the second formatted flag.

```cpp
cout.fill('X');
cout.precision(3);
cout.width(15);
cout.setf(ios::internal, ios::adjustfield);
cout.setf(ios::scientific, ios::floatfield);
cout << -32.43567 << endl;
```

![](img/c847567204fa5bd1eb37c1263c328704_557_1.png)

## PROG 11.18 CONVERTING DECIMAL VALUE INTO OCTAL AND HEX USING FORMATTING FLAGS

```cpp
/* PROG 11.18 CONVERTING DECIMAL VALUE INTO OCTAL AND HEX USING FORMATTING FLAGS */
#include <iostream.h>
#include <conio.h>
void main()
{
int x;
clrscr();
cout << "-----------------------------------" << endl;
cout << "ENTER ANY NUMBER IN DECIMAL \n";
cout << "-----------------------------------" << endl;
cin >> x;
cout << "-----------------------------------" << endl;
cout << "DECIMAL VALUE IS :";
cout << "\n-----------------------------------" << endl;
cout.setf(ios::dec, ios::basefield);
cout << x << endl;
```

```cpp
cout << "\n";
cout << "OCTAL VALUE IS : -";
cout << "\n";
cout.setf(ios::oct, ios::basefield);
cout << "\n";
cout << "HEX VALUE IS : -";
cout << "\n";
cout.setf(ios::hex, ios::basefield);
cout << "\n";
cout << "\n";
getch();
}
```

### OUTPUT

```
ENTER ANY NUMBER IN DECIMAL

23

DECIMAL VALUE IS :

23

OCTAL VALUE IS : -

27

HEX VALUE IS : -

17
```

### EXPLANATION
Formatting flag

```cpp
cout.setf(ios::dec, ios::basefield);
```

Used to display integer data into decimal

```cpp
cout.setf(ios::oct, ios::basefield);
```

Displays integer data into octal

```cpp
cout.setf(ios::hex, ios::basefield);
```

Displays integer data into hexadecimal

## PROG 11.19 DEMO OF SHOW POS AND SHOWPOINT FLAGS

```cpp
/* PROG 11.19 DEMO OF SHOW POS AND SHOWPOINT FLAGS */
#include <iostream.h>
#include <conio.h>
void main( )
{
    clrscr( );
    cout.setf(ios::showpos);
    cout.setf(ios::showpoint);
    cout.width(8);
    cout.precision(4);
    cout << 125 << endl;
    cout.width(8);
    cout << 23.0 << endl;
    cout.width(8);
    cout << 34.5 << endl;
    cout.setf(ios::hex, ios::basefield);
    cout.setf(ios::uppercase);
    cout << 0x34f << endl;
    getch( );
}
```

### OUTPUT :
+ 125
+ 23.0000
+ 34.5000
34F

### EXPLANATION : For the first three cout width of 8 is set. So output appears as :

| | | | | + | 1 | 2 | 5 |
|---|---|---|---|---|---|---|---|
| + | 2 | 3 | . | 0 | 0 | 0 | 0 |
| + | 3 | 4 | . | 5 | 0 | 0 | 0 |

In last cout output appear in hex in uppercase due to flag ios::uppercase.

## PROG 11.20 RETURN TYPE OF WIDTH AND PRECISION FUNCTION

```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout.width(10);
    int pw = cout.width(5);
    cout << "< previous width = " << pw << endl;
    cout.precision(3);
    int pp = cout.precision(4);
    cout << "< previous precision = " << pp << endl;
    getch();
}
```

### OUTPUT :
previous width = 10
previous precision = 3

### EXPLANATION : The width and precision function returns the previous width and previous precision respectively set earlier and sets the new width and new precision. In the program pw contains the previous width set i.e. 10 and pp contains the previous precision set i.e., 3.

## PROG 11.21 DEMO OF PEEK AND IGNORE FUNCTION

```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
    clrscr();
    cout << "ENTER A STRING" << endl;
    char ch;
    int x;
    ch = cin.get();
    while(ch != '\n')
    {
        cout.put(ch);
        x = cin.peek();
        while(x != '$')
        {
            cin.ignore(1,'$');
            x = cin.peek();
        }
        ch = cin.get();
    }
}
```

```cpp
cout<<endl;
getch( );
}
```

### OUTPUT :
Enter a string with $ character embedded
This $ is $$ de$mo$.
This is demo.

### EXPLANATION : The function peek( ) returns the next character without extracting it from the stream. In the program it is enclosed it is checked whether next input character is '$'. The function ignores extracts the number of characters n given as first argument (here 1) matching second argument character (here '$'). So whenever next input character in the stream is '$' it is ignored. The ignore function extracts the character and discard it. Here one '$' character and is discarded. Here one '$' character at a time is discarded.

## PROG 11.22 DEMO OF putback FUNCTION

```cpp
#include <iostream.h>
#include <conio.h>

void main( )
{
    clrscr( );
    cout << "<ENTER A STRING>" << endl;
    char ch;
    ch = cin.get( );
    while(ch != '0')
    {
        if(ch == '$')
        cin.putback('&');
        cout.put(ch);
        ch = cin.get( );
    }
    cout<< endl;
    getch( );
}
```

### OUTPUT :
ENTER A STRING
This$ is $ de$mo
This$& is $ & de$&mo

### EXPLANATION : The putback function puts a character back into the input stream. The character to put back must be character previously extracted. Here character is extracted from the input streams and if extracted character is equal to '$' character '&' is put back into the input stream.

![](img/c847567204fa5bd1eb37c1263c328704_562_0.png)

When compiler control finds the statements given below then after '$' symbol put '&'.

```cpp
if(ch == '$')
cin.putback('&');
```

![](img/c847567204fa5bd1eb37c1263c328704_562_1.png)

## PROG 11.23 DEMO OF gcount() FUNCTION

```cpp
/*PROG 11.23 DEMO OF gcount() FUNCTION */
#include <iostream.h>
#include <conio.h>
#include <ctype.h>
void main()
{
 char str[15];
 clrscr();
 cout<<"__________"<< endl;
 cout<<"ENTER A STRING HERE";
 cout<<""<< endl;
 cin.getline(str,15);
 int len;
 len=cin.gcount();
 cout<<""<< endl;
 cout<<"LENGTH OF STRING IS : - "<< len-1 << endl;
 cout<<""<< endl;
 getch();
}
```

### OUTPUT :

ENTER A STRING HERE
MPSTME NMMS
LENGTH OF STRING IS :- 12
