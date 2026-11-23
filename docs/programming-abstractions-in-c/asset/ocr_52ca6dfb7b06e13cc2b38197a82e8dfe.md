# FIGURE 9-5 The Nim.cpp implementation

```
/* File: Nim.cpp
 * This program simulates a simple variant of the game of Nim. In this
 * version, the game starts with a pile of 13 coins on a table. Players
 * then take turns removing 1, 2, or 3 coins from the pile. The player
 * who takes the last coin loses.
 */
#include <iostream>
#include <string>
#include "error.h"
#include "simpio.h"
#include "strlib.h"
using namespace std;

/* Constants *
const int N_COINS = 13; /* Initial number of coins */
const int MAX_MOVE = 3; /* Number of coins a player may take */
const int NO_GOOD_MOVE = -1; /* Marker indicating there is no good move */

/*
 * Type: Player
 * -----------------
 * This enumerated type differentiates the human and computer players.
 */
enum Player { HUMAN, COMPUTER };

/*
 * Method: opponent
 * Usage: Player other = opponent(player);
 * ------------------------------
 * Returns the opponent of the player. The opponent of the computer
 * is the human player and vice versa.
 */
Player opponent(Player player) {
   return (player == HUMAN) ? COMPUTER : HUMAN;
}

/*
 * Constant: STARTING_PLAYER
 * -------------------------
 * Indicates which player should start the game.
 */
const Player STARTING_PLAYER = HUMAN;
```