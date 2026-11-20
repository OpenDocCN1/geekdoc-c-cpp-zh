The next three lines are:

```
<< "\t" << capital        // Output capital as a character
<< hex << setw(10) << static_cast<int>(capital)  // and as hexadecimal
<< dec << setw(10) << static_cast<int>(capital)  // and as decimal
```

After outputting a tab character on each iteration, the value of capital is displayed three times: as a character, as a hexadecimal value, and as a decimal value.

Inserting the hex manipulator into the cout stream causes subsequent integer data values to be displayed as hexadecimal values, rather than the default decimal representation, so the second output of capital is as a hexadecimal representation of the character code.

You then insert the dec manipulator into the stream to cause succeeding values to be output as decimals once more. By default, a variable of type char is interpreted by the stream as a character, not a numerical value. You get the char variable capital to output as a numerical value by casting its value to type int, using the static_cast<> () operator that you saw in the previous chapter.

The value of small is output in a similar way by the next three lines of the output statement:

```
<< " " << small        // Output small as a character
<< hex << setw(10) << static_cast<int>(small)  // and as hexadecimal
<< dec << setw(10) << static_cast<int>(small);  // and as decimal
```

As a result, the program generates the following output:

| A | 41 | 65 | a | 61 | 97 |
|---|---|---|---|---|---|
| B | 42 | 66 | b | 62 | 98 |
| C | 43 | 67 | c | 63 | 99 |
| D | 44 | 68 | d | 64 | 100 |
| E | 45 | 69 | e | 65 | 101 |
| F | 46 | 70 | f | 66 | 102 |
| G | 47 | 71 | g | 67 | 103 |
| H | 48 | 72 | h | 68 | 104 |
| I | 49 | 73 | i | 69 | 105 |
| J | 4a | 74 | j | 6a | 106 |
| K | 4b | 75 | k | 6b | 107 |
| L | 4c | 76 | l | 6c | 108 |
| M | 4d | 77 | m | 6d | 109 |
| N | 4e | 78 | n | 6e | 110 |
| O | 4f | 79 | o | 6f | 111 |
| P | 50 | 80 | p | 70 | 112 |
| Q | 51 | 81 | q | 71 | 113 |
| R | 52 | 82 | r | 72 | 114 |
| S | 53 | 83 | s | 73 | 115 |
| T | 54 | 84 | t | 74 | 116 |
| U | 55 | 85 | u | 75 | 117 |
| V | 56 | 86 | v | 76 | 118 |
| W | 57 | 87 | w | 77 | 119 |
| X | 58 | 88 | x | 78 | 120 |
| Y | 59 | 89 | y | 79 | 121 |
| Z | 5a | 90 | z | 7a | 122 |