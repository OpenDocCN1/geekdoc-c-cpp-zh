8. Display the Hand.cs file in the Code and Text Editor window. This class uses an array to hold the playing cards for the hand. Modify the definition of the cards array to use an ArrayList collection, as shown in bold:

```
class Hand
{
    private const int HandSize = 13;
    public ArrayList cards = new ArrayList();
    ...
}
```

9. Find the AddCardToHand method. This method currently checks to see whether the hand is full, and if not it adds the card provided as the parameter to the cards array, at the index specified by the playingCardCount variable.

Update this method to use the Add method of the ArrayList class instead. This change also removes the need to explicitly keep track of how many cards the collection holds because you can use the Count property instead. Modify the if statement that checks whether the hand is full to reference this property and delete the playingCardCount variable from the class.

The completed method should look like this.

```
public void AddCardToHand(PlayingCard cardDealt)
{
    if (this.cards.Count >= HandSize)
    {
        throw new ArgumentException("Too many cards");
    }
    this.cards.Add(cardDealt);
}
```

10. On the Debug menu, click Start Without Debugging to build and run the application.

11. When the Card Game window appears, click Deal. Verify that the cards are dealt and that the populated hands appear as before. Click Deal again to generate another random set of hands.

12. Close the form and return to Visual Studio 2010.

In this chapter, you have learned how to create and use arrays to manipulate sets of data. You have also seen how to use some of the common collection classes to store and access data.

+   ■ If you want to continue to the next chapter
+   
+   Keep Visual Studio 2010 running, and turn to Chapter 11.

+   ■ If you want to exit Visual Studio 2010 now
+   
+   On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.