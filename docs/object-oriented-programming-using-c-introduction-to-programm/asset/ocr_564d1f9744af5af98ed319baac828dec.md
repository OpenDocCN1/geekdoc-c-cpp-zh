```
C:\Windows\system32\cmd.exe
Enter ID number 312
Enter 1 or 0 for yes or no to each of the following questions.
Is Employee full time? 0
Medical insurance? 0
Dental insurance? 1
Life insurance? 1
Union? 0
Vacation days? 1
Retirement plan? 0
Charitable contribution? 0
Enter ID number 425
Enter 1 or 0 for yes or no to each of the following questions.
Is Employee full time? 1
Medical insurance? 1
Dental insurance? 1
Life insurance? 1
Union? 1
Vacation days? 1
Retirement plan? 1
Charitable contribution? 1
Enter 10 number 581
Enter 1 or 0 for yes or no to each of the following questions.
Is Employee full time? 0
Medical insurance? 0
Dental insurance? 1
Life insurance? 1
Union? 0
Savings bond? 0
Retirement plan? 0
Charitable contribution? 0
Employee contribution
ID #312 00101100 44
ID #425 11111111 255
ID #581 00001110 12
Press any key to continue .
```

Figure 14-10 Typical execution of the program in Figure 14-9

# TWO TRUTHS AND A LIE: CONVERTING A GROUP OF BIT FIELDS TO AN INTEGER VALUE

+   1. When you store 0s and 1s in the bit fields for an object, you can think of them as individual fields or as a single unit.
+   2. The decimal value of an unsigned integer in which two bits are turned on is 2.
+   3. Using the decimal value of a bit combination to make a comparison is often easier to write, although more cryptic, than testing the individual bits.

The false statement is #2. The decimal value of an unsigned integer in which two bits are turned on or off can vary depending on the positions of the bits. For example, the binary value 00001001 has a value of 9 and the value 00000110 has a value of 6.