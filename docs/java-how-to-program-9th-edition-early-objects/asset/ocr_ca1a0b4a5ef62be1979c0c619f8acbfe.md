```
// output deck
public void printCards()
{
    // display 52 cards in two columns
    for ( int i = 0; i < list.size(); i++ )
    System.output.printf( "%-19s%s", list.get( i ),
    ( ( i + 1 ) % 4 == 0 ) ? "\n" : "" );
} // end method printCards

public static void main( String[] args )
{
    DeckOfCards cards = new DeckOfCards();
    cards.printCards();
} // end main
} // end class DeckOfCards
```

| Deuce of Clubs | Six of Spades | Nine of Diamonds | Ten of Hearts |
| Three of Diamonds | Five of Clubs | Deuce of Diamonds | Seven of Clubs |
| Three of Spades | Six of Diamonds | King of Clubs | Jack of Hearts |
| Ten of Spades | King of Diamonds | Eight of Spades | Six of Hearts |
| Nine of Clubs | Ten of Diamonds | Eight of Diamonds | Eight of Hearts |
| Ten of Clubs | Five of Hearts | Ace of Clubs | Deuce of Hearts |
| Queen of Diamonds | Ace of Diamonds | Four of Clubs | Nine of Hearts |
| Ace of Spades | Deuce of Spades | Ace of Diamonds | Deuce of Diamonds |
| Seven of Diamonds | Three of Hearts | Four of Spades | Four of Diamonds |
| Seven of Spades | King of Hearts | Seven of Hearts | Five of Diamonds |
| Eight of Clubs | Three of Clubs | Queen of Clubs | Queen of Spades |
| Six of Clubs | Nine of Spades | Four of Hearts | Jack of Clubs |
| Five of Spades | King of Spades | Jack of Spades | Queen of Hearts |

Fig. 20.10 | Card shuffling and dealing with Collections method shuffle. (Part 3 of 3.)

Lines 55–62 populate the deck array with cards that have unique face and suit combinations. Both Face and Suit are public static enum types of class Card. To use these enum types outside of class Card, you must qualify each enum’s type name with the name of the class in which it resides (i.e., Card) and a dot ( . ) separator. Hence, lines 55 and 57 use card Suit and Card Face to declare the control variables of the for statements. Recall that method values of an enum type returns an array that contains all the constants of the enum type. Lines 55–62 use enhanced for statements to construct 52 new Cards.

The shuffling occurs in line 65, which calls static method shuffle of class Collections to shuffle the elements of the array. Method shuffle requires a List argument, so we must obtain a List view of the array before we can shuffle it. Line 64 invokes static method asList of class Arrays to get a List view of the deck array.

Method printCards (lines 69–75) displays the deck of cards in four columns. In each iteration of the loop, lines 73–74 output a card left justified in a 19-character field followed by either a newline or an empty string based on the number of cards output so far. If the number of cards is divisible by 4, a newline is output; otherwise, the empty string is output.

# 20.7.3 Methods reverse, fill, copy, max and min

Class Collections provides methods for reversing, filling and copying Lists. Collections method reverse reverses the order of the elements in a List, and method fill