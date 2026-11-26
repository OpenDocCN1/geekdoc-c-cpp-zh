# Using std::cout for Writing Formatted Data to the Console

std::cout, which you use for writing to the standard output stream, is possibly the most used stream in this book thus far. It's time to revisit cout and use some manipulators to change the way you align and display data.

# Changing the Display Number Format by Using std::cout

It is possible to ask cout to display an integer in hexadecimal notation or in octal notation. Listing 27.1 demonstrates the use of cout to display an input number in various formats.

# Input

# Listing 27.1 Displaying an Integer in Decimal, Octal, and Hexadecimal Formats by Using cout and the <iomanip> Flag

```
0: #include <iostream>
1: #include <iomanip>
2: using namespace std;
3:
4: int main()
5: {
6:   cout << "Enter an integer: ";
7:   int input = 0;
8:   cin >> input;
9:
10: cout << "Integer in octal: " << oct << input << endl;
11: cout << "Integer in hexadecimal: " << hex << input << endl;
12:
13: cout << "Integer in hex using base notation: ";
14: cout<<setiosflags(ios_base::hex|ios_base::showbase|ios_base::upper
15: cout << input << endl;
16:
17: cout << "Integer after resetting I/O flags: ";
18: cout<<resetiosflags(ios_base::hex|ios_base::showbase|ios_base::upp
19: cout << input << endl;
20:
21: return 0;
22: }
```

# Output

Enter an integer: 253