```
Program 4-19 (continued)

20         cout << "You entered a lowercase letter.\n";
21         else
22         cout << "That is not a digit or a letter.\n";
23
24         return 0;
25     }
```

Program Output with Example Input Shown in Bold
Enter a digit or a letter: [tEnter]
You entered a lowercase letter.

Program Output with Different Example Input Shown in Bold
Enter a digit or a letter: [VEnter]
You entered an uppercase letter.

Program Output with Different Example Input Shown in Bold
Enter a digit or a letter: [5Enter]
You entered a digit.

Program Output with Different Example Input Shown in Bold
Enter a digit or a letter: [kEnter]
That is not a digit or a letter.

# Comparing string Objects

string objects can also be compared with relational operators. As with individual characters, when two string objects are compared, it is actually the ASCII value of the characters making up the strings that are being compared. For example, assume the following definitions exist in a program:

```
string str1 = "ABC";
string str2 = "XYZ";
```

The string object str1 is considered less than the string object str2 because the characters "ABC" alphabetically precede (have lower ASCII values than) the characters "XYZ". So the following if statement will cause the message "str1 is less than str2." to be displayed on the screen.

```
if (str1 < str2)
    cout << "str1 is less than str2.";
```

One by one, each character in the first operand is compared with the character in the corresponding position in the second operand. If all the characters in both string objects match, the two strings are equal. Other relationships can be determined if two characters in corresponding positions do not match. The first operand is less than the second operand if the first mismatched character in the first operand is less than its counterpart in the second operand. Likewise, the first operand is greater than the second operand if the first mismatched character in the first operand is greater than its counterpart in the second operand.