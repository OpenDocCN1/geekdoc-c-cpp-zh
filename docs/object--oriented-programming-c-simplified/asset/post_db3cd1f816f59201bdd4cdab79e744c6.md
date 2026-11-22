
object has a streambuf-derived object attached, and the two classes work together; the istream class does the formatting, and the streambuf class does the low-level buffered input. The class provides a number of methods for input handling such as get, getline, read, peek, gcount, ignore, eatwhite, putback etc. This class also contains overloaded extraction operator >> for handling all data types such as int, signed int, char, long, double, float, long double. The extraction operator is also overloaded for handling streambuf and istream types of objects.

### 3. istream_withassign Class

The istream_withassign class is a variant istream that allows object assignment. The predefined object cin is an object of this class and thus may be reassigned at run time to a different istream class.

### 4. ostream_withassign Class

The ostream_withassign class is variant of ostream that allows object assignment. The predefined object cout, cerr and clog are objects of this class and thus may be reassigned at run time to a different ostream object.

## 11.3 UNFORMATTED INPUT/OUTPUT

Until now is all the program with the help of cin and cout we have taking input without making use of any formatting function. Thus, general syntax of using data as input and output is as follows :

```
cin >> data1 >> data2 >> data3 >> ..... >> data n;
cout << data1 << data2 << data3 << ... << data n;
```

Where data1, data2... are variables of int, char, float etc.

Here data is scanned as it is input and similarly it is displayed as it is. This is because the operators >> and << are overloaded for all the basic types like int, char, unsigned, float etc.

In case of string data the input breaks at occurrence of very first white space character like tab or space. Similarly for reading int, float etc., input must match the type of variable in which you are accepting it.

Before discussing how to format data for input and output we first see a few functions for input and output character, scanning and printing strings.

### 1. The get Function

This function is used to scan a single character from the keyboard. There are two different syntaxes of using get function.

- (a) void cin.get(char);
- (b) char cin.get();

In the first syntax get function takes an argument of type char. This is used as :

```
char x;
cin.get(x);
```

The input character entered from keyboard is taken into x. In the second syntax the entered character is returned by the get function. This is used as :

```
char x = cin.get();
```

### 2. The put Function

The put function is used to put a single character onto the screen. Its general syntax is given as :

```
void put(char);
```

The character to be displayed is passed as argument to function put. This is used as :

```
char x = 'P';
cout.put(x);
```

We can even pass ASCII values to put function which is converted internally to their character counterpart i.e.,

```
cout.put(97)
```

Will display a.

### 3. The getline Function

The syntax of the function is given as :

```
istream& getline(char *pch, int ncount, char delim = '\n');
```

We have seen usage of this function in a number of programs earlier. The function getline scans characters into the array pch till nCount-1 has been scanned or delim is encountered, the default is '\n'. An example.

```
char str[20];
cin.getline(str, 20, '$');
```

This function scans first 19 characters or breaks at the very first occurrence of '$' character. The function getline scans all white characters like tab, spaces etc. As the function returns reference of istream type we can write function getline as :

```
char s1[10], s2[10];
cin.getline(s1, 10).getline(s2, 10);
```

### 4. The write Function

```
ostream & write(const char *pch, int nCount);
```

The function displays nCount characters from the array pch. For instance.

```
cout.write("hello", 3);
display : hel
```

As return type of function write is ostream type we can write multiple write statements to form one as :

```
cout.write("hello", 5).write("world", 6);
```

is equal to

```
cout.write("hello", 5);
cout.write("world", 6);
```

### 5. The gcount Function

The prototype is

```
int gcount() const;
```

Returns the number of characters extracted by the last unformatted input function. Formatted extraction operators may call unformatted input functions and thus reset this number.

### 6. The putback Function

The prototype of the function is given as :

```
istream & putback(char ch);
```

Puts a character back into the input stream. The putback function may fail and set the error state. If ch does not match the character that was previously extracted, the result is undefined.

### 7. The peek Function

The prototype is given as :

```
int peek();
```

Returns the next character without extracting it from the stream. Returns EOF if the stream is end of file.

### 8. The eatwhite Function

