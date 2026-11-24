# Problem-Solving Case Study

```
bool Card::operator>=(const Card& otherCard) const
{ return rank() >= otherCard.rank(); }

//////////////////////////////////////////////////////

bool Card::operator!=(const Card& otherCard) const
{ return rank() != otherCard.rank(); }

//////////////////////////////////////////////////////

int Card::rank() const
{
    return mySuit.toInt() * 13 + myValue.toInt();
}
```

All that remains is determining the responsibilities for class Deck. Initially it will be sufficient to have the default constructor build a full deck of cards in order. We want the ability to shuffle the deck, to deal out an individual card, to ask whether the deck is empty, and to find out whether a given card is still in the deck. It’s also helpful to know how many cards are left in the deck.

A walk-through reveals that we have a choice of STL containers with which we could collaborate to represent the deck. Let’s use the deque, just to see it in action. We’ll need to loop through the values and suits, creating the 52 cards to push into the deque. Once that’s done, we can use the STL find algorithm to implement isThere. What about shuffling? Again, the STL algorithms come to the rescue with a random_shuffle operation. Dealing is just a matter of getting the front element of the deque and popping the card off of it. Here is a CRC card that outlines those responsibilities:

| Class Name: Deck | Superclass: None | Subclasses: None |
| :--- | :--- | :--- |
| Responsibilities | Collaborations | |
| Create Deck() | deque, Values, Suite, Card | |
| Empty returns bool | deque | |
| IsThere returns bool | find | |
| Size returns int | deque | |
| void Shuffle | Random_shuffle | |
| Deal returns Card | Card | |