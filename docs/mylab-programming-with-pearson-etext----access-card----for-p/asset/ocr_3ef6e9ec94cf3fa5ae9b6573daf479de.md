```
```cpp
cout << "Enter the number of candy bars in a package\n";
cout << "and the weight in ounces of one candy bar.\n";
cout << "Then press return.\n";
cin >> number_of_bars;
cin >> one_weight;
```
```

You can list more than one variable in a single cin statement. So the preceding lines could be rewritten to the following:

```
```cpp
cout << "Enter the number of candy bars in a package\n";
cout << "and the weight in ounces of one candy bar.\n";
cout << "Then press return.\n";
cin >> number_of_bars >> one_weight;
```
```

If you prefer, the cin statement can be written on two lines as follows:

```
```cpp
cin >> number_of_bars
>> one_weight;
```
```

Notice that, as with the cout statement, there is just one semicolon for each occurrence of cin.

When program reaches a cin statement, it waits for input to be entered from the keyboard. It sets the first variable equal to the first value typed at the keyboard, the second variable equal to the second value typed, and so forth. However, the program does not read the input until the user presses the Return key. This allows the user to backspace and correct mistakes when entering a line of input.

Numbers in the input must be separated by one or more spaces or by a line break. If, for instance, you want to enter the two numbers 12 and 5 and instead you enter the numbers without any space between them, then the computer will think you have entered the single number 125. When you use cin statements, the computer will skip over any number of blanks or line breaks until it finds the next input value. Thus, it does not matter whether input numbers are separated by one space or several spaces or even a line break.

# cin Statements

A cin statement sets variables equal to values typed in at the keyboard.

# SYNTAX

```
```cpp
cin >> Variable_1 >> Variable_2 >> ... ;
```
```

# EXAMPLE

```
```cpp
cin >> number >> size;
cin >> time_to_go
>> points_needed;
```
```