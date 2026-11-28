# Program 5-3 (continued)

```
24 // Validate the input
25 while (teamSize < MIN_PLAYERS || teamSize > MAX_PLAYERS)
26 {
27 cout << "\nTeam size should be "
28 << "MIN_PLAYERS << " to " << MAX_PLAYERS << " players.\n";
29 cout << "How many players do you wish per team? ";
30 cin >> teamSize;
31 }
32 // Get and validate the number of players available
33 cout << "\nHow many players are available? ";
34 cin >> players;
35 while (players <= 0)
36 {
37 cout << "Please enter a positive number: ";
38 cin >> players;
39 }
40 // Calculate the number of teams and number of leftover players
41 numTeams = players / teamSize;
42 leftover = players % teamSize;
43 // Display the results
44 cout << "\nThere will be " << numTeams << " teams with ";
45 cout << "leftOver << " players left over.\n";
46 return 0;
47 }
```

# Program Output with Example Input Shown in Bold

How many players do you wish per team?
(Enter a value in the range 9 - 15): 8[Enter]
Team size should be 9 to 15 players.
How many players do you wish per team? 12[Enter]
How many players are available? -138[Enter]
Please enter a positive number: 138[Enter]
There will be 11 teams with 6 players left over.

# 5.3 The Increment and Decrement Operators

**CONCEPT:** C++ provides a pair of operators for incrementing and decrementing variables.

To increment a value means to increase it, and to decrement a value means to decrease it. In the example below, qtyOrdered is incremented by 10 and numSold is decremented by 3.

```
qtyOrdered = qtyOrdered + 10;
numSold = numSold - 3;
```