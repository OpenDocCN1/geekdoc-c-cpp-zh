
```cpp
#include <iomanip>
using namespace std;

int main()
{
   int x = 12345;

   // display x right justified (default)
   cout << "Default is right justified:" << endl
      << setw( 10 ) << x;

   // use left manipulator to display x left justified
   cout << "\n\nuse std::left to left justify x:\n"
      << left << setw( 10 ) << x;

   // use right manipulator to display x right justified
   cout << "\n\nuse std::right to right justify x:\n"
      << right << setw( 10 ) << x << endl;
} // end main
```

![](img/0310f3cd20c160f0738f75124d000f05_616_0.png)

### Fig. 13.14 | Left and right justification with stream manipulators left and right. (Part 2 of 2).

Stream manipulator internal indicates that a number's sign (or base when using stream manipulator showbase) should be left justified within a field, that the number's magnitude should be right justified and that intervening spaces should be padded with the fill character. Figure 13.15 shows the internal stream manipulator specifying internal spacing (line 10). Note that showpos forces the plus sign to print (line 10). To reset the showpos setting, output the stream manipulator noshowpos.

```cpp
// Fig. 13.15: fig13_15.cpp
// Printing an integer with internal spacing and plus sign.

#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   // display value with internal spacing and plus sign
   cout << internal << showpos << setw( 10 ) << 123 << endl;
   // end main
```

### Fig. 13.15 | Printing an integer with internal spacing and plus sign. (Part 1 of 2).

### Fig. 13.15 | Printing an integer with internal spacing and plus sign. (Part 2 of 2).

## 13.7.3 Padding (fill, setfill)

The fill member function specifies the fill character to be used with justified fields; spaces are used for padding by default. The function returns the prior padding character. The setfill manipulator also sets the padding character. Figure 13.16 demonstrates function fill (line 30) and stream manipulator setfill (lines 34 and 37) to set the fill character.

```cpp
// Fig. 13.16: fig13_16.cpp
// Using member function fill and stream manipulator setfill to change
// the padding character for fields larger than the printed value.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int x = 10000;

   // display x
   cout << x << " \"printed as int right and left justified\\n\""
      << " \"and as hex with internal justification.\\n\""
      << " \"Using the default pad character (space):\" << endl;

   // display x with base
   cout << showbase << setw( 10 ) << x << endl;

   // display x with left justification
   cout << left << setw( 10 ) << x << endl;

   // display x as hex with internal justification
   cout << internal << setw( 10 ) << hex << x << endl << endl;

   cout << " \"Using various padding characters:\" << endl;

   // display x using padded characters (right justification)
   cout << right;

   cout.fill( '*' );
   cout << setw( 10 ) << dec << x << endl;

   // display x using padded characters (left justification)
   cout << left << setw( 10 ) << setfill( '%' ) << x << endl;

   // display x using padded characters (internal justification)
   cout << internal << setw( 10 ) << setfill( '^' ) << hex
      << x << endl;

   // end main
}
```

### Fig. 13.16 | Using member function fill and stream manipulator setfill to change the padding character for fields larger than the printed values. (Part 1 of 2).

10000 printed as int right and left justified
and as hex with internal justification.
Using the default pad character (space):
10000 10000
0x 2710

Using various padding characters:
*****10000
10000%%%%
0x^^^^2710

### Fig. 13.16 | Using member function fill and stream manipulator setfill to change the padding character for fields larger than the printed values. (Part 2 of 2)

## 13.7.4 Integral Stream Base (dec, oct, hex, showbase)

C++ provides stream manipulators dec, hex and oct to specify that integers are to be displayed as decimal, hexadecimal and octal values, respectively. Stream insertions default to decimal if none of these manipulators is used. With stream extraction, integers prefixed with 0 (zero) are treated as octal values, integers prefixed with 0x or 0X are treated as hexadecimal values, and all other integers are treated as decimal values. Once a particular base is specified for a stream, all integers on that stream are processed using that base until a different base is specified or until the program terminates.

Stream manipulator showbase forces the base of an integral value to be output. Decimal numbers are output by default, octal numbers are output with a leading 0, and hexadecimal numbers are output with either a leading 0x or a leading 0X (as we discuss in Section 13.7.6, stream manipulator uppercase determines which option is chosen). Figure 13.17 demonstrates the use of stream manipulator showbase to force an integer to print in decimal, octal and hexadecimal formats. To reset the showbase setting, output the stream manipulator noshowbase.

