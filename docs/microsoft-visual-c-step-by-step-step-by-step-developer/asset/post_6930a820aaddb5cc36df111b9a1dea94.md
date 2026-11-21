
- 3. On the Debug menu, select **Start Debugging** to build and run the application.

A form appears with the caption Card Game and four text boxes labeled North, South, East, and West. At the bottom is a command bar with an ellipsis (...).

- 4. Select the ellipsis to expand the command bar. A button with the caption Deal appears.

![](img/9e8943a8ec32fe260d556824a524bdf0_291_0.png)

> **Note** The technique used here is the preferred mechanism for locating command buttons in Universal Windows Platform (UWP) apps. From here on, all UWP apps presented in this book will follow this style.

- 5. Select **Deal**.

Nothing happens. You have not yet implemented the code that deals the cards, which is what you will do in this exercise.

- 6. Return to Visual Studio 2022. On the **Debug** menu, select **Stop Debugging**.

- 7. In Solution Explorer, locate the **Value.cs** file, and open it in the Code and Text Editor window.

This file contains an enumeration called **Value**, which represents the different values that a card can have, in ascending order:

```
enum Value { Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King, Ace }
```

- 8. Open the Suit.cs file in the Code and Text Editor window.

This file contains an enumeration called Suit, which represents the suits of cards in a regular pack:

```
enum Suit { Clubs, Diamonds, Hearts, Spades }
```

- 9. Open the PlayingCard.cs file in the Code and Text Editor window.

This file contains the PlayingCard class. This class models a single playing card.

```
class PlayingCard
{
    private readonly Suit suit;
    private readonly Value value;

    public PlayingCard(Suit s, Value v)
    {
        this.suit = s;
        this.value = v;
    }

    public override string ToString()
    {
        string result = $"{this.value} of {this.suit}";
        return result;
    }

    public Suit CardSuit()
    {
        return this.suit;
    }

    public Value CardValue()
    {
        return this.value;
    }
}
```

This class has two readonly fields that represent the value and suit of the card. The constructor initializes these fields.

> **Note** A readonly field is useful for modeling data that should not change after it has been initialized. You can assign a value to a readonly field by using an initializer when you declare it or in a constructor, but thereafter you cannot modify it.

The class contains a pair of methods, CardValue and CardSuit, that return this information and overrides the ToString method to return a string representation of the card.

> **Note** The CardValue and CardSuit methods are actually better implemented as properties, which you'll learn about in Chapter 15.

- 10. Open the Pack.cs file in the Code and Text Editor window.

This file contains the Pack class, which models a pack of playing cards. At the top of the Pack class are two public const int fields called NumSuits and CardsPerSuit. These two fields specify the number of suits in a pack of cards and the number of cards in each suit.

The private cardPack variable is a two-dimensional array of PlayingCard objects. You'll use the first dimension to specify the suit and the second dimension to specify the value of the card in the suit.

The randomCardSelector variable is a random number generated based on the Random class. You'll use the randomCardSelector variable to help shuffle the cards before they're dealt to each hand.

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

- 11. Locate the default constructor for the Pack class. Currently, this constructor is empty except for a // TODO: comment. Delete the comment and add the following statement shown in bold to instantiate the cardPack array with the appropriate values for each dimension:

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
}
```

- 12. Add the following code shown in bold to the Pack constructor. These statements populate the cardPack array with a full, sorted deck of cards.

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
    for (var suit = Suit.Clubs; suit <= Suit.Spades; suit++)
    {
        for (var value = Value.Two; value <= Value.Ace; value++)
        {
            this.cardPack[(int)suit, (int)value] = new PlayingCard(suit, value);
        }
    }
}
```

The outer for loop iterates through the list of values in the Suit enumeration, and the inner for loop iterates through the values each card can have in each suit. The inner for loop also creates a new PlayingCard object of the specified suit and value and adds it to the appropriate element in the cardPack array.

> **Note** You must use one of the integer types as indexes into an array. The suit and value variables are enumeration variables. However, enumerations are based on the integer types, so it's safe to cast them to int as shown in the code.

- 13. Find the DealCardFromPack method in the Pack class. The purpose of this method is to pick a random card from the pack, remove the card from the pack to prevent it from being selected again, and then pass it back as the return value from the method.

The first task in this method is to pick a suit at random. Delete the comment and the statement that throws the NotImplementedException exception from this method and replace them with the following statement shown in bold:

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

This statement uses the Next method of the randomCardSelector object to return a random number corresponding to a suit. The parameter to the Next method specifies the exclusive upper bound of the range to use; the value selected is between 0 and this value minus 1. Note that the value returned is an int, so it must be cast before you can assign it a Suit variable.

There's always the possibility that no cards of the selected suit are left. You need to handle this situation and pick another suit if necessary.

- 14. After the code that selects a suit at random, add the while loop that follows (shown in bold):

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
        suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

This loop calls the IsSuitEmpty method to determine whether any cards of the specified suit are left in the pack. (You will implement the logic for this method shortly.) If not, it picks another suit at random—or it might actually pick the same suit again—and checks again. The loop repeats the process until it finds a suit with at least one card left.

You have now selected at random a suit with at least one card left. The next task is to pick a card at random in this suit. You can use the random number generator to select a card value, but as before, there's no guarantee that the card with the chosen value has not already been dealt. However, you can use the same idiom as before: Call the IsCardAlreadyDealt method (which you'll examine and complete later). You use this method to determine whether the card has already been dealt, and if so, to pick another card at random and try again—repeating the process until a card is found.

- 15. Add the following statements shown in bold to the DealCardFromPack method, after the existing code, to call the IsCardAlreadyDealt method:

```
public PlayingCard DealCardFromPack()
{
    ...
    var value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
}
```

- 16. You have now selected a random playing card that has not been dealt previously. Add the following code to the end of the DealCardFromPack method to return this card and set the corresponding element in the cardPack array to null:

```
public PlayingCard DealCardFromPack()
{
    ...
    var card = this.cardPack[(int)suit, (int)value];
    this.cardPack[(int)suit, (int)value] = null;
    return card;
}
```

- 17. Locate the IsSuitEmpty method. Remember that the purpose of this method is to take a Suit parameter and return a Boolean value indicating whether there are any more cards of this suit left in the pack. Delete the comment and the statement that throws the NotImplementedException exception from this method, and then add the following code shown in bold:

```
private bool IsSuitEmpty(Suit suit)
{
    bool result = true;
    for (var value = Value.Two; value <= Value.Ace; value++)
    {
        if (!IsCardAlreadyDealt(suit, value))
        {
            result = false;
            break;
        }
    }
    return result;
}
```

This code iterates through the possible card values and uses the IsCardAlreadyDealt method (which you'll complete in the next step) to determine whether there's a card left in the cardPack array that has the specified suit and value. If the loop finds a card, the value in the result variable is set to false, and the break statement causes the loop to terminate. If the loop completes without finding a card, the result variable remains set to its initial value of true. The value of the result variable is passed back as the return value of the method.
