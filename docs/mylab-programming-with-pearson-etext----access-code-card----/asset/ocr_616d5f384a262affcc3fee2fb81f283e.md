```
26 private:
27 std::array< Card, numberOfCards > deck; // represents deck of cards
28 }; // end class DeckOfCards
```

# Fig. 22.2 | Definition of class DeckOfCards that represents a deck of playing cards. (Part 2 of 2.)

The constructor (lines 12–31 of Fig. 22.3) initializes the array in order with character strings representing Ace through King of each suit. Function shuffle implements the shuffling algorithm. The function loops through all 52 cards (subscripts 0 to 51). For each card, a number between 0 and 51 is picked randomly. Next, the current card and the randomly selected Card are swapped in the array. A total of 52 swaps are made in a single pass of the entire array, and the array is shuffled. Because the Card structures were swapped in place in the array, the dealing algorithm implemented in function deal1 requires only one pass of the array to deal the shuffled cards.

# Fig. 22.3 | Member-function definitions for class DeckOfCards. (Part 1 of 2.)

```
1 // Fig. 22.3: DeckOfCards.cpp
2 // Member-function definitions for class DeckOfCards that simulates
3 // the shuffling and dealing of a deck of playing cards.
4 #include <iostream>
5 #include <iomanip>
6 #include <cstdlib> // prototypes for rand and srand
7 #include <ctime> // prototype for time
8 #include "DeckOfCards.h" // DeckOfCards class definition
9 using namespace std;
10
11 // no-argument DeckOfCards constructor initializes deck
12 DeckOfCards::DeckOfCards()
13 {
14 // initialize suit array
15 static string suit[ suits ] =
16 { "Hearts", "Diamonds", "Clubs", "Spades" };
17
18 // initialize face array
19 static string face[ faces ] =
20 { "Ace", "Deuce", "Three", "Four", "Five", "Six", "Seven",
21 "Eight", "Nine", "Ten", "Jack", "Queen", "King" };
22
23 // set values for deck of 52 Cards
24 for ( size_t i = 0; i < deck.size(); ++i )
25 {
26 deck[ i ].face = face[ i % faces ];
27 deck[ i ].suit = suit[ i / faces ];
28 } // end for
29
30 srand( static_cast< size_t >( time( nullptr ) ) ); // seed
31 } // end no-argument DeckOfCards constructor
32
33 // shuffle cards in deck
34 void DeckOfCards::shuffle()
35 {
```