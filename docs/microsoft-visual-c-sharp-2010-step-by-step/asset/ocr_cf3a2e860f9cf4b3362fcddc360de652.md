fields specify the number of suits in a pack of cards, and the number of cards in each suit. The private cardPack variable is a two-dimensional array of PlayingCard objects. (You will use the first dimension to specify the suit and the second to specify the value of the card in the suit). The randomCardSelector variable is a Random object. The Random class is a random number generator, and you will use the randomCardSelector to shuffle the cards before they are dealt to each hand.

```
class Pack
{
    public const int NumSuits = 4;
    public const int CardsPerSuit = 13;
    private PlayingCard[,] cardPack;
    private Random randomCardSelector = new Random();
    ...
}
```

+   10. Locate the default constructor for the Pack class. Currently, this constructor is empty apart from a to do comment. Delete the comment, and add the statement shown in bold to instantiate the cardPack array with the correct number of elements:

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
}
```

+   11. Add the following code shown in bold to the Pack constructor. The outer for loop iterates through the list of values in the Suit enumeration, and the inner loop iterates through the values each card can have in each suit. The inner loop creates a new PlayingCard object of the specified suit and value and adds it to the appropriate element in the cardPack array.

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        this.cardPack[(int)suit, (int)value] = new PlayingCard(suit, value);
    }
}
```

> Note You must use one of the integer types as indexes into an array. The suit and value variables are enumeration variables. However, enumerations are based on the integer types, so it is safe to cast them to int as shown in the code.

+   12. Find the DealCardFromPack method in the Pack class. The purpose of this method is to pick a random card from the pack, return it, and then remove the card from the pack to prevent it being selected again.