Because the middle character is a blank, we could have used the following three lines to input the data.

```
cin >> ch1;
cin.get(ch2);
cin >> ch3;
```

However, the first version always works.

Here are some more examples of character input using both the >> operator and the get function. ch1, ch2, and ch3 are all char variables. As before, \n denotes the newline character.

| Statements | Contents After Input | Marker Position in the Input Stream |
| :--- | :--- | :--- |
| 1. | | A B\n |
| | | CD\n |
| | cin >> ch1; | ch1 = 'A' | A B\n |
| | | CD\n |
| | cin >> ch2; | ch2 = 'B' | A B\n |
| | | CD\n |
| | cin >> ch3; | ch3 = 'C' | A B\n |
| | | CD\n |
| 2. | | A B\n |
| | | CD\n |
| | cin.get(ch1); | ch1 = 'A' | A B\n |
| | | CD\n |
| | cin.get(ch2); | ch2 = ' ' | A B\n |
| | | CD\n |
| | cin.get(ch3); | ch3 = 'B' | A B\n |
| | | CD\n |
| 3. | | A B\n |
| | | CD\n |
| | cin >> ch1; | ch1 = 'A' | A B\n |
| | | CD\n |
| | cin >> ch2; | ch2 = 'B' | A B\n |
| | | CD\n |
| | cin.get(ch3); | ch3 = '\\n' | A B\n |
| | | CD\n |