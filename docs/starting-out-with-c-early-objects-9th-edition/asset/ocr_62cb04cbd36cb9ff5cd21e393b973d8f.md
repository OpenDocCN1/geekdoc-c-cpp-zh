# Program 5-3 (continued)

```
```cpp
int main()
{
   // Constants for minimum and maximum players per team
   const int MIN_PLAYERS = 9,
             MAX_PLAYERS = 15;

   // Variables
   int players,      // Number of available players
       teamSize,     // Number of desired players per team
       numTeams,     // Number of teams
       leftOver;     // Number of players left over

   // Get the number of players per team
   cout << "How many players do you wish per team?\n";
   cout << "(Enter a value in the range "
        << MIN_PLAYERS << " - " << MAX_PLAYERS << "): ";
   cin >> teamSize;

   // Validate the input
   while (teamSize < MIN_PLAYERS || teamSize > MAX_PLAYERS)
   {
      cout << "\nTeam size should be "
           << MIN_PLAYERS << " to " << MAX_PLAYERS << " players.\n";
      cout << "How many players do you wish per team? ";
      cin >> teamSize;
   }

   // Get and validate the number of players available
   cout << "\nHow many players are available? ";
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
   cout << "\nThere will be " << numTeams << " teams with ";
   cout << leftOver << " players left over.\n";
   return 0;
}
```
```

# Program Output with Example Input Shown in Bold

How many players do you wish per team?
(Enter a value in the range 9 – 15): 8[Enter]
Team size should be 9 to 15 players.
How many players do you wish per team? 12[Enter]
How many players are available? 138[Enter]
There will be 11 teams with 6 players left over.