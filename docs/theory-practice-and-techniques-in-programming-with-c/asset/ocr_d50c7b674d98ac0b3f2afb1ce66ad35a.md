The operand on the left is the input stream; the operand on the right is the variable that will store the value read from the stream. The previous value of the variable is overwritten by the next integer read from the stream.

The default setting for an input stream is to skip characters that appear as blank space, such as the space, tab, and newline characters. When reading the next value, the insertion operator will skip over any leading blank space and start reading from the first non-blank character. When extracting a string from an input stream, a sequence of non-blank characters is read, stopping at the first blank. To illustrate how blank space is handled, consider the text file with the following contents:

| data.txt | |
|---|---|
| 3 | 45 |
| some text | |

The code below attempts to extract two integers, a string, and character from this file:

```
```
int num1, num2;
string str;
char ch;
infile >> num1 >> num2 >> str >> ch;
```
```

After executing this code, num1 would hold the value 3, num2 the value 45, str would be “some”, and ch would be ‘t’.

The extraction operator will fail if there is no input remaining or if the next input is not compatible with the type you are attempting to extract. The stream method fail can be used to test whether an extraction operation was successful.

```
```
if (infile.fail()) ...
```
```

If you were attempting to read and sum integers from a file until you reached the end, you could use a loop such as this one:

```
```
int total, num;

total = 0;
while (true) {
    infile >> num;
    if (infile.fail()) break;
    total += num;
}
```
```

For a program to be robust, it typically must take care to handle malformed input. This is especially important when reading from cin, where the human user is prone to typing errors at the console. To avoid cluttering the code with