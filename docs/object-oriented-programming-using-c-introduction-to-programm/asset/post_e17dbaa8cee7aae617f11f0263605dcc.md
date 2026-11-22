
## USING OSTREAM MEMBER FUNCTIONS

> Using stream member functions is just one method of formatting C++ output. See Appendix D for other useful formatting methods.

The concepts you have learned while studying the cin object apply to the cout object as well. It is a member of a class (the ostream class), which supports member functions and overloaded operators just like the istream class—or any other class, for that matter. (You already know how to use one overloaded ostream class function—the operator<<() function.) Besides member functions, and just like other objects, the cout object also has data members, or states.

## USING FORMAT FLAGS WITH setf() AND unsetf()

Many of the states of the cout object are contained in a single long integer field, in which each bit represents some condition of the object. For example, the bit that represents “show positive sign” might be turned on. If so, any positive value subsequently sent through the output stream will be preceded by a plus sign (+) when that value is shown.

> C++ actually instantiates three ostream objects. Besides cout, which is associated with the standard output device (usually a monitor), C++ includes cerr and clog, which are used for error conditions.

The arguments that determine the state of the cout object are called format flags or state flags. All format flags begin with ios::. As you know from your work with classes, :: is the scope resolution operator, and its use indicates that format flags are members of the ios base class. Some commonly used format flags are:

- ios::left—left-justifies output within the field size, which may be set by the width() function (described in a following section)
- ios::right—right-justifies output within the field size
- ios::dec—formats numbers in decimal (base 10)
- ios::showpos—inserts a + before positive numbers
- ios::showpoint—displays the decimal point and six significant digits for all floating-point numbers, including those for which the decimal part is 0

One member function of the ios class, the setf() function, takes arguments that set the bits of cout; that is, the arguments turn the bits in the format flag on. Like any member function, setf() is called by using an object’s name, followed by a dot, followed by the function name. For example, the statement cout.setf(ios::showpos); turns on the bit that forces the display of the plus sign with positive numbers. Subsequent output will show the + with positive values. Another member, the unsetf() function, can be used to deselect the bit. For example, you can call cout.unsetf(ios::showpos);.

> You probably will prefer using manipulators rather than using ostream member functions as described here. However, it’s important that you understand how ostream member functions work so you can write your own manipulators. (Manipulators are discussed later in this chapter.)

Using the setf() function, you can also combine format flags using the bitwise OR operator (|). The following statements, when placed together, produce output that is signed, in base 10 format, and with six significant digits—the output appears as +4.00000.

```
cout.setf(ios::showpos | ios::dec | ios::showpoint);
cout << 4.0;
```

## USING THE width() FUNCTION

You can change the output field width with the iostream member width() function. This function defines the size of the output field in which the next output will be displayed. By default, the argument will be right-aligned in this field. Of course, you can use the ios::left format flag to change the default alignment. For example, the following pair of statements produces three blanks followed by 13, for a total output of five characters.

```
cout.width(5);
cout << 13;
```

The width() function applies only to the first subsequent field to be output. As a result, you must call it each time you want a width specification to take effect. For example, the program in Figure 13-12 produces the output shown in Figure 13-13. The width is set to 10 before an output loop begins, then the constant value 22 displays in a loop. The width setting applies only to the first instance of 22; the remaining 22s are not assigned a field width. In the second loop in the program in Figure 13-12, the width() function appears within the loop, so it is called again each time before 33 is displayed, and the 33 is right-aligned in a 10-space field each time it appears.

![](img/931ae0131a3043a96531f0f62c6ccd8c_649_0.png)

Figure 13-12 Program that demonstrates the width() function

![](img/931ae0131a3043a96531f0f62c6ccd8c_650_0.png)

Figure 13-13 Output of program in Figure 13-12

The width() function is particularly useful when displaying numbers. You almost always want to view numeric values right-aligned.

When you display a number left-aligned in a field, it is difficult to tell whether the width function is working correctly unless you produce output after the value. For example, the following produces 78, three spaces (completing field width of 5), and an X. Without the X, you would not realize the output field was so wide.

```
cout.setf(ios::left);
cout.width(5);
cout << 78 << "X" << endl;
cout << 78 << "X" << endl;
```

If the value you provide for the width() function is not large enough to include all of the displayed value, then the width designation is disregarded. For example, the following statements display 5555 on the screen, not 55 as you might expect; the width designation is simply ignored.

```
cout.width(2);
cout << 5555;
```

The creators of C++ assumed that seeing an accurate value is more important than having the value properly aligned.

## USING THE precision() FUNCTION

You can use the precision() function to control the number of significant digits you see in the output. For example, the constant 12.98765 contains seven digits. To display just four digits, giving the rounded output as 12.99, you can use the following statements:

```
cout.precision(4);
cout << 12.98765;
```

Unlike the width() function, which must be called again prior to subsequent output, the precision() function applies to all subsequent output fields until the precision is reset by another call to it.

The precision function controls the number of significant digits displayed. It uses the number of decimal places you will see in digit positions when the next section you learn about manipulators.

## OTHER ostream MEMBER FUNCTIONS

Most compilers support other ostream member functions with names such as put() and flush() and, like the iostream class, eof(), bad(), and good(). Table 13-2 provides a summary of the ostream functions you learned about in this section.

| ostream Function | Prototype | Purpose |
|---|---|---|
| operator<<() | ostream& operator<<(int); ostream& operator<<(double); ostream& operator<<(float); ...and so on | Inserts formatted data of different types. |
| precision() | int precision(int); | Sets precision. |
| setf() | fmtflags setf(fmtflags); | Takes arguments that set the bits of cout. |
| unsetf() | fmtflags unsetf(fmtflags); | Takes arguments that unset the bits of cout. |
| width() | int width(int); | Sets field width. |

Table 13-2 Some useful ostream functions

## TWO TRUTHS AND A LIE: USING ostream MEMBER FUNCTIONS

- Many of the states of the `cout` object are contained in a single long integer field, in which each bit represents some condition of the object, for example left or right justified.
- The following statement displays three spaces followed by 88, then three more spaces followed by 98: `cout << width(5) << 88 << 99;`
- The following statements display 45670: `cout.precision(4);` `cout << 45.67000;` `cout << 45.67000;`

*The first statement is false; it outputs three spaces and 88, then no spaces and 99.*

## USING MANIPULATORS

You can use the `precision()` function to control the number of digits displayed in output, but more frequently, you do not just want to control the number of digits, but you want to control the number of decimal places. If you want to control the number of positions shown to the right of the decimal point, you must use a manipulator. A manipulator (or a manipulator function) is used to manipulate, or change, the state of the `cout` object. When you use a standard function with `cout`, you use the dot operator and parentheses. When you use a manipulator, you use the insertion operator with the `cout` object.

The **fixed manipulator** allows you to output a specified number of decimal places. When you combine `cout << fixed;` with a call to the `precision()` function, the value used as
