# Chapter 15 Numbers, Strings, and Collections

```
// Now remove the entry from the phone book

[myBook removeCard: myCard];
[myBook list]; // verify it's gone

[card1 release];
[card2 release];
[card3 release];
[card4 release];
[myBook release];
[pool drain];

return 0;
}
```

# Program 15.12 Output

Lookup: Stephen Kochan

```
Stephen Kochan
steve@kochan-wood.com

0   0
```

```
====== Contents of: Linda's Address Book ======
Julia Kochan jewels337@aol.com
Tony Iammino tony.iammino@techfitness.com
Jamie Baker jbaker@kochan-wood.com
================================================
```

After looking up Stephen Kochan in the address book and verifying that he's there, you pass the resulting AddressCard to your new removeCard: method to be removed. The resulting listing of the address book verifies the removal.

# Sorting Arrays

If your address book contains a lot of entries, alphabetizing it might be convenient. You can easily do this by adding a sort method to your AddressBook class and by taking advantage of an NSMutableArray method called sortUsingSelector:. This method takes as its argument a selector that the sortUsingSelector: method uses to compare two elements. Arrays can contain any type of objects in them, so the only way to implement a