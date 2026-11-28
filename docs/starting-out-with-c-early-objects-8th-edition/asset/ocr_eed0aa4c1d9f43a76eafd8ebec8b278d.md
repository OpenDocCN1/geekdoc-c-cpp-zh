# Figure 5-3

![](bbox=[0.22, 0.12, 0.77, 0.42])

The read operation that takes place just before the loop is called a *priming read*. It provides the first value for the loop to test. Subsequent values, if required, are obtained by the loop.

Program 5-3 calculates the number of soccer teams a youth league may create, based on the given number of available players and a minimum and maximum number of players per team. The program uses while loops (in lines 26 through 32 and lines 37 through 41) to validate the user's input.

# Program 5-3

```
1 // This program calculates the number of soccer teams a
2 // youth league can create from the number of available
3 // players. It performs input validation using while loops.
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9     // Constants for minimum and maximum players per team
10    const int MIN_PLAYERS = 9,
11               MAX_PLAYERS = 15;
12
13    // Variables
14    int players,       // Number of available players
15        teamSize,    // Number of desired players per team
16        numTeams,    // Number of teams
17        leftOver;    // Number of players left over
18
19    // Get the number of players per team
20    cout << "How many players do you wish per team?\n";
21    cout << "(Enter a value in the range "
22         << MIN_PLAYERS << " - " << MAX_PLAYERS << "): ";
23    cin >> teamSize;
```