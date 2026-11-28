# C++ Quick Reference

| Data Type | Description |
|---|---|
| char | Character |
| int | Integer |
| short int | Short integer |
| short | Same as short int |
| unsigned int | Unsigned integer |
| unsigned | Same as unsigned int |
| long int | Long integer |
| long | Same as long int |
| float | Single precision floating point |
| double | double precision floating point |

| Name | Description |
|---|---|
| pow | Raises a number to a power |
| sqrt | Returns square root of a number |
| rand | Generates a pseudo-random number |
| srand | Sets seed value for random numbers |
| toupper | Returns a character's uppercase equivalent |
| tolower | Returns a character's lowercase equivalent |

**Forms of the if Statement**
Simple if
Form: if (expression) statement;
Example: if (x < y) x++;
if/else
Form: if (expression) statement1; else statement2;
Example: if (x < y) cout << x; else cout << y;
if/else if
Form: if (expression1) statement1; else if (expression2) statement2; else statement3;
Example: if (letter == 'A') cout << "apple"; else if (letter == 'B') cout << "banana"; else cout << "orange";
To conditionally execute more than one statement, enclose them in braces:
Form: if (expression) { statement1; ... statementn; }
Example: if (x < y) { cout << x; x++; }

**The while Loop**
Form: while (expression) { statement; statement; }
Example: while (x < 100) { cout << x << endl; x++; }
**The do-while Loop**
Form: do { statement; statement; } while (expression);
Example: do { cout << x << endl; x++; } while (x < 100);
**The for Loop**
Form: for (initialization; test; update) { statement; statement; }
Example: for (int count = 0; count < 10; count++) { cout << "The value of count is "; cout << count << endl; }

| Name | Description |
|---|---|
| endl | advances output to the beginning of the next line. |
| fixed | outputs values in fixed point notation |
| left | left justifies subsequent outputs |
| right | right justifies subsequent outputs |
| setprecision | sets the number of significant digits |
| setw | sets field width of the next output |
| showpoint | forces decimal point & trailing zeros to display |

**Reading Keyboard Input**
cin requires the iostream header file
getline requires the string header file
| Name | Description |
|---|---|
| cin >> | Reads in a numeric value, a character, or a string with no whitespace |
Example: cin >> length >> width;
| getline | Reads in an entire line of input |
Example: getline(cin, address);
| cin.get | Reads in a single character |
Example: nextChar = cin.get();
| cin.ignore | Ignores (i.e skips) the next character in the input buffer |
Example: cin.ignore();
| cin.ignore(n, c) | Ignores (i.e skips) n characters or until the character c is encountered |
Example: cin.ignore(10, '\n');