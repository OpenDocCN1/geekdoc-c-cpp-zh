been in fourDigitNumber? Suppose the original input was 1234. After reading the first three digits, the value in threeDigitNumber would be 123; the value that would have been in fourDigitNumber is 1230. In general, since the multipliers for fourDigitNumber are 10 times those of threeDigitNumber, the former would always be 10 times the latter. Thus, only one integer variable is needed because the other variable can just be multiplied by 10 if necessary:

```
```cpp
cout << "Enter a three-digit or four-digit number: ";
char digitChar = cin.get();
int number = (digitChar - '0') * 100;
digitChar = cin.get();
number += (digitChar - '0') * 10;
digitChar = cin.get();
number += (digitChar - '0');
digitChar = cin.get();
if (digitChar == 10) {
    cout << "Numbered entered: " << number << "\n";
} else {
    number = number * 10 + (digitChar - '0');
    cout << "Numbered entered: " << number << "\n";
}
```
```

Now we have an exploitable pattern. Consider expanding this code to handle five-digit numbers. After computing the right value for the first four digits, we would repeat the same process we followed for reading the fourth character instead of displaying the result immediately: Read a fifth character, check to see whether it's an end-of-line, display the previously computed number if it is—otherwise, multiply by 10, and add the digit value of the current character:

```
```cpp
cout << "Enter a number with three, four, or five digits: ";
char digitChar = cin.get();
int number = (digitChar - '0') * 100;
digitChar = cin.get();
number += (digitChar - '0') * 10;
digitChar = cin.get();
number += (digitChar - '0');
digitChar = cin.get();
if (digitChar == 10) {
    cout << "Numbered entered: " << number << "\n";
} else {
    number = number * 10 + (digitChar - '0');
    if (digitChar == 10) {
        cout << "Numbered entered: " << number << "\n";
    } else {
        number = number * 10 + (digitChar - '0');
        cout << "Numbered entered: " << number << "\n";
    }
}
```
```