# 16.7.2 Method shuffle

Method shuffle randomly orders a List's elements. Chapter 7 presented a card shuffling and dealing simulation that shuffled a deck of cards with a loop. Figure 16.10 uses method shuffle to shuffle a deck of Card objects that might be used in a card-game simulator.

Class Card (lines 8–32) represents a card in a deck of cards. Each Card has a face and a suit. Lines 9–11 declare two enum types—Face and Suit—which represent the face and the suit of the card, respectively. Method toString (lines 29–31) returns a String containing the face and suit of the Card separated by the string " of ". When an enum constant is converted to a String, the constant's identifier is used as the String representation. Normally we would use all uppercase letters for enum constants. In this example, we chose to use capital letters for only the first letter of each enum constant because we want the card to be displayed with initial capital letters for the face and the suit (e.g., "Ace of Spades").

```
```java
// Fig. 16.10: DeckOfCards.java
// Card shuffling and dealing with Collections method shuffle.

import java.util.List;
import java.util.Arrays;
import java.util.Collections;

// class to represent a Card in a deck of cards
public class Card {
   public enum Face {Ace, Deuce, Three, Four, Five, Six,
      Seven, Eight, Nine, Ten, Jack, Queen, King}
   public enum Suit {Clubs, Diamonds, Hearts, Spades}

   private final Face face;
   private final Suit suit;

   // constructor
   public Card(Face face, Suit suit) {
      this.face = face;
      this.suit = suit;
   }

   // return face of the card
   public Face getFace() { return face; }

   // return suit of Card
   public Suit getSuit() { return suit; }

   // return String representation of Card
   public String toString() {
      return String.format("%s of %s", face, suit);
   }
}

// class DeckOfCards declaration
public class DeckOfCards {
   private List<Card> list; // declare List that will store Cards
```
```