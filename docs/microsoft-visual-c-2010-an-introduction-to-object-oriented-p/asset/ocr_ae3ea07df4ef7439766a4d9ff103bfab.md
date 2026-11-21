between two players, one of which is the computer. Reveal one card for the computer and one card for the player at a time. Award two points for the player whose card has the higher value. (For this game, the king is the highest card, followed by the queen and jack, then the numbers 10 down to 2, and finally the ace.) If the computer and player expose cards with equal values in the same turn, award one point to each. At the end of the game, all 52 cards should have been played only once, and the sum of the player's and computer's score will be 52.

To pause the play between each dealt hand, use a call to ReadLine().

Use an array of 52 integers to store unique values for each card. Write a method named FillDeck() that places 52 unique values into this array. Write another method named SelectCard() that you call twice on each deal to select a unique card for each player, with no repetition of cards in 26 deals.

The left side of Figure 8-22 shows the start of a typical program execution.

Save the program as WarCardGame.cs. (Caution: This is a difficult exercise!)

![](bbox=[0.08, 0.51, 0.92, 0.77])

Figure 8-22 Start of typical execution of console-based and GUI WarCardGame programs

b. Create a GUI version of the War card game described in Exercise 11a. Let the user click a button to deal the cards, then make that button invisible and expose a Play button. Each time the user clicks Play, a pair of cards is revealed. To keep the Frame size reasonable, you might want to erase the output label's contents every four hands or so. The right side of Figure 8-22 shows a typical game in progress.