
variable is called its value; that is, the value of a variable is the item written on the figurative blackboard. In the program in Display 2.1, number_of_bars, one_weight, and total_weight are variables. For example, when this program is run with the input shown in the sample dialogue, number_of_bars has its value set equal to the number 11 with the statement

```
cin >> number_of_bars;
```

Later, the value of the variable number_of_bars is changed to 12 when a second copy of the same statement is executed. We will discuss exactly how this happens a little later in this chapter.

Of course, variables are not blackboards. In programming languages, variables are implemented as memory locations. The compiler assigns a memory location (of the kind discussed in Chapter 1) to each variable name in the program. The value of the variable, in a coded form consisting of 0s and 1s, is kept in the memory location assigned to that variable. For example, the three variables in the program shown in Display 2.1 might be assigned the memory locations with addresses 1001, 1003, and 1007. The exact numbers will depend on your computer, your compiler, and a number of other factors. We do not know, or even care, what addresses the compiler will choose for the variables in our program. We can think as though the memory locations were actually labeled with the variable names.

## DISPLAY 2.1 A C++ Program (part 1 of 2)

```
1 #include <iostream>
2 using namespace std;
3 int main( )
4 {
5    int number_of_bars;
6    double one_weight, total_weight;
7
8   cout << "Enter the number of candy bars in a package\n";
9   cout << "and the weight in ounces of one candy bar.\n";
10  cout << "Then press return.\n";
11  cin >> number_of_bars;
12  cin >> one_weight;
13
14  total_weight = one_weight * number_of_bars;
15
16  cout << number_of_bars << " candy bars\n";
17  cout << "one weighs " << " ounces each\n";
18  cout << "Total weight is " << total_weight << " ounces.\n";
19
20  cout << "Try another brand.\n";
21  cout << "Enter the number of candy bars in a package\n";
22  cout << "and the weight in ounces of one candy bar.\n";
```

## DISPLAY 2.1 A C++ Program (part 2 of 2)

```
23  cout << "Then press return.\n";
24  cin >> number_of_bars;
25  cin >> one_weight;
26
27  total_weight = one_weight * number_of_bars;
28
29  cout << number_of_bars << " candy bars\n";
30  cout << one_weight << " ounces each\n";
31  cout << "Total weight is " << total_weight << " ounces.\n";
32
33  cout << "Perhaps an apple would be healthier.\n";
34
35  return 0;
36 }
```

## Sample Dialogue

> Enter the number of candy bars in a package and the weight in
> ounces of one candy bar.
> Then press return.
> 11 2.1
> 11 candy bars
> 2.1 ounces each
> Total weight is 23.1 ounces.
> Try another brand.
> Enter the number of candy bars in a package and the weight in
> ounces of one candy bar.
> Then press return.
> 12 1.8
> 12 candy bars
> 1.8 ounces each
> Total weight is 21.6 ounces.
> Perhaps an apple would be healthier.

## Names: Identifiers

The first thing you might notice about the names of the variables in our sample programs is that they are longer than the names normally used for variables in mathematics classes. To make your program easy to understand, you should always use meaningful names for variables. The name of a variable (or other item you might define in a program) is called an identifier.

## Cannot Get Programs to Run?

If you cannot get your C++ programs to compile and run, read the Programming Tip in Chapter 1 entitled “Getting Your Program to Run.” That section has tips for dealing with variations in C++ compilers and C++ environments.

An identifier must start with either a letter or the underscore symbol, and all the rest of the characters must be letters, digits, or the underscore symbol. For example, the following are all valid identifiers:

- `x`
- `x1`
- `x_1`
- `_abc`
- `ABC123z7`
- `sum`
- `RATE`
- `count`
- `data2`
- `Big_Bonus`

All of the previously mentioned names are legal and would be accepted by the compiler, but the first five are poor choices for identifiers, since they are not descriptive of the identifier’s use. None of the following are legal identifiers and all would be rejected by the compiler:

- `12`
- `3X`
- `%change`
- `data-1`
- `myfirst.c`
- `PROG.CPP`

The first three are not allowed because they do not start with a letter or an underscore. The remaining three are not identifiers because they contain symbols other than letters, digits, and the underscore symbol.

C++ is a case-sensitive language; that is, it distinguishes between uppercase and lowercase letters in the spelling of identifiers. Hence the following are three distinct identifiers and could be used to name three distinct variables:

- `rate`
- `RATE`
- `Rate`

However, it is not a good idea to use two such variants in the same program, since that might be confusing. Although it is not required by C++, variables are often spelled with all lowercase letters. The predefined identifiers, such as main, cin, cout, and so forth, must be spelled in all lowercase letters. We will see uses for identifiers spelled with uppercase letters later in this chapter.

A C++ identifier can be of any length, although some compilers will ignore all characters after some specified and typically large number of initial characters.

## Identifiers

Identifiers are used as names for variables and other items in a C++ program. An identifier must start with either a letter or the underscore symbol, and the remaining characters must be all letters, digits, or the underscore symbol.

There is a special class of identifiers, called **keywords** or **reserved words**, that have a predefined meaning in C++ and that you cannot use as names for variables or anything else. In this book, keywords are written in a different type font like so: `int`, `double`. (And now you know why those words were written in a funny way!) A complete list of keywords is given in Appendix 1.

You may wonder why the other words that we defined as part of the C++ language are not on the list of keywords. What about words like `cin` and `cout`? The answer is that you are allowed to redefine these words, although it would be confusing to do so. These predefined words are not keywords; however, they are defined in libraries required by the C++ language standard. We will discuss libraries later in this book. For now, you need not worry about libraries. Needless to say, using a predefined identifier for anything other than its standard meaning can be confusing and dangerous, and thus should be avoided. The safest and easiest practice is to treat all predefined identifiers as if they were keywords.

## Variable Declarations

Every variable in a C++ program must be *declared*. When you **declare** a variable you are telling the compiler—and, ultimately, the computer—what kind of data you will be storing in the variable. For example, the following two declarations from the program in Display 2.1 declare the three variables used in that program:

```
int number_of_bars;
double one_weight, total_weight;
```

When there is more than one variable in a declaration, the variables are separated by commas. Also, note that each declaration ends with a semicolon.

The word `int` in the first of these two declarations is an abbreviation of the word **integer**. (But in a C++ program you must use the abbreviated form `int`. Do not write out the entire word `integer`.) This line declares the identifier `number_of_bars` to be a variable of *type* `int`. This means that the value of `number_of_bars` must be a whole number, such as 1, 2, -1, 0, 37, or -288.

The word `double` in the second of these two lines declares the two identifiers `one_weight` and `total_weight` to be variables of type `double`. A variable of type `double` can hold numbers with a fractional part, such as 1.75 or -0.55. The kind of data that is held in a variable is called its **type** and the name for the type, such as `int` or `double`, is called a **type name**.

Every variable in a C++ program must be declared before the variable can be used. There are two natural places to declare a variable: either just before it is used or at the start of the main part of your program right after the lines

```
int main()
{
```

Do whatever makes your program clearer.
