
what numbers correspond to which characters. When your program prints out a character, rather than displaying the number, it goes and finds the character to display in the ASCII table.⁸

## The dirty little secret of floating point numbers

I want to let you in on something about floating point numbers like float or double—they sure sound good in practice, since they can represent a huge range of values. The maximum value a double can represent is about 1.8 × 10^308. That’s a number with 308 zeros at the end of it. But a double is only 8 bytes—doesn’t that mean it can store only 2^32 (18,446,744,073,709,551,616) possible values? (That’s a LOT of zeros, but it’s not 308 zeros.)

Yes, that’s right! In fact, a double can only represent about 18 quintillion numbers. That’s very large—so large I had to look up what the name for a number with 18 zeros. But it’s still not 308 zeros. Floating point numbers allow you to exactly represent only a small number of the values that are in their actual overall range by using a format similar to scientific notation.

In scientific notation, you write out numbers in the form x × 10^y. The x usually stores the first few digits of the number, and the y value, the exponent, stores the power to raise the number to. For example, you could write the distance between the sun and the earth as 9.2956 × 10^7 miles (approximately 93 million miles).

This allows the computer to store really big numbers by putting a very large number in the exponent. But the non-exponent part can’t store 300 digits, it can only store about 15 digits. So you can only get 15 digits of precision when you work with floating point numbers. If you’re dealing with relatively small values, then the difference between the number the computer stores, and the actual number, will be very small. If you’re working with huge values, well, you’re going to have large absolute error, even if the relative error is small. For example, if I had only two digits of precision, I could write that the earth is 9.3 × 10^7 miles from the sun. That’s very close, in relative terms, to the right value (less than 1% off). But in absolute terms, it’s 44 thousand miles! That’s nearly twice the circumference of the earth. But of course, that’s using only 2 digits of precision. With 15, you can get a lot closer for numbers as small as a million.

In most cases, the inexactness of floating point numbers won’t affect you unless you’re doing some serious number crunching or scientific computing, but when it matters, it matters.

## The dirty little secret of integers

Integers, too, have their own dirty laundry. The fact is, integers and floating point numbers don’t get along. Integers, unlike floating point numbers, always store exactly the integer value you put into them; but they truly hate the decimal point. When you do math with an integer, and the result is not another integer, the result is truncated. The non-decimal component is exact, but the rest is thrown out.

For example, you would probably fail any math test were you said that 5/2 = 2. But this is actually exactly what the computer will do! If you want to get the answer with decimal places, you need to use a non-integer type.

⁸ I would be remiss in not saying that the ASCII table is quite small—it has only 256 values. This means that ASCII is not suitable for use with languages like Japanese or Chinese, which have many more characters than 256. Dealing with these complications involves introducing the idea of Unicode, which is outside the scope of this book. You can read more about it here: http://www.cprogramming.com/tutorial/unicode.html

When you actually write numbers into your program, they are assumed to be integers—that's why 5/2 evaluates to 2. But if you put a decimal point in the number, for example, 5.0/2.0, then the compiler will interpret the operation as a floating point equation, and give you back the answer you expect—2.5.

## Quiz yourself

- 1. What variable type should you use if you want to store a number like 3.1415?
- A. int
- B. char
- C. double
- D. string

- 2. Which of the following is the correct operator to compare two variables?
- A. :=
- B. =
- C. equal
- D. ==

- 3. How do you get access to the string data type?
- A. It is built into the language, so you don't need to do anything
- B. Since strings are used for IO, you include the iostream header file
- C. You include the string header file
- D. C++ doesn't support strings

- 4. Which of the following is not a correct variable type?
- A. double
- B. real
- C. int
- D. char

- 5. How can you read in an entire line from the user?
- A. use cin>>
- B. Use readline
- C. use getline
- D. You cannot do this easily

- 6. What would be displayed on the screen for this expression in C++: cout << 1234/2000?
- A. 0
- B. .617
- C. Roughly .617, but the result cannot be precisely stored in a floating point number
- D. It depends on the types of the two sides of the equation

- 7. Why does C++ need a char type if there are already integers?
- A. Because characters and integers are completely different kinds of data, one is a number, one is a letter
- B. For backward compatibility with C
- C. To make it easy to read in, and print out, actual characters rather than numbers, even though chars are stored as numbers
- D. For internationalization support, to handle languages like Chinese and Japanese, that have many characters

(View solution on page 353)

## Practice problems

- 1. Write a program that outputs your name.
- 2. Write a program that reads in two numbers and adds them together.
- 3. Write a program that performs division of two numbers read from the user and prints out an exact result. Make sure to test your program with both integer inputs and decimal inputs.

## Chapter 4: If Statements

So far you've seen how to make a program that marches directly from one statement to the next, with no way of varying what happens other than displaying different values calculated from input by the user. **If statements** allows you to control whether a program enters a section of code or not based on whether a given condition is true or false. In other words, the if statement allows the program to select different actions based upon the user's input. For example, by using an if statement to check whether a user entered a correct password, your program can decide whether a user is allowed access to the program.

### Basic syntax for if

The structure of an if statement is simple:

```
if ( <expression is true> )
    Execute this statement
```

Or

```
if ( <expression is true> )
{
    Execute everything in this block
}
```

The code that follows the if statement (and that is conditionally executed) is called the **body** of the if statement (just like the code in the main function was called the body of the main function).

Here is a simple and silly example that shows the syntax:

```
if ( 5 < 10 )
    cout << "Five is now less than ten, that's a big surprise";
```

Here, we're just evaluating the statement, "is five less than ten", to see if it is true or not; with any luck, it's not! If you want, you can write your own full program including iostream and put this in the main function and run it to test that out.

Here's an example showing the use of curly braces with multiple statements:

```
if ( 5 < 10 )
{
    cout << "Five is now less than ten, that's a big surprise\n";
    cout << "I hope this computer is working correctly.\n";
}
```

If you have more than one line after an if statement, you need to use the curly braces to make sure the whole block is executed only if the if statement evaluates to true. I recommend always putting the curly braces around the body of the if statement. If you do this, you never have to remember to put them in when you want more than one statement to be executed, and you make the body of the if statement more visually clear. A common mistake is to add a second statement to the body of an if statement without adding the curly braces, which causes that second statement to always execute.

```
if ( 5 < 10 )
    cout << "Five is now less than ten, that's a big surprise\n";
```
