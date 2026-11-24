# 360 Chapter 15 Numbers, Strings, and Collections

Here’s the new removeCard method:

```
-(void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}
```

For purposes of what’s considered an identical object, we are using the idea of the same location in memory. So the removeObjectIdenticalTo: method does not consider two address cards that contain the same information but are located in different places in memory (which might happen if you made a copy of an AddressCard, for example) to be identical.

Incidentally, the removeObjectIdenticalTo: method removes all objects identical to its argument. However, that’s an issue only if you have multiple occurrences of the same object in your arrays.

You can get more sophisticated with your approach to equal objects by using the removeObject: method and then writing your own isEqual: method for testing whether two objects are equal. If you use removeObject:, the system automatically invokes the isEqual: method for each element in the array giving it the two elements to compare. In this case, because your address book contains AddressCard objects as its elements, you would have to add an isEqual: method to that class (you would be overriding the method that the class inherits from NSObject). The method could then decide for itself how to determine equality. It would make sense to compare the two corresponding names and emails. If both were equal, you could return YES from the method; otherwise, you could return NO. Your method might look like this:

```
-(BOOL) isEqual: (AddressCard *) theCard
{
    if ([name isEqualToString: theCard.name] == YES &&
        [email isEqualToString: theCard.email] == YES)
        return YES;
    else
        return NO;
}
```

Note that other NSArray methods, such as containsObject: and indexOfObject:, also rely on this isEqual: strategy for determining whether two objects are considered equal.

Program 15.12 tests the new removeCard: method.