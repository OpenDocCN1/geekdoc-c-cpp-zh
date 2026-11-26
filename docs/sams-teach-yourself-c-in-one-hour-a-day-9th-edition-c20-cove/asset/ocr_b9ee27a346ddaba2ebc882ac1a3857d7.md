```
20:     cout << "Bitwise OR, | with 00001111" << endl;
21:     bitset<8> bitwiseOR = (0x0F | inputNum);
22:
23:     cout << "00001111 | " << inputBits << " = " << bitwiseOR << endl;
24:
25:     cout << "Bitwise XOR, ^ with 00001111" << endl;
26:     bitset<8> bitwiseXOR = (0x0F ^ inputNum);
27:     cout << "00001111 ^ " << inputBits << " = " << bitwiseXOR << endl;
28:
29:     return 0;
30: }
```

# Output

Enter a number (0 - 255): 181
181 in binary is 10110101
Bitwise NOT ~
~10110101 = 01001010
Bitwise AND, & with 00001111
00001111 & 10110101 = 00000101
Bitwise OR, | with 00001111
00001111 | 10110101 = 10111111
Bitwise XOR, ^ with 00001111
00001111 ^ 10110101 = 10111010

# Analysis

This program uses `bitset` — a type you have not seen yet—to make displaying binary data easier. The role of `std::bitset` here is purely to help with displaying and nothing more. In Lines 10, 13, 18, and 22, you actually assign an integer to a `bitset` object, which is used to display that same integer data in binary mode. The operations are done on integers. For now, focus on the output, which shows the original integer 181 fed by the user in binary and then proceeds to demonstrate the effects of the bitwise operators `~`, `&`, `|`, and `^` on the integer. You see that the bitwise NOT used in Line 13 toggles the individual bits. The program also demonstrates how the operators `&`, `|`, and `^` work, performing the operations using each bit in the two operands to create the result. Correlate this result with the truth tables introduced earlier, and the workings should become clearer to you.

# Note

> If you want to learn more about manipulating bit flags in C++, take a look at Lesson 25, “Working with Bit Flags Using STL.” It introduces `std::bitset` in greater detail.