
contribution = monthlyPay * 0.05;
cout << "5 percent is $ " << contribution
     << " per month.\n";
// Calculate and display a 7% contribution.
contribution = monthlyPay * 0.07;
cout << "7 percent is $ " << contribution
     << " per month.\n";
// Calculate and display a 10% contribution.
contribution = monthlyPay * 0.1;
cout << "10 percent is $ " << contribution
     << " per month.\n";
return 0;
}

**Program Output**
5 percent is $300 per month.
7 percent is $420 per month.
10 percent is $600 per month.

Line 11 defines two variables: monthlyPay and contribution. The monthlyPay variable, which is initialized with the value 6000.0, holds the amount of your monthly pay. The contribution variable will hold the amount of a contribution to the retirement plan.

The statements in lines 14 through 16 calculate and display 5 percent of the monthly pay. The calculation is done in line 14, where the monthlyPay variable is multiplied by 0.05. The result is assigned to the contribution variable, which is then displayed in line 15.

Similar steps are taken in Lines 18 through 21, which calculate and display 7 percent of the monthly pay, and lines 24 through 26, which calculate and display 10 percent of the monthly pay.

## Calculating a Percentage Discount

Another common calculation is determining a percentage discount. For example, suppose a retail business sells an item that is regularly priced at $59.95, and is planning to have a sale where the item's price will be reduced by 20 percent. You have been asked to write a program to calculate the sale price of the item.

To determine the sale price you perform two calculations:

- First, you get the amount of the discount, which is 20 percent of the item's regular price.
- Second, you subtract the discount amount from the item's regular price. This gives you the sale price.

Program 2-22 shows how this is done in C++.

### Program 2-22

```cpp
// This program calculates the sale price of an item
// that is regularly priced at $59.95, with a 20 percent
// discount subtracted.
#include <iostream>
using namespace std;

int main()
{
   // Variables to hold the regular price, the
   // amount of a discount, and the sale price.
   double regularPrice = 59.95, discount, salePrice;

   // Calculate the amount of a 20% discount.
   discount = regularPrice * 0.2;

   // Calculate the sale price by subtracting the
   // discount from the regular price.
   salePrice = regularPrice - discount;

   // Display the results.
   cout << "Regular price: $" << regularPrice << endl;
   cout << "Discount amount: $" << discount << endl;
   cout << "Sale price: $" << salePrice << endl;
   return 0;
}
```

### Program Output

Regular price: $59.95
Discount amount: $11.99
Sale price: $47.96

Line 11 defines three variables. The regularPrice variable holds the item's regular price, and is initialized with the value 59.95. The discount variable will hold the amount of the discount once it is calculated. The salePrice variable will hold the item's sale price.

Line 14 calculates the amount of the 20 percent discount by multiplying regularPrice by 0.2. The result is stored in the discount variable. Line 18 calculates the sale price by subtracting discount from regularPrice. The result is stored in the salePrice variable. The cout statements in lines 21 through 23 display the item's regular price, the amount of the discount, and the sale price.

### Checkpoint

2.19 Is the following assignment statement valid or invalid? If it is invalid, why?

```cpp
72 = amount;
```

2.20 How would you consolidate the following definitions into one statement?

```cpp
int x = 7;
int y = 16;
int z = 28;
```

2.21 What is wrong with the following program? How would you correct it?

```cpp
#include <iostream>
using namespace std;

int main()
{
   number = 62.7;
   double number;
   cout << number << endl;
   return 0;
}
```

2.22 Is the following an example of integer division or floating-point division? What value will be stored in portion?

```cpp
portion = 70 / 3;
```

## 2.14 Comments

CONCEPT: Comments are notes of explanation that document lines or sections of a program. Comments are part of the program, but the compiler ignores them. They are intended for people who may be reading the source code.

It may surprise you that one of the most important parts of a program has absolutely no impact on the way it runs. In fact, the compiler ignores this part of a program. Of course, I’m speaking of the comments.