The prototype is given as follows :

```
void eatwhite();
```

Extract white spaces from the stream by advancing the get pointer past spaces and tabs.

### 9. The ignore Function

```
istream & ignore(int nCount = -1, int delim = EOF);
```

Extracts and discards up to nCount characters. Extraction stops if the delimiter delim is extracted or the end of file is reached. If delim = EOF (the default), then only the end of file condition causes termination. The delimiter character is extracted.

For all the functions from 5 to 9 usages is given in the programs given later.

/*PROG 11.1 DEMO OF INPUTTING A CHARACTER USING get()*/

#include <iostream.h>
#include <conio.h>

void main()
{
    clrscr();

    char ch;

    cout<<"Enter a character :=";
    cin.get(ch);

    cout<<"You have entered :="<<ch<<endl;
    getch();
}

OUTPUT :
Enter a character := S
You have entered := S

EXPLANATION : We simply input a character from the user and accept it using cin.get() function. Later we display the character using cout.

/*PROG 11.2 DEMO OF INPUTTING A CHARACTER USING get() AND OUTPUT USING put()*/

#include <iostream.h>
#include <conio.h>

void main()
{
    char ch;
    clrscr();

    cout<<"Enter a character :=";
    ch=cin.get();

    cout<<"You entered :=";
    cout.put(ch);
    getch();
}

OUTPUT :
Enter a character = a
You entered : = a

EXPLANATION : Here, we have used the second version of cin.get() which returns the character entered by the user. This is stored in ch. This character is then displayed back using cout.put(ch)

/*PROG 11.3 DEMO OF put()*/

#include <iostream.h>
#include <conio.h>

void main()
{
char ch = 97;
clrscr();
cout << "Character is :=";
cout.put(ch);

getch();
}

OUTPUT :
Character is = a

EXPLANATION : A character can store integers in terms of ASCII values of characters. Hence 97 is stored in the character ch. When we display it we get character 'a'.

/*PROG 11.4 DISPLAYING ASCII AND CHARACTER VALUES */

#include <iostream.h>
#include <conio.h>

void main()
{
char ch;
clrscr();

for(ch=65;ch<91;ch++)
{
    cout << int(ch) << "<--->";
    cout.put(ch) << "\n";
    ch++;
    cout << int(ch) << "<--->";
    cout.put(ch) << endl;
}
getch();
}

OUTPUT :
65---> A 66---> B
67---> C 68---> D
69---> E 70---> F
71---> G 72---> H
73---> I 74---> J
75---> K 76---> L
77---> M 78---> N
79---> O 80---> P
81---> Q 82---> R
83---> S 84---> T
85---> U 86---> V
87---> W 88---> X
89---> Y 90---> Z

EXPLANATION : In the program we are displaying alphabets in upper-case and their ASCII values too. Note we have type casted character to int thus statement int(ch) displays ASCII value of ch. But put method displays the character value only.

/*PROG 11.5 ENTER A LINE OF TEXT AND DISPLAY IT BACK USING get() AND put() FUNCTION */
#include <iostream.h>
#include <conio.h>
void main()
{
    char ch;
    clrscr();

    cout << "Enter a line of text" << endl;
    cin.get(ch);
    while(ch!='\n')
    {
    cout.put(ch);
    cin.get(ch);
    }
    getch();
}
OUTPUT :
Enter a line of text
this is NMIMS university
this is NMIMS university

EXPLANATION : The first character of line entered is scanned in ch using get method. It is checked whether entered character is '\n' or not. If it is not we display it on to the screen using put and scan the next character again. As soon as next character scanned in equal to '\n' the while loop terminates. Note the whole line is displayed when you press Enter. The entered data is stored in the input before displaying back to screen.

/*PROG 11.6 ENTER A LINE OF TEXT AND DISPLAY IT BACK USING getline AND cout */
#include <iostream.h>
#include <conio.h>
void main()
{
char str[50];
clrscr();
cout << "Enter line of text" << endl;
cin.getline(str,50);
cout << "You entered " << endl;
cout << str << endl;
getch();
}
OUTPUT :
Enter line of text
