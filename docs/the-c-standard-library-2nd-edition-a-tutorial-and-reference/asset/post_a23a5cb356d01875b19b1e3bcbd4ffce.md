
For example, the following statements write x and y in hexadecimal and z in decimal:

```
int x, y, z;
...
std::cout << std::hex << x << std::endl;
std::cout << " y " << ' ' << std::dec << z << std::endl;
```

An additional flag, showbase, lets you write numbers according to the usual C/C++ convention for indicating numeric bases of literal values (Table 15.22).

| Flag | Meaning |
| :--- | :--- |
| showbase | If set, indicates the numeric base |

### Table 15.22. Flags to Indicate the Numeric Base

If ios::showbase is set, octal numbers are preceded by a 0, and hexadecimal numbers are preceded by 0x or, if ios::uppercase is set, by 0X. For example, the statements

```
std::cout << 127 << ' ' << 255 << std::endl;
std::cout << std::hex << 127 << ' ' << 255 << std::endl;
std::cout.setf(std::ios::showbase);
std::cout << 127 << ' ' << 255 << std::endl;
```

produce this output:

```
127 255
7f ff
0x7f 0xff
0X7F 0XFF
```

Note that ios::showbase can also be manipulated using the manipulators presented in Table 15.23.

| Manipulator | Meaning |
| :--- | :--- |
| showbase | Indicates numeric base (sets the flag ios::showbase) |
| noshowbase | Does not indicate numeric base (clears the flag ios::showbase) |

### Table 15.23. Manipulators to Indicate the Numeric Base

## 15.7.6 Floating-Point Notation

Several flags and members control the output of floating-point values. The flags, presented in Table 15.24, define whether output is written using decimal or scientific notation. These flags are defined in the class ios_base together with the corresponding mask. If ios::fixed is set, floating-point values are printed using decimal notation. If ios::scientific is set, scientific — that is, exponential — notation is used.

| Mask | Flag(s) | Meaning |
| :--- | :--- | :--- |
| floatfield | fixed | Uses decimal notation |
| | scientific | Uses scientific notation |
| | None | Uses the "best" of these two notations (default) |
| | fixed\|scientific | Hexadecimal scientific notation (since C++11) |

### Table 15.24. Flags for Floating-Point Notation

Before C++11, specifying fixed|scientific was not defined. Since C++11, this can be used to define a hexadecimal scientific notation, which also the format specifier %a provides for printf(): a hexadecimal value to the power of 2. For example, 234.5 is written as 0x1.d5p+7 (0x1.d5 times 2^7, which is 1*2^6 + 13*2^4 + 5*2^2 + 5*2^0).

Using the flag showpoint, you can force the stream to write a decimal point and trailing zeros until places according to the current precision are written (Table 15.25).

| Flag | Meaning |
| :--- | :--- |
| showpoint | Always writes a decimal point and fills up with trailing zeros |

### Table 15.25. Flag to Force Decimal Point

To define the precision, the member function precision() is provided (see Table 15.26).

| Member Function | Meaning |
| :--- | :--- |
| precision() | Returns the current precision of floating-point values |
| precision(val) | Sets val as the new precision of floating-point values and returns the old |

### Table 15.26. Member Function for the Precision of Floating-Point Values

If scientific notation is used, precision() defines the number of decimal places in the fractional part. In all cases, the remainder is not cut off but rounded. Calling precision() without arguments returns the current precision. Calling it with an argument sets the precision to that value and returns the previous precision. The default precision is six decimal places.

By default, neither ios::fixed nor ios::scientific is set. In this case, the notation used depends on the value written. All meaningful but, at most, precision() decimal places are written as follows: A leading zero before the decimal point and/or all trailing zeros and potentially even the decimal point are removed. If precision() places are sufficient, decimal notation is used; otherwise, scientific notation is used.

Table 15.27 shows the somewhat complicated dependencies between flags and precision, using two concrete values as an example.