As a beginning programmer, you might be resistant to the idea of liberally writing comments in your programs. After all, it can seem more productive to write code that actually does something! It is crucial, however, that you develop the habit of thoroughly annotating your code with descriptive comments. It might take extra time now, but it will almost certainly save time in the future.

Imagine writing a program of medium complexity with about 8,000 to 10,000 lines of C++ code. Once you have written the code and satisfactorily debugged it, you happily put it away and move on to the next project. Ten months later you are asked to make a modification to the program (or worse, track down and fix an elusive bug). You open the file that contains your source code and stare at thousands of statements that now make no sense at all. If you only had left some notes to yourself explaining the program’s code. Of course it’s too late now. All that’s left to do is decide what will take less time: figuring out the old program or completely rewriting it!

This scenario might sound extreme, but it’s one you don’t want to happen to you. Real world programs are big and complex. Thoroughly documented code will make your life easier, not to mention the other programmers who may have to read your code in the future.

### Single-Line Comments

You have already seen one way to place comments in a C++ program. You simply place two forward slashes (//) where you want the comment to begin. The compiler ignores everything from that point to the end of the line. Program 2-23 shows that comments may be placed liberally throughout a program.

**Program 2-23**

```cpp
// PROGRAM: PAYROLL.CPP
// Written by Herbert Dorfmann
// This program calculates company payroll
// Last modification: 8/20/2010
#include <iostream>
using namespace std;

int main()
{
   double payRate;     // Holds the hourly pay rate
   double hours;       // Holds the hours worked
   int empNumber;      // Holds the employee number
```

(The remainder of this program is left out.)

In addition to telling who wrote the program and describing the purpose of variables, comments can also be used to explain complex procedures in your code.

### Multi-Line Comments

The second type of comment in C++ is the multi-line comment. Multi-line comments start with /* (a forward slash followed by an asterisk) and end with */ (an asterisk followed by a forward slash). Everything between these markers is ignored. Program 2-24 illustrates how multi-line comments may be used. Notice that a multi-line comment starts in line 1 with the /* symbol, and it ends in line 6 with the */ symbol.

**Program 2-24**

```cpp
/*
   PROGRAM: PAYROLL.CPP
   Written by Herbert Dorfmann
   This program calculates company payroll
   Last modification: 8/20/2010
*/
#include <iostream>
using namespace std;

int main()
{
double payRate; // Holds the hourly pay rate
double hours; // Holds the hours worked
int employeeNumber; // Holds the employee number
(The remainder of this program is left out.)
```

Unlike a comment started with //, a multi-line comment can span several lines. This makes it more convenient to write large blocks of comments because you do not have to mark every line. Consequently, the multi-line comment is inconvenient for writing single-line comments because you must type both a beginning and ending comment symbol.

> NOTE: Many programmers use a combination of single-line comments and multi-line comments in their programs. Convenience usually dictates which style to use.

Remember the following advice when using multi-line comments:

- Be careful not to reverse the beginning symbol with the ending symbol.
- Be sure not to forget the ending symbol.

Both of these mistakes can be difficult to track down, and will prevent the program from compiling correctly.

## 2.15 Focus on Software Engineering: Programming Style

CONCEPT: Programming style refers to the way a programmer uses identifiers, spaces, tabs, blank lines, and punctuation characters to visually arrange a program’s source code. These are some, but not all, of the elements of programming style.

In Chapter 1 you learned that syntax rules govern the way a language may be used. The syntax rules of C++ dictate how and where to place key words, semicolons, commas, braces, and other components of the language. The compiler’s job is to check for syntax errors and, if there are none, generate object code.

When the compiler reads a program it processes it as one long stream of characters. The compiler doesn’t care that each statement is on a separate line, or that spaces separate operators from operands. Humans, on the other hand, find it difficult to read programs that aren’t written in a visually pleasing manner. Consider Program 2-25 for example.
