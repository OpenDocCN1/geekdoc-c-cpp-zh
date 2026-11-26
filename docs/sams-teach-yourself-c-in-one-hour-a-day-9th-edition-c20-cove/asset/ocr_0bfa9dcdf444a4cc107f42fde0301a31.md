```
Integer in octal: 375
Integer in hexadecimal: fd
Integer in hex using base notation: 0XFD
Integer after resetting I/O flags: 253
```

# Analysis

This example uses the manipulators presented in Table 27.2 to change the way cout displays the same integer object input that is supplied by the user. Note how the manipulators oct and hex are used in Lines 10 and 11. In Line 14, you tell setiosflags() to display the numbers in hex, using uppercase letters, resulting in cout displaying the integer input 253 as 0XFD. The effect of resetiosflags() used in Line 18 is demonstrated by the integer being displayed by cout using decimal notation again.

Another way to change the radix used in displaying integer to decimal would be the following:

```
cout << dec << input << endl; // displays in decimal
```

It is also possible to format the manner in which cout displays numbers such as pi: You can specify the precision by using fixed-point notation to indicate the number of places after the decimal to show, or you can display a number using scientific notation. This and more is demonstrated by Listing 27.2.

# Input

# Listing 27.2 Using cout to Display Pi and a Circle’s Area Using Fixed-Point and Scientific Notations

```
0: #include <iostream>
1: #include <iomanip>
2: using namespace std;
3:
4: int main()
5: {
6:   const double Pi = (double)22.0 / 7;
7:   cout << "Pi = " << Pi << endl;
8:
9:   cout << endl << "Setting precision to 7: " << endl;
10:  cout << setprecision(7);
11:  cout << "Pi = " << Pi << endl;
12:  cout << fixed << "Fixed Pi = " << Pi << endl;
13:  cout << scientific << "Scientific Pi = " << Pi << endl;
14:
15:  cout << endl << "Setting precision to 10: " << endl;
16:  cout << setprecision(10);
17:  cout << "Pi = " << Pi << endl;
18:  cout << fixed << "Fixed Pi = " << Pi << endl;
```