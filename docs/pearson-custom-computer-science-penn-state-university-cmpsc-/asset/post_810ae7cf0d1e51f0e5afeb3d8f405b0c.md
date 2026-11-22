
## Calculating a Percentage Discount

Another common calculation is determining a percentage discount. For example, suppose a retail business sells an item that is regularly priced at $59.95 and is planning to have a sale where the item's price will be reduced by 20 percent. You have been asked to write a program to calculate the sale price of the item.

To determine the sale price you perform two calculations:

- First, you get the amount of the discount, which is 20 percent of the item's regular price.
- Second, you subtract the discount amount from the item's regular price. This gives you the sale price.

### Program 23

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
   cout << "Regular price: $ " << regularPrice << endl;
   cout << "Discount amount: $ " << discount << endl;
   cout << "Sale price: $ " << salePrice << endl;
   return 0;
}
```

### Program Output

Regular price: $59.95
Discount amount: $11.99
Sale price: $47.96

Line 11 defines three variables. The regularPrice variable holds the item's regular price, and is initialized with the value 59.95. The discount variable will hold the amount of the discount once it is calculated. The salePrice variable will hold the item's sale price.

Line 14 calculates the amount of the 20 percent discount by multiplying regularPrice by 0.2. The result is stored in the discount variable. Line 18 calculates the sale price by subtracting discount from regularPrice. The result is stored in the salePrice variable. The cout statements in lines 21 through 23 display the item's regular price, the amount of the discount, and the sale price.

## In the Spotlight:

### Using the Modulus Operator and Integer Division

The modulus operator (%) is surprisingly useful. For example, suppose you need to extract the rightmost digit of a number. If you divide a number by 10, the remainder will be the rightmost digit. For instance, 123 / 10 = 12 with a remainder of 3. In a computer program you would use the modulus operator to perform this operation. Recall that the modulus operator divides an integer by another integer, and gives the remainder. This is demonstrated in Program 24. The program extracts the rightmost digit of the number 12345.

### Program 24

```cpp
// This program extracts the rightmost digit of a number.
#include <iostream>
using namespace std;

int main()
{
   int number = 12345;
   int rightmost = number % 10;

   cout << "The rightmost digit in "
        << number << " is "
        << rightmost << endl;

   return 0;
}
```

### Program Output

The rightmost digit in 12345 is 5

Interestingly, the expression number % 100 will give you the rightmost two digits in number, the expression number % 1000 will give you the rightmost three digits in number, etc.

The modulus operator (%) is useful in many other situations. For example, Program 25 converts 125 seconds to an equivalent number of minutes, and seconds.

### Program 25

```cpp
// This program converts seconds to minutes and seconds.
#include <iostream>
using namespace std;

int main()
{
   // The total seconds is 125.
   int totalSeconds = 125;

   // Variables for the minutes and seconds
   int minutes, seconds;

   // Get the number of minutes.
   minutes = totalSeconds / 60;

   // Get the remaining seconds.
   seconds = totalSeconds % 60;

   // Display the results.
   cout << totalSeconds << " seconds is equivalent to\n";
   cout << "Minutes: " << minutes << endl;
   cout << "Seconds: " << seconds << endl;
   return 0;
}
```

### Program Output

125 seconds is equivalent to:
Minutes: 2
Seconds: 5

Let's take a closer look at the code:

- Line 8 defines an `int` variable named `totalSeconds`, initialized with the value 125.
- Line 11 declares the `int` variables `minutes` and `seconds`.
- Line 14 calculates the number of minutes in the specified number of seconds. There are 60 seconds in a minute, so this statement divides `totalSeconds` by 60. Notice that we are performing integer division in this statement. Both `totalSeconds` and the numeric literal 60 are integers, so the division operator will return an integer result. This is intentional because we want the number of minutes with no fractional part.
- Line 17 calculates the number of remaining seconds. There are 60 seconds in a minute, so this statement uses the `%` operator to divide the `totalSeconds` by 60, and get the remainder of the division. The result is the number of remaining seconds.
- Lines 20 through 22 display the number of minutes and seconds.

## Checkpoint

- 21 Is the following assignment statement valid or invalid? If it is invalid, why?
  72 = amount;

- 22 How would you consolidate the following definitions into one statement?
  int x = 7;
  int y = 16;
  int z = 28;

- 23 What is wrong with the following program? How would you correct it?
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

- 24 Is the following an example of integer division or floating-point division? What value will be stored in portion?
  portion = 70 / 3;

## 15 Comments

**CONCEPT:** Comments are notes of explanation that document lines or sections of a program. Comments are part of the program, but the compiler ignores them. They are intended for people who may be reading the source code.

It may surprise you that one of the most important parts of a program has absolutely no impact on the way it runs. In fact, the compiler ignores this part of a program. Of course, I’m speaking of the comments.

As a beginning programmer, you might be resistant to the idea of liberally writing comments in your programs. After all, it can seem more productive to write code that actually does something! It is crucial, however, that you develop the habit of thoroughly annotating your code with descriptive comments. It might take extra time now, but it will almost certainly save time in the future.

Imagine writing a program of medium complexity with about 8,000 to 10,000 lines of C++ code. Once you have written the code and satisfactorily debugged it, you happily put it away and move on to the next project. Ten months later you are asked to make a modification to the program (or worse, track down and fix an elusive bug). You open the file that contains your source code and stare at thousands of statements that now make no sense at all. If only you had left some notes to yourself explaining the program’s code. Of course it’s too late now. All that’s left to do is decide what will take less time: figuring out the old program or completely rewriting it!

This scenario might sound extreme, but it's one you don't want to happen to you. Real-world programs are big and complex. Thoroughly documented code will make your life easier, not to mention the other programmers who may have to read your code in the future.

### Single-Line Comments

You have already seen one way to place comments in a C++ program. You simply place two forward slashes (//) where you want the comment to begin. The compiler ignores everything from that point to the end of the line. Program 26 shows that comments may be placed liberally throughout a program.

### Program 26

```cpp
// PROGRAM: PAYROLL.CPP
// Written by Herbert Dorfmann
// This program calculates company payroll
// Last modification: 8/20/2014
#include <iostream>
using namespace std;

int main()
{
   double payRate; // Holds the hourly pay rate
   double hours; // Holds the hours worked
   int employNumber; // Holds the employee number
(The remainder of this program is left out.)
```

In addition to telling who wrote the program and describing the purpose of variables, comments can also be used to explain complex procedures in your code.

### Multi-Line Comments

The second type of comment in C++ is the multi-line comment. Multi-line comments start with /* (a forward slash followed by an asterisk) and end with */ (an asterisk followed by a forward slash). Everything between these markers is ignored. Program 27 illustrates how multi-line comments may be used. Notice that a multi-line comment starts in line 1 with the /* symbol, and it ends in line 6 with the */ symbol.

### Program 27

```
/*
   PROGRAM: PAYROLL.CPP
   Written by Herbert Dorfmann
   This program calculates company payroll
   Last modification: 8/20/2014
*/
#include <iostream>
