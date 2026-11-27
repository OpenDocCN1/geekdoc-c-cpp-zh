```
// This program calculates the number of soccer teams a youth
// league may create from the number of available players.
// Input validation is done with while loops.
//
// Reference: Gaddis, T. (2015).
// Starting out with Python (4th ed.).
// Pearson.
//
import math
//
def main():
    int players, // Number of available players
        teamPlayers, // Number of desired players per team
        numTeams, // Number of teams
        leftOver // Number of players left over
//
    // Get the number of players per team.
    cout << "How many players do you wish per team?";
    cin >> teamPlayers;
    while (teamPlayers < 9 || (teamPlayers > 15))
    {
        cout << "Team size should be 9 to 15 players.";
        cout << "How many players do you wish per team?";
        cin >> teamPlayers;
    }
//
    // Get the number of players available
    cout << "How many players are available?";
    cin >> players;
```