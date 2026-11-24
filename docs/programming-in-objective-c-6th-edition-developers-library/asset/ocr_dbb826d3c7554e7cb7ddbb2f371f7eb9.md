```
// Add the cards to the address book

[myBook addCard: card1];
[myBook addCard: card2];
[myBook addCard: card3];
[myBook addCard: card4];

NSLog (@"Entries in address book after adding cards: %li",
      [myBook entries]);

// List all the entries in the book now
[myBook list];
}
return 0;
}
```

# Program 15.12 Output

Click here to view code image

Entries in address book after creation: 0
Entries in address book after adding cards: 4

----- Contents of: Linda's Address Book -----
Julia Kochan             jewls337@axlc.com
Tony Iannino             tony.iannino@techfitness.com
Stephen Kochan           steve@classroomM.com
Jamie Baker              jbaker@classroomM.com
--------------------------------------------------------------------------------

The program creates a new address book called Linda's Address Book and then sets up four address cards. The four cards are then added to the address book using the addCard: method, and the list method is used to list and verify the contents of the address book.

There's another useful method for quickly sequencing through the elements in an array called enumerateObjectsUsingBlock. Similar to fast enumeration, each element in the array is passed into the block that you supply as an argument to the method. In addition, the block gets passed the object's index number in the enumerated array, and a pointer (see Chapter 13) to a BOOL variable that you can use to stop execution of the enumeration.

Here's the list method from the previous program example rewritten using this new method:

Click here to view code image

```
– (void) list
{
    NSLog (@"----- Contents of: %@ -----", bookName);

    [self enumerateObjectsUsingBlock:
        ^(AddressCard *theCard, NSUInteger idx, BOOL *stop) {
            NSLog (@"%-20s  %-32s", [theCard.name UTF8String],
                   [theCard.email UTF8String]);
        }
    NSLog (@"--------------------------------------------------------------------------------");
}
```