```
// Validate the input
while (teamSize < MIN_PLAYERS || teamSize > MAX_PLAYERS)
{
    cout << "\\nTeam size should be "
         << MIN_PLAYERS << " to " << MAX_PLAYERS << " players.\\n";
    cout << "How many players do you wish per team? ";
    cin >> teamSize;
}
// Get and validate the number of players available
cout << "\\nHow many players are available? ";
cin >> players;

while (players <= 0)
{
    cout << "Please enter a positive number: ";
    cin >> players;
}
// Calculate the number of teams and number of leftover players
numTeams = players / teamSize;
leftOver = players % teamSize;

// Display the results
cout << "\\nThere will be " << numTeams << " teams with ";
cout << leftOver << " players left over.\\n";
return 0;
```

Program Output with Example Input Shown in Bold
How many players do you wish per team?
(Enter a value in the range 9 - 15): 8[Enter]
Team size should be 9 to 15 players.
How many players do you wish per team? 12[Enter]
How many players are available? -138[Enter]
Please enter a positive number: 138[Enter]
There will be 11 teams with 6 players left over.

# 5.3 The Increment and Decrement Operators

CONCEPT: C++ provides a pair of operators for incrementing and decrementing variables.

To increment a value means to increase it, and to decrement a value means to decrease it. In the example below, qtyOrdered is incremented by 10 and numSold is decremented by 3.

```
qtyOrdered = qtyOrdered + 10;
numSold = numSold - 3;
```