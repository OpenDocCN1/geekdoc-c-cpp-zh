```
SortedList cardsInSuit = new SortedList();
for (Value value = Value.Two; value <= Value.Ace; value++)
{
    cardsInSuit.Add(value, new PlayingCard(suit, value));
}
    this.cardPack.Add(suit, cardsInSuit);
}
}
```

6. Find the DealCardFromPack method. Recall that this method picks a card at random from the pack, removes the card from the pack, and returns this card. The logic for selecting the card does not require any changes, but the statements at the end of the method that retrieve the card and remove it from the array must be updated to use the Hashtable collection instead.

Modify the code after the closing brace of the second while loop as shown in the following code in bold.

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
    {
        suit = (Suit)randomCardSelector.Next(NumSuits);
    }

    Value value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }

    SortedList cardsInSuit = (SortedList) this.cardPack[suit];
    PlayingCard card = (PlayingCard)cardsInSuit[value];
    cardsInSuit.Remove(value);
    return card;
}
```

The Hashtable contains a collection of SortedList objects, one for each suit of cards. This new code retrieves the SortedList for the card of the suit selected at random from the Hashtable, and then it retrieves the card with the selected value from this SortedList. The final new statement removes the card from the SortedList.

7. Locate the IsCardAlreadyDealt method. This method determines whether a card has already been dealt by seeing whether the corresponding element in the array has been set to null. You need to modify this method to determine whether a card with the specified value is present in the SortedList for the suit in the cardPack Hashtable. Update the method as shown in bold:

```
private bool IsCardAlreadyDealt(Suit suit, Value value)
{
    SortedList cardsInSuit = (SortedList)this.cardPack[suit];
    return (cardsInSuit.ContainsKey(value));
}
```