| Statements | Contents After Input | Marker Position in the Input Stream |
| :--- | :--- | :--- |
| 2. | | |
| `cin >> ch;` | `ch = 'A'` | `A 22, 16, 19\n` |
| `cin.ignore(100, ', ');` | | `A 22, 16, 19\n` |
| `cin >> i;` | `i = 16` | `A 22, 16, 19\n` |
| 3. | | |
| `cin.ignore(2, '\n');` | | `ABCDEF\n` |
| `cin >> ch;` | `ch = 'C'` | `ABCDEF\n` |

Example 1 shows the most common use of the `ignore` function, which is to skip the rest of the data on the current input line. Example 2 demonstrates the use of a character other than `\n` as the second argument. We skip over all input characters until a comma has been found, and then read the next input number into `i`. In both Example 1 and Example 2, we are focusing on the second argument to the `ignore` function, and we arbitrarily choose any large number, such as 100, for the first argument. In Example 3, we change our focus and concentrate on the first argument. Our intention is to skip the next two input characters on the current line.

# Reading String Data

To input a character string into a `string` variable, we have two options. First, we can use the extraction operator (`>>`). When reading input characters into a `string` variable, the `>>` operator skips any leading whitespace characters such as blanks and newlines. It then reads successive characters into the variable, stopping at the first `trailing` whitespace character (which is not consumed, but remains as the first character waiting in the input stream). For example, assume we have the following code:

```
string firstName;
string lastName;
cin >> firstName >> lastName;
```

If the input stream initially looks like this (where [ ] denotes a blank):
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]
then our input statement stores the four characters `Mary` into `firstName`, stores the five characters `Smith` into `lastName`, and leaves the input stream as
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]

Although the `>>` operator is widely used for string input purposes, it has a potential drawback: It cannot be used to input a string that has blanks within it. (Remember that it stops reading as soon as it encounters a whitespace character.) This fact leads us to the second option for performing string input: the `getline` function. A call to this function looks like this:

```
getline(cin, myString);
```

This function call, which does not use dot notation, requires two arguments: an input stream variable (here, `cin`) and a `string` variable. The `getline` function does not skip leading whitespace characters and continues until it reaches the newline character `\n`. That