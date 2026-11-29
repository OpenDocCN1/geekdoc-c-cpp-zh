At this point, we could easily expand the code to handle six-digit numbers or numbers with fewer digits. The pattern is clear: If the next character is another digit, multiply the running total by 10 before adding the integer digit value of the character. With this understanding, we can write a loop to handle a number of any length:

```
cout << "Enter a number with as many digits as you like: ";
char digitChar = cin.get();
int number = (digitChar - '0');
digitChar = cin.get();
while (digitChar != '0') {
    number = number * 10 + (digitChar - '0');
    digitChar = cin.get();
}
cout << "Number entered: " << number << "\n";
```

Here, we read the first character ①, and determine its digit value ② Then we read the second character ③ and reach the loop, where we check to see whether the most recently read character is an end-of-line ④. If not, we multiply the running total in the loop by 10, and add the current character's digit value ⑤ before reading the next character ⑥. Once we reach the end-of-line, the running total variable number contains the integer value for us to output ⑦.

That handles the conversion of one series of characters to its integer equivalent. In the final program, we'll be reading a series of numbers, separated by commas. Each number will have to be separately read and processed. As always, it's best to start by thinking about a simple situation that demonstrates the issue. Let's consider the input 101,22[EOL], where [EOL] is explicitly marking the end-of-line for clarity. It would be enough to modify the test condition of the loop to check for either the end-of-line character or a comma. Then we would need to place all the code that processes one number inside a larger loop that continues until all the numbers have been read. So the inner loop should stop for [EOL] or a comma, but the outer loop should stop only for [EOL]:

```
char digitChar;
do {
    digitChar = cin.get();
    int number = (digitChar - '0');
    digitChar = cin.get();
    while ((digitChar != '0') && (digitChar != ',')) {
        number = number * 10 + (digitChar - '0');
        digitChar = cin.get();
    }
    cout << "Number entered: " << number << "\n";
} while (digitChar != '0');
```

This is another great example of the importance of small steps. Although this is a short program, the wheels-within-wheels nature of the double loop would have made for tricky code if we had tried to write this from scratch. It's