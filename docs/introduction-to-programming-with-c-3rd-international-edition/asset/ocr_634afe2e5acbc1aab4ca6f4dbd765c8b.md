```
Enter your lottery pick (two digits): 00 [Enter]
The Lottery number is 0
Exact match: you win $10,000
```

```
Enter your lottery pick (two digits): 45 [Enter]
The Lottery number is 54
Match all digits: you win $3,000
```

```
Enter your lottery pick (two digits): 23 [Enter]
The Lottery number is 34
Match one digit: you win $1,000
```

```
Enter your lottery pick (two digits): 23 [Enter]
The Lottery number is 14
Sorry, no match
```

| Variable | Line# | 10 | 15 | 18 | 19 | 22 | 23 | 37 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| lottery | | 34 | | | | | | |
| guess | | | 23 | | | | | |
| lotteryDigit1 | | | | 3 | | | | |
| lotteryDigit2 | | | | | 4 | | | |
| guessDigit1 | | | | | | 2 | | |
| guessDigit2 | | | | | | | 3 | |
| output | | | | | | | | Match one digit: you win $1,000 |

The program generates a lottery using the rand() function (line 10) and prompts the user to enter a guess (line 15). Note that guess % 10 obtains the last digit from guess, and guess / 10 obtains the first digit from guess, since guess is a two-digit number (lines 22–23).

+   1. First, check whether the guess matches the lottery exactly (line 28).
+   2. If not, check whether the reversal of the guess matches the lottery (lines 30–31).
+   3. If not, check whether one digit is in the lottery (lines 33–36).
+   4. If not, nothing matches and display “Sorry, no match” (lines 38–39).

# 3.13 switch Statements

A switch statement executes statements based on the value of a variable or an expression.

The if statement in Listing 3.3, ComputeTax.cpp, makes selections based on a single true or false condition. There are four cases for computing taxes, which depend on the value of status. To account fully for all the cases, nested if statements were used. Overusing nested