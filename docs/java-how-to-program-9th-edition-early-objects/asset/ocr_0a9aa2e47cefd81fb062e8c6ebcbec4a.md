```
// print all 52 Cards in the order in which they are dealt
for ( int i = 1; i <= 52; i++ )
{
   // deal and display a Card
   System.out.printf( "%-19s", myDeckOfCards.dealCard() );

   if ( i % 4 == 0 ) // output a newline after every fourth card
      System.out.println();
} // end for

} // end main
} // end class DeckOfCardsTest
```

Six of Spades | Eight of Spades | Six of Clubs | Nine of Hearts
Queen of Hearts | Seven of Clubs | Nine of Clubs | Ten of Spades
Four of Spades | Nine of Clubs | Ace of Spades | Ten of Spades
King of Clubs | Deuce of Hearts | Deuce of Hearts | Ten of Spades
Queen of Clubs | Ten of Hearts | Ten of Clubs | Jack of Diamonds
Three of Hearts | Ten of Diamonds | Ten of Diamonds | Ten of Diamonds
Ace of Spades | King of Diamonds | Nine of Diamonds | Six of Hearts
Deuce of Spades | Eight of Clubs | Seven of Hearts | Eight of Clubs
Jack of Hearts | Four of Diamonds | Five of Hearts | Queen of Spades
Ace of Diamonds | Ten of Clubs | Four of Clubs | Nine of Diamonds
Five of Diamonds | Ten of Clubs | Jack of Spades | King of Spades
| | | | Jack of Clubs

Fig. 7.11 | Card shuffling and dealing. (Part 2 of 2).

# 7.6 Enhanced for Statement

The enhanced for statement iterates through the elements of an array *without* using a counter, thus avoiding the possibility of "stepping outside" the array. We show how to use the enhanced for statement with the Java API's prebuilt data structures (called collections) in Section 7.14. The syntax of an enhanced for statement is:

```
for ( parameter : arrayName )
   statement
```

where parameter has a type and an identifier (e.g., int number), and arrayName is the array through which to iterate. The type of the parameter must be consistent with the type of the elements in the array. As the next example illustrates, the identifier represents successive element values in the array on successive iterations of the loop.

Figure 7.12 uses the enhanced for statement (lines 12–13) to sum the integers in an array of student grades. The enhanced for's parameter is of type int, because array contains int values—the loop selects one int value from the array during each iteration. The enhanced-for statement iterates through successive values in the array one by one. The statement's header can be read as "for each iteration, assign the next element of array to int variable number, then execute the following statement." Thus, for each iteration, identifier number represents an int value in array. Lines 12–13 are equivalent to the following counter-controlled repetition used in lines 12–13 of Fig. 7.5 to total the integers in array, except that counter cannot be accessed in the enhanced for statement:

```
for ( int counter = 0; counter < array.length; counter++ )
   total += array[ counter ];
```