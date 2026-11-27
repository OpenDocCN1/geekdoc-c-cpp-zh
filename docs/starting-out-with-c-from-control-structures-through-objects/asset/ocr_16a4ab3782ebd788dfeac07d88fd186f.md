```
// Get a character from the user.
cout << "Enter a digit or a letter: ";
ch = cin.get();

// Determine what the user entered.
if (ch >= '0' && ch <= '9')
   cout << "You entered a digit.\n";
else if (ch >= 'A' && ch <= 'Z')
   cout << "You entered an uppercase letter.\n";
else if (ch >= 'a' && ch <= 'z')
   cout << "You entered a lowercase letter.\n";
else
   cout << "That is not a digit or a letter.\n";

return 0;
}
```

Program Output with Example Input Shown in Bold
Enter a digit or a letter: **t [Enter]**
You entered a lowercase letter.

Program Output with Example Input Shown in Bold
Enter a digit or a letter: **v [Enter]**
You entered an uppercase letter.

Program Output with Example Input Shown in Bold
Enter a digit or a letter: **5 [Enter]**
You entered a digit.

Program Output with Example Input Shown in Bold
Enter a digit or a letter: **& [Enter]**
That is not a digit or a letter.

# Comparing string Objects

string objects can also be compared with relational operators. As with individual characters, when two string objects are compared, it is actually the ASCII value of the characters making up the strings that are being compared. For example, assume the following definitions exist in a program:

```
string str1 = "ABC";
string str2 = "XYZ";
```

The string object str1 is considered less than the string object str2 because the characters "ABC" alphabetically precede (have lower ASCII values than) the characters "XYZ". So, the following if statement will cause the message "str1 is less than str2." to be displayed on the screen.

```
if (str1 < str2)
   cout << "str1 is less than str2.";
```