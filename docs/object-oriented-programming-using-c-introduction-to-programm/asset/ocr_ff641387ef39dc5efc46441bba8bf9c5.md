> No matter how many decimal positions you specify, C++ will always display six post-decimal positions unless you explicitly set a precision for output.

the argument to the precision() function becomes the number of decimal places shown, instead of the precision. For example, the following code segment produces 12.9877, displaying four decimal places instead of four digits in total as it would without using fixed:

```
cout.precision(4);
cout << fixed;
cout << 12.98765 << endl;
```

Many manipulators have been coded and placed in libraries included with your C++ compiler. You already have used the endl manipulator to output a newline character and flush the output stream. It is easy to use endl because you can chain it with the insertion operator ( << ) within the same statements as other output. For example, you have written statements similar to the following in your C++ programs:

```
cout << "Hello" << endl << "How are you?" << endl;
```

> In addition to endl, C++ provides a flush manipulator to flush the stream without sending a newline character; and also provides an endl manipulator to send a null character rather than a newline.

> Even though manipulators are functions, and function names usually are followed by parentheses, this book leaves off the parentheses when referring to manipulators that do not need arguments. For example, this book refers to endl not endl(). A manipulator requires parentheses when you call it. Then this book uses parentheses when referring to it.

# USING THE setprecision() MANIPULATOR

You use the setprecision() manipulator to specify the number of decimals that will display. The setprecision() manipulator works like the precision() function—it specifies the number of significant digits to display. However, it is considered a manipulator instead of a member function because you can chain a call to setprecision() along with other output and the insertion operator, rather than using an object and a dot operator, as you do with cout.precision().

Any C++ manipulator, such as setprecision(), that takes an argument requires the inclusion of the iomanip file in your program. Any manipulator, such as endl, that does not take an argument does not require the inclusion of iomanip.

The program in Figure 13-14 produces the output in Figure 13-15. The program uses the setprecision() manipulator in a loop, and increases the value of its argument from 0 through 6. When the precision is set to 0, the output shows four decimal places, which is the minimum that can be shown while still expressing the value. When the precision is set to 1, one decimal place is shown; the value .8888 becomes .9 when set to display a single decimal place. When the setprecision() argument is 0, but smaller than the number of digits in the output value, rounding takes place. When the argument to the setprecision() manipulator is greater than or equal to the number of digits in the value to be output, then the full value is shown.