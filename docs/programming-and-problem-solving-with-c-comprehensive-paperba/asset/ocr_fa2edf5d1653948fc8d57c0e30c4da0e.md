| Statements | Contents After Input | Marker Position in the Input Stream |
| :--- | :--- | :--- |
| 1. | | 25 A 16.9\n |
| | `cin >> 1;` | i = 25 | 25[A 16.9\n |
| | `cin >> ch;` | ch = 'A' | 25 A[16.9\n |
| | `cin >> x;` | x = 16.9 | 25 A 16.9[\n |
| 2. | | 25\n |
| | | | A\n |
| | | | 16.9\n |
| | `cin >> 1;` | i = 25 | 25\n |
| | | | A\n |
| | | | 16.9\n |
| | `cin >> ch;` | ch = 'A' | 25\n |
| | | | A\n |
| | | | 16.9\n |
| | `cin >> x;` | x = 16.9 | 25\n |
| | | | A\n |
| | | | 16.9[\n |
| 3. | | 25A16.9\n |
| | `cin >> i;` | i = 25 | 25[A16.9\n |
| | `cin >> ch;` | ch = 'A' | 25A[16.9\n |
| | `cin >> x;` | x = 16.9 | 25A16.9[\n |

# Reading Character Data with the get Function

As we have discussed, the >> operator skips any leading whitespace characters (such as blanks and newline characters) while looking for the next data value in the input stream. Suppose that ch1 and ch2 are char variables and the program executes the following statement

```
cin >> ch1 >> ch2;
```

If the input stream consists of

```
R 1
```

then the extraction operator stores 'R' into ch1, skips the blank, and stores '1' into ch2. (Note that the char value '1' is not the same as the int value 1. The two are stored in completely different ways in a computer's memory. The extraction operator interprets the same data in different ways, depending on the data type of the variable that's being filled.)