```cpp
// Fig. 13.17: fig13_17.cpp
// Stream manipulator showbase.
#include <iostream>
using namespace std;

int main()
{
   int x = 100;

   // use showbase to show number base
   cout << showbase
      << "Printing integers preceded by their base:" << endl
      << showbase;

   cout << x << endl; // print decimal value
   cout << oct << x << endl; // print octal value
   cout << hex << x << endl; // print hexadecimal value
} // end main
```

### Fig. 13.17 | Stream manipulator showbase. (Part 1 of 2)

Printing integers preceded by their base:
100
0144
0x64

### Fig. 13.17 | Stream manipulator showbase. (Part 2 of 2).

## 13.7.5 Floating-Point Numbers: Scientific and Fixed Notation (scientific, fixed)

The sticky stream manipulators scientific and fixed control the output format of floating-point numbers. Stream manipulator scientific forces the output of a floating-point number to display in scientific format. Stream manipulator fixed forces a floating-point number to display a specific number of digits (as specified by member function precision or stream manipulator setprecision) to the right of the decimal point. Without using another manipulator, the floating-point number value determines the output format.

Figure 13.18 demonstrates displaying floating-point numbers in fixed and scientific formats using stream manipulators scientific (line 18) and fixed (line 22). The exponent format in scientific notation might differ across different compilers.

```cpp
// Fig. 13.18: fig13_18.cpp
// Floating-point values displayed in system default,
// scientific and fixed formats.
#include <iostream>
using namespace std;

int main()
{
   double x = 0.001234567;
   double y = 1.946e9;

   // display x and y in default format
   cout << "Displayed in default format:" << endl
      << x << '\t' << y << endl;

   // display x and y in scientific format
   cout << "\nDisplayed in scientific format:" << endl
      << scientific << x << '\t' << y << endl;

   // display x and y in fixed format
   cout << "\nDisplayed in fixed format." << endl
      << fixed << x << '\t' << y << endl;
} // end main
```

Displayed in default format:
0.00123457 1.946e+09
Displayed in scientific format:
1.234567e-003 1.946000e+009

### Fig. 13.18 | Floating-point values displayed in default, scientific and fixed formats. (Part 1 of 2).

Displayed in fixed format:
0.001235
1946000000.000000

### Fig. 13.18 | Floating-point values displayed in default, scientific and fixed formats. (Part 2 of 2.)

## 13.7.6 Uppercase/Lowercase Control (uppercase)

Stream manipulator uppercase outputs an uppercase X or E with hexadecimal-integer values or with scientific notation floating-point values, respectively (Fig. 13.19). Using stream manipulator uppercase also causes all letters in a hexadecimal value to be uppercase. By default, the letters for hexadecimal values and the exponents in scientific notation floating-point values appear in lowercase. To reset the uppercase setting, output the stream manipulator nouppercase.

```cpp
1 // Fig. 13.19: fig13_19.cpp
2 // Stream manipulator uppercase.
3 #include <iostream>
4
5 using namespace std;
6
7 int main()
8 {
9 cout << "Printing uppercase letters in scientific" << endl
10 << " notation exponents and hexadecimal values:" << endl;
11
12 // use std::uppercase to display uppercase letters; use hex and
13 // std::showbase to display hexadecimal value and its base
14 cout << hex << showbase << 4.345e10 << endl;
15 // end main
16 } // end main
```

Printing uppercase letters in scientific
notation exponents and hexadecimal values:
4.345E+010
0X75BCD15

### Fig. 13.19 | Stream manipulator uppercase.

## 13.7.7 Specifying Boolean Format (boolalpha)

C++ provides data type bool, whose values may be false or true, as a preferred alternative to the old style of using 0 to indicate false and nonzero to indicate true. A bool variable outputs as 0 or 1 by default. However, we can use stream manipulator boolalpha to set the output stream to display bool values as the strings "true" and "false". Use stream manipulator noboolalpha to set the output stream to display bool values as integers (i.e., the default setting). The program of Fig. 13.20 demonstrates these stream manipulators. Line 11 displays the bool value, which line 8 sets to true, as an integer. Then Line 15 uses manipulator boolalpha to display the bool value as a string. Lines 18–19 then change the bool's value and use manipulator noboolalpha, so line 22 can display the bool value as an integer. Line 26 uses manipulator boolalpha to display the bool value as a string. Both boolalpha and noboolalpha are sticky settings.
