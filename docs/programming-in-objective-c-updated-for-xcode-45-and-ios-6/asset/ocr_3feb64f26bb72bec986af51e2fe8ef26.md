# Chapter 15 Numbers, Strings, and Collections

```
[card1 setName: aName;
[card1 setEmail: aEmail];

[card1 print];

[card1 release];
[pool drain];
return 0;
}
```

# Program 15.8 Output

![](bbox=[0.22, 0.32, 0.46, 0.4])

In this program, the line
[card1 release];
is used to release the memory your address card uses. You should realize from previous discussions that releasing an AddressCard object this way does not also release the memory you allocated for its name and email members. To make the AddressCard leak free, you need to override the dealloc method to release these members whenever the memory for an AddressCard object is released.

This is the dealloc method for your AddressCard class:

```
-(void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
```

The dealloc method must release its own instance variables before using super to destroy the object itself! That's because an object is no longer valid after it has been deallocated.

To make your AddressCard leak free, you must also modify your setName: and setEmail: methods to release the memory used by the objects stored in their respective instance variables. If someone changes the name on a card, you need to release the memory that the old name takes up before you replace it with the new one. Similarly,