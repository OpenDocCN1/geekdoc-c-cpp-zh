Note You must use one of the integer types as indexes into an array. The suit and value variables are enumeration variables. However, enumerations are based on the integer types, so it's safe to cast them to int as shown in the code.

13. Find the DealCardFromPack method in the Pack class. The purpose of this method is to pick a random card from the pack, remove the card from the pack to prevent it from being selected again, and then pass it back as the return value from the method.

The first task in this method is to pick a suit at random. Delete the comment and the statement that throws the NotImplementedException exception from this method and replace them with the following statement shown in bold:

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

This statement uses the Next method of the randomCardSelector object to return a random number corresponding to a suit. The parameter to the Next method specifies the exclusive upper bound of the range to use; the value selected is between 0 and this value minus 1. Note that the value returned is an int, so it must be cast before you can assign it a Suit variable.

There's always the possibility that no cards of the selected suit are left. You need to handle this situation and pick another suit if necessary.

14. After the code that selects a suit at random, add the while loop that follows (shown in bold):

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
        suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

This loop calls the IsSuitEmpty method to determine whether any cards of the specified suit are left in the pack. (You will implement the logic for this method shortly.) If not, it picks another suit at random—or it might actually pick the same suit again—and checks again. The loop repeats the process until it finds a suit with at least one card left.

You have now selected at random a suit with at least one card left. The next task is to pick a card at random in this suit. You can use the random number generator to select a card value, but as before, there's no guarantee that the card with the chosen value has not already been dealt. However, you can use the same idiom as before: Call the IsCardAlReadyDealt method (which you'll examine and complete later). You use this method to determine whether the card has already been dealt, and if so, to pick another card at random and try again—repeating the process until a card is found.