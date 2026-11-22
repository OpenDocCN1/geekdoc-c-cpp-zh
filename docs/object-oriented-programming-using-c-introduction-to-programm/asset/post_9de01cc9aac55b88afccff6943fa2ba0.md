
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

> In addition to endl, C++ provides a flush manipulator to flush the stream without sending a newline character; and also provides an ends manipulator to send a null character rather than a newline.

> Even though manipulators are functions, and function names usually are followed by parentheses, this book leaves off the parentheses when referring to manipulators that do not need arguments. For example, this book refers to endl not endl(). A manipulator requires parentheses when you call it. Then this book uses parentheses when referring to it.

## USING THE setprecision() MANIPULATOR

You use the setprecision() manipulator to specify the number of decimals that will display. The setprecision() manipulator works like the precision() function—it specifies the number of significant digits to display. However, it is considered a manipulator instead of a member function because you can chain a call to setprecision() along with other output and the insertion operator, rather than using an object and a dot operator, as you do with cout.precision().

Any C++ manipulator, such as setprecision(), that takes an argument requires the inclusion of the iomanip file in your program. Any manipulator, such as endl, that does not take an argument does not require the inclusion of iomanip.

The program in Figure 13-14 produces the output in Figure 13-15. The program uses the setprecision() manipulator in a loop, and increases the value of its argument from 0 through 6. When the precision is set to 0, the output shows four decimal places, which is the minimum that can be shown while still expressing the value. When the precision is set to 1, one decimal place is shown; the value .8888 becomes .9 when set to display a single decimal place. When the setprecision() argument is 0, but smaller than the number of digits in the output value, rounding takes place. When the argument to the setprecision() manipulator is greater than or equal to the number of digits in the value to be output, then the full value is shown.

```
#include<iostream>
#include<iomanip>
using namespace std;
int main()
{
   int x;
   const int TIMES = 7;
   for(x = 0; x < TIMES; ++x)
      cout << " precision " << x << " " <<
      setprecision(x) << 0.8888 << endl;
   return 0;
}
```

Figure 13-14 Program using the setprecision() manipulator

![](img/931ae0131a3043a96531f0f62c6ccd8c_653_0.png)

Figure 13-15 Output of program in Figure 13-14

The setprecision() manipulator doesn't perform any tasks that the cout.precision() member function can't accomplish, but the cout statement that actually outputs the data includes the precision, and the intention is clearer.

## USING THE setw() MANIPULATOR

The setw() manipulator allows you to set the width of a field for output. Use of the setw() manipulator requires inclusion of the <iomanip> file, because setw() requires an argument that represents the width of the output field. The setw() manipulator works like the width() member function you can use with the cout object; the advantage of using setw() is its chaining capability in a cout statement. As with the width() function, output is right-justified in the field; and if the parameter sent to setw() is too small to support the displayed value, then the width is simply ignored. Also like the width() function, you must repeat setw() for each new output, even if you write just one cout statement. For example, the following statement produces two spaces followed by 123 (because 123 is shown in a field of 5), followed immediately by 456. The 456 does not have a width of 5:

```
cout << setw(5) << 123 << 456 << endl;
```

On the other hand, because of the extra shaded call to setw(), the following statement produces two spaces, 123, two more spaces, and 456:

```
cout << setw(5) << 123 << setw(5) << 456 << endl;
```

## USING THE setiosflags() AND resetiosflags() MANIPULATORS

Two additional manipulators, setiosflags() and resetiosflags(), each perform several manipulations, depending on the flags (such as ios::left or ios::showpoint) they receive as arguments. The setiosflags() manipulator turns on bit codes for the attributes named as arguments; the resetiosflags() manipulator turns off those bit codes. As with other manipulators, the advantage of using setiosflags() and resetiosflags() relates to their ability to be placed in a cout statement chain, as opposed to using a cout.setf() member function call prior to actual data output. As with setf(), the bitwise OR operator (|) can be used with setiosflags() or resetiosflags(), as in the following:

```
cout << setw(7) << setiosflags(ios::showpos | ios::left) << 12 << "x" << endl;
```

The preceding code displays 12 with a positive sign left-aligned in a field of size seven. The "X" is displayed to the right of the field with "prove" that field is seven positions wide.

## USING THE oct, hex, AND showbase MANIPULATORS

You can output integral values in octal (base 8) or hexadecimal (base 16) using the oct and hex manipulators. For example, the following displays 1F, which is 31 in base 16:

```
cout << hex << 31 << endl;
```

Including the showbase manipulator in the chain of output displays octal numbers with a leading 0 and hexadecimal numbers with a leading 0x so you do not mistake them for base 10 (decimal) numbers. For example, the following displays 0x1f:

```
cout << showbase << hex << 31 << endl;
```

Many additional manipulators have been created for you. Table 13-3 lists just some of them.

![](img/931ae0131a3043a96531f0f62c6ccd8c_654_0.png)

| Manipulator | Purpose |
| :--- | :--- |
| boolalpha | Insert or extract bool objects as their names (true or false) instead of numeric values |
| dec | Insert or extract values in decimal (base 10) format |
| fixed | Insert floating-point values in fixed format |
| hex | Insert or extract values in hexadecimal (base 16) format |
| noboolalpha | Insert or extract bool objects as their numeric values (1 or 0) |
| noshowpoint | Do not prefix a value with its base |
| noshowpos | Do not insert a plus sign for nonnegative numbers |
| oct | Insert or extract values in octal (base 8) format |
| scientific | Insert floating-point values in scientific format |
| showbase | Prefix value with its base |
| showpoint | Show decimal point in floating-point values |
| showpos | Insert + before nonnegative values |

Table 13-3 Some useful manipulators

## TWO TRUTHS AND A LIE: USING MANIPULATORS

- 1. A manipulator is used to manipulate, or change, the properties of constants and variables that are displayed.
- 2. You use the setprecision() manipulator to specify the number of decimals that will display in numeric output.
- 3. The advantage of using a manipulator such as setw() instead of a function such as width() is its chaining capability in a cout statement.

This false statement is: A manipulator is used to manipulate, or change, the state of the cout object.

## CREATING MANIPULATOR FUNCTIONS

The code to produce output in the desired format using the ostream member functions can become quite tedious to write. For example, if you need to display a variable named amountMoney in currency format with a dollar sign in a field size of 12, you might write the code shown in Figure 13-16. You need several statements before you can output the actual dollar figure you want to be shown.

```
cout << '$';
cout << setprecision(2);
cout << fixed;
cout << width(12);
cout << amountMoney << endl;
```

Figure 13-16 Displaying a variable in currency format

The statements in Figure 13-16 would correctly display the amountMoney variable with a dollar sign and two decimal points, right-aligned in a field of 12 spaces. If you needed to display more money values in the same format, then at least the first statement, cout << '$';, and the last statement, cout << width(12);, would have to be executed again before you could display the next figure. When you use the iostream member functions, not only are many statements needed to obtain the correct format, but nothing in the final cout statement (cout << amountMoney << endl;) indicates the format you are using. If the program is revised (and almost all programs are revised eventually) and new statements are added between the several cout calls, it becomes difficult for someone reading the program code to predict how amountMoney will look on output.

> You can code manipulators for cout as well as cin, but you are less likely to need to do so.

When you create a manipulator function, the desired results become much clearer. Any output manipulator function you create should take as an argument an instance of ostream as a reference. It also should return the same reference. This approach allows manipulators to be chained or stacked with other calls to the cout insertion operator.
