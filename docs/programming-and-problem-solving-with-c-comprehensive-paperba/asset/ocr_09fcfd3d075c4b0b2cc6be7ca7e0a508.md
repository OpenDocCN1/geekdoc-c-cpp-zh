Here is the specification file for class Deck.

```
// SPECIFICATION FILE for class Deck
//****************************************************
#include "Card.h"
#include <deque>
class Deck
{
   public:
      // Constructor
      Deck();
      // Observers
      bool empty() const;
      int size() const;
      Card& operator[](Card aCard) const;
      int indexOf(const Card&);
      // Action responsibilities
      void Shuffle(); // Reorders the cards
      Card Deal(); // Takes one card from deck
   private:
      deque<Card> theDeck;
};
```

The implementations of most of these methods are straightforward. We can use the empty and size functions from deque to implement the corresponding functions in this class. We already know that find and random_shuffle from the STL algorithms can implement the isThere and Shuffle functions, respectively. To deal a card, we just use the front and pop_front functions from deque. The only part that requires much thought is the constructor. It's clear that we'll use push_back to insert the cards into the deque—out how do we generate the cards in order? A nested for Loop, counting through the enum values, with Values in the inner loop and Suits in the outer loop, can accomplish this task. A little refresher on how to iterate through an enum, from Chapter 10, and we're all set to write the implementation.

```
// IMPLEMENTATION FILE for class Deck
//****************************************************
#include "Deck.h"
#include <algorithm>
Deck::Deck()
{
   for(Suits suit = Suit::CLUBS;
      suit <= Suits::SPADES; suit=static_cast<Suit>(suit+1))
      for(Values::Value value = Values::ACE;
         value <= Values::Value::Value(value+1))
         theDeck.push_back(Card(values(value), static_cast<Suit>(Suits)));
}
```