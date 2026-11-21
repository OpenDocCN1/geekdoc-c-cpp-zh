# 24. Add the following statements shown in bold to the try block:

```
try
{
    pack = new Pack();
    for (var handNum = 0; handNum < NumHands; handNum++)
    {
        hands[handNum] = new Hand();
    }
}
catch (Exception ex)
{
    ...
}
```

This for loop creates four hands from the pack of cards and stores them in an array called hands. Each hand is initially empty, so you need to deal the cards from the pack to each hand.

# 25. Add the following code shown in bold to the for loop:

```
try
{
    ...
    for (var handNum = 0; handNum < NumHands; handNum++)
    {
        hands[handNum] = new Hand();
        for (var numCards = 0; numCards < Hand.HandSize; numCards++)
        {
            var cardDealt = pack.DealCardFromPack();
            hands[handNum].AddCardToHand(cardDealt);
        }
    }
}
catch (Exception ex)
{
    ...
}
```

The inner for loop populates each hand by using the DealCardFromPack method to retrieve a card at random from the pack and the AddCardToHand method to add this card to a hand.

# 26. Add the following code shown in bold after the outer for loop:

```
try
{
    ...
    for (int handNum = 0; handNum < NumHands; handNum++)
    {
        ...
    }
    north.Text = hands[0].ToString();
    south.Text = hands[1].ToString();
    east.Text = hands[2].ToString();
    west.Text = hands[3].ToString();
```