
The stream function putback lets you put the last character extracted from the input stream by the get function back into the input stream. The stream function peek looks into the input stream and tells you what the next character is without removing it from the input stream. By using these functions, after determining that the next input is a number, you can read it as a number. You do not have to read the digits of the number as characters and then convert these characters to that number.

The syntax to use the function putback is:

```
istreamVar.putback(ch);
```

Here, istreamVar is an input stream variable, such as cin, and ch is a char variable.

The peek function returns the next character from the input stream but does not remove the character from that stream. In other words, the function peek looks into the input stream and checks the identity of the next input character. Moreover, after checking the next input character in the input stream, it can store this character in a designated memory location without removing it from the input stream. That is, when you use the peek function, the next input character stays the same, even though you know what it is.

The syntax to use the function peek is:

```
ch = istreamVar.peek();
```

Here, istreamVar is an input stream variable, such as cin, and ch is a char variable.

Notice how the function peek is used. First, the function peek is used in an assignment statement. It is not a stand-alone statement like get, ignore, and putback. Second, the function peek has empty parentheses. Until you become comfortable with using a function and learn how to write one, pay close attention to how to use a predefined function.

The following example illustrates how to use the peek and putback functions.

## EXAMPLE 3-7

```
//Functions peek and putback
#include <iostream>
using namespace std;
int main()
{
    char ch;
    cout << "Line 1: Enter a string: "; //Line 1
    cin.get(ch); //Line 2
    cout << endl; //Line 3
    cout << "Line 4: After first cin.get(ch); "
         << "ch = " << ch << endl;       //Line 4

    cin.get(ch);                         //Line 5
    cout << "Line 6: After second cin.get(ch); "
         << "ch = " << ch << endl;       //Line 6

    cin.putback(ch);                     //Line 7
    cin.get(ch);                         //Line 8
    cout << "Line 9: After putback and then "
         << "cin.get(ch); ch = " << ch << endl; //Line 9

    ch = cin.peek();                     //Line 10
    cout << "Line 11: After cin.peek(); ch = "
         << ch << endl;                  //Line 11

    cin.get(ch);                         //Line 12
    cout << "Line 13: After cin.get(ch); ch = "
         << ch << endl;                  //Line 13

} return 0;
```

Sample Run: In this sample run, the user input is shaded.

```
Line 1: Enter a string: abcd
Line 4: After first cin.get(ch); ch = a
Line 6: After second cin.get(ch); ch = b
Line 9: After putback and then cin.get(ch); ch = b
Line 11: After cin.peek(); ch = c
Line 13: After cin.get(ch); ch = c
```

The user input, abcd, allows you to see the effect of the functions get, putback, and peek in the preceding program. The statement in Line 1 prompts the user to enter a string. In Line 2, the statement cin.get(ch); extracts the first character from the input stream and stores it in the variable ch. So after Line 2 executes, the value of ch is 'a'.

The cout statement in Line 4 outputs the value of ch. The statement cin.get(ch); in Line 5 extracts the next character from the input stream, which is 'b', and stores it in ch. At this point, the value of ch is 'b'.

The cout statement in Line 6 outputs the value of ch. The cin.putback(ch); statement in Line 7 puts the previous character extracted by the get function, which is 'b', back into the input stream. Therefore, the next character to be extracted from the input stream is 'b'.

The cin.get(ch); statement in Line 8 extracts the next character from the input stream, which is still 'b', and stores it in ch. Now the value of ch is 'b'. The cout statement in Line 9 outputs the value of ch as 'b'.

In Line 10, the statement ch = cin.peek(); checks the next character in the input stream, which is 'c', and stores it in ch. The value of ch is now 'c'. The cout statement in Line 11 outputs the value of ch. The cin.get(ch) statement in Line 12 extracts the next character from the input stream and stores it in ch. The cout statement in Line 13 outputs the value of ch, which is still 'c'.

Note that the statement ch = cin.peek(); in Line 10 did not remove the character 'c' from the input stream; it only peeked into the input stream. The output of Lines 11 and 13 demonstrates this functionality.

## The Dot Notation between I/O Stream Variables and I/O Functions: A Precaution

In the preceding sections, you learned how to manipulate an input stream to get data into a program. You also learned how to use the functions get, ignore, peek, and putback. It is important that you use these functions exactly as shown. For example, to use the get function, you used statements such as the following:

```
cin.get(ch);
```

Omitting the dot—that is, the period between the variable cin and the function name get—results in a syntax error. For example, in the statement:

```
cin.get (ch);
```

cin and get are two separate identifiers separated by a dot. In the statement:

```
cinget(ch);
```

cinget becomes a new identifier. If you used cinget(ch); in a program, the compiler would try to resolve an undeclared identifier, which would generate an error. Similarly, missing parentheses, as in cin.getch, result in a syntax error. Also, remember that you must use the input functions together with an input stream variable. If you try to use any of the input functions alone—that is, without the input stream variable—the compiler might generate an error message such as “undeclared identifier.” For example, the statement get(ch); could result in a syntax error.

As you can see, several functions are associated with an istream variable, each doing a specific job. Recall that the functions get, ignore, and so on are members of the data type istream. Called the dot notation, the dot separates the input stream variable name from the member, or function, name. In fact, in C++, the dot is an operator called the member access operator.

> NOTE C++ has a special name for the data types istream and ostream. The data types istream and ostream are called classes. The variables cin and cout also have special names, called objects. Therefore, cin is called an istream object, and cout is called an ostream object. In fact, stream variables are called stream objects. You will learn these concepts in Chapter 11 later in this book.

## Input Failure

Many things can go wrong during program execution. A program that is syntactically correct might produce incorrect results. For example, suppose that a part-time employee's paycheck is calculated by using the following formula:

```
wages = payRate * hoursWorked;
```

If you accidentally type + in place of *, the calculated wages would be incorrect, even though the statement containing a + is syntactically correct.

What about an attempt to read invalid data? For example, what would happen if you tried to input a letter into an int variable? If the input data did not match the corresponding variables, the program would run into problems. For example, trying to read a letter into an int or double variable would result in an input failure. Consider the following statements:

```
int a, b, c;
double x;
```

If the input is:

W 54

then the statement:

```
cin >> a >> b;
```

would result in an input failure, because you are trying to input the character 'W' into the int variable a. If the input were:

35 67.93 48

then the statement:

```
cin >> a >> x >> b;
```

would result in storing 35 in a, 67.93 in x, and 48 in b.

Now consider the following read statement with the previous input (the input with three values):

```
cin >> a >> b >> c;
```

This statement stores 35 in a and 67 in b. The reading stops at . (the decimal point). Because the next variable c is of the data type int, the computer tries to read . into c, which is an error. The input stream then enters a state called the fail state.

What actually happens when the input stream enters the fail state? Once an input stream enters the fail state, all further I/O statements using that stream are ignored. Fortunately, the program quietly continues to execute with whatever values are stored in variables and produces incorrect results. The program in Example 3-8 illustrates an input failure. This program on your system may produce different results.
