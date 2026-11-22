The read operation that takes place just before the loop is called a *priming read*. It provides the first value for the loop to test. Subsequent values are obtained by the loop.

Program 5 calculates the number of soccer teams a youth league may create, based on a given number of players and a maximum number of players per team. The program uses while loops (in lines 25 through 34 and lines 41 through 46) to validate the user's input.

# Program 5

```
// This program calculates the number of soccer teams
// that a youth league may create from the number of
// available players. Input validation is demonstrated
// with while loops.
#include <iostream>
using namespace std;

int main()
{
   // Constants for minimum and maximum players
   const int MIN_PLAYERS = 9,
             MAX_PLAYERS = 15;

   // Variables
   int players,        // Number of available players
       teamPlayers,    // Number of desired players per team
       numTeams,       // Number of teams
       leftOver;       // Number of players left over

   // Get the number of players per team.
   cout << "How many players do you wish per team? ";
   cin >> teamPlayers;

   // Validate the input.
   while (teamPlayers < MIN_PLAYERS || teamPlayers > MAX_PLAYERS)
   {
      // Explain the error.
      cout << "You should have at least " << MIN_PLAYERS
           << " but no more than " << MAX_PLAYERS << " per team.\n";

      // Get the input again.
      cout << "How many players do you wish per team? ";
      cin >> teamPlayers;
   }

   // Get the number of players available.
   cout << "How many players are available? ";
   cin >> players;

   // Validate the input.
   while (players < 0)
   {
      // Get the input again.
      cout << "Please enter 0 or greater: ";
      cin >> players;
   }
}
```