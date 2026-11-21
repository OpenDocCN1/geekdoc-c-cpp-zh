Displayed in fixed format:
0.001235
1946000000.000000

Fig. 13.18 | Floating-point values displayed in default, scientific and fixed formats. (Part 2 of 2.)

# 13.7.6 Uppercase/Lowercase Control (uppercase)

Stream manipulator uppercase outputs an uppercase X or E with hexadecimal-integer values or with scientific notation floating-point values, respectively (Fig. 13.19). Using stream manipulator uppercase also causes all letters in a hexadecimal value to be uppercase. By default, the letters for hexadecimal values and the exponents in scientific notation floating-point values appear in lowercase. To rest the uppercase setting, output the stream manipulator nouppercase.

```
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
14 cout << hex << showbase << 4.345e10 << endl
15 // end main
16 } // end main
```

Printing uppercase letters in scientific
notation exponents and hexadecimal values:
4.345E+010
0X75BCD15

Fig. 13.19 | Stream manipulator uppercase.

# 13.7.7 Specifying Boolean Format (boolalpha)

C++ provides data type bool, whose values may be false or true, as a preferred alternative to the old style of using 0 to indicate false and nonzero to indicate true. A bool variable outputs as 0 or 1 by default. However, we can use stream manipulator boolalpha to set the output stream to display bool values as the strings "true" and "false". Use stream manipulator noboolalpha to set the output stream to display bool values as integers (i.e., the default setting). The program of Fig. 13.20 demonstrates these stream manipulators. Line 11 displays the bool value, which line 8 sets to true, as an integer. Then Line 15 uses manipulator boolalpha to display the bool value as a string. Lines 18–19 then change the bool's value and use manipulator noboolalpha, so line 22 can display the bool value as an integer. Line 26 uses manipulator boolalpha to display the bool value as a string. Both boolalpha and noboolalpha are sticky settings.