| | precision() | 421.0 | 0.0123456789 |
|---|---|---|---|
| Normal | 2 | 4.2e+02 | 0.012 |
| | 6 | 421 | 0.0123457 |
| With showpoint | 2 | 4.2e+02 | 0.012 |
| | 6 | 421.000 | 0.0123457 |
| fixed | 2 | 421.00 | 0.01 |
| | 6 | 421.000000 | 0.012346 |
| scientific | 2 | 4.21e+02 | 1.23e-02 |
| | 6 | 4.210000e+02 | 1.234568e-02 |
| fixed\|scientific | 2 | 0x1.a5p+8 | 0x1.95p-7 |
| | 6 | 0x1.a50000p+8 | 0x1.948b10p-7 |

### Table 15.27. Example of Floating-Point Formatting

As for integral values, ios::showpos can be used to write a positive sign, and ios::uppercase can be used to dictate whether the scientific notations should use uppercase or lowercase letters.

The flag ios::showpoint, the notation, and the precision can be configured using the manipulators presented in Table 15.28.

| Manipulator | Meaning |
|---|---|
| showpoint | Always writes a decimal point (sets the flag ios::showpoint) |
| noshowpoint | Does not require a decimal point (clears the flag showpoint) |
| setprecision(val) | Sets val as the new value for the precision |
| fixed | Uses decimal notation |
| scientific | Uses scientific notation |
| hexfloat | Uses hexadecimal scientific notation (since C++11) |
| defaultfloat | Uses normal notation (clears the flag floatfield, since C++11) |

### Table 15.28. Manipulators for Floating-Point Values

For example, the statement

```
std::cout << std::scientific << std::showpoint
<< std::setprecision(8)
<< 0.123456789 << std::endl;
```

produces this output:

1.23456789e-01

Note that setprecision() is a manipulator with an argument, so you must include the header file <iomanip> to use it.

## 15.7.7 General Formatting Definitions

Two more format flags complete the list of formatting flags: skipws and unitbuf (Table 15.29).

| Flag | Meaning |
| :--- | :--- |
| skipws | Skips leading whitespaces automatically when reading a value with operator >> |
| unitbuf | Flushes the output buffer after each write operation |

By default, ios::skipws is set, which means that leading whitespaces are skipped by operator >>. Often, it is useful to have this flag set. For example, with it set, reading the separating spaces between numbers explicitly is not necessary. However, this implies that reading space characters using operator >> is not possible because leading whitespaces are always skipped.

With ios::unitbuf, the buffering of the output is controlled. When it is set, output is unbuffered, which means that the output buffer is flushed after each write operation. By default, this flag is not set for most streams. However, for the streams cerr and wcerr, this flag is set initially.

Both flags can be manipulated using the manipulators presented in Table 15.30.

| Manipulator | Meaning |
| :--- | :--- |
| skipws | Skips leading whitespaces with operator >> (sets the flag ios::skipws) |
| noskipws | Does not skip leading whitespaces with operator >> (clears the flag ios::skipws) |
| unitbuf | Flushes the output buffer after each write operation (sets the flag ios::unitbuf) |
| nounitbuf | Does not flush the output buffer after each write operation (clears the flag ios::unitbuf) |

## 15.8 Internationalization

You can adapt I/O formats to national conventions. To do so, the class ios_base defines the member functions presented in Table 15.31.

| Member Function | Meaning |
|---|---|
| imbue(loc) | Sets the locale object |
| getloc() | Returns the current locale object |

### Table 15.31. Member Functions for Internationalization

Each stream uses an associated locale object. The initial default locale object is a copy of the global locale object at the construction time of the stream. The locale defines, for example, details about numeric formatting, such as the character used as the decimal point or the strings used for the textual representation of Boolean values.

In contrast to the C localization facilities, you can configure each stream individually with a specific locale object. This capability can be used, for example, to read floating-point values according to American format and to write them using German format (in German, a comma is used as the “decimal point”). Section 16.2.1, page 860, presents an example and discusses the details.

Several characters, mainly special characters, are often needed in the character set of the stream. For this reason, some conversion functions are provided by streams (Table 15.32).

| Member Function | Meaning |
|---|---|
| widen(c) | Converts the char character c to a character of the stream’s character set |
| narrow(c, def) | Converts character c from the stream’s character set to a char; if there is no such char, def is returned |

### Table 15.32. Stream Functions for the Internationalization of Characters

For example, to get the newline character from the character set of the stream strm, you can use a statement like

```
strm.widen('\n')
```

For additional details on locales and on internationalization in general, see Chapter 16.
