# 434 Chapter 18 Copying Objects

```
-(void) retainName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = [theName retain];
    email = [theEmail retain];
}
```

The setNameAndEmail: method isn’t used here to copy the instance variables over because that method makes new copies of its arguments, which would defeat the whole purpose of this exercise. Instead, you just retained the two variables using a new method called retainName:andEmail:. You could have set the two instance variables in newCard directly in the copyWithZone: method, but it involves pointer operations, which we’ve been able to avoid up to this point. Of course, the pointer operations would be more efficient and would not expose the user of this class to a method [retainName:andEmail:] that was not intended for public consumption, so at some point you might need to learn how to do that—just not right now!

Realize that you can get away with retaining the instance variables here (instead of making complete copies of them) because the owner of the copied card can’t affect the name and email members of the original. You might want to think about that for a second to verify that this is the case (hint: it has to do with the setter methods).

# Exercises

+   1. Implement a copy method for the AddressBook class according to the NSCopying protocol. Would it make sense to also implement a mutableCopy method? Why or why not?

+   2. Modify the Rectangle and XYPoint classes defined in Chapter 8 to conform to the <NSCopying> protocol. Add a copyWithZone: method to both classes. Make sure that the Rectangle copies its XYPoint member origin using the XYPoint’s copy method. Does it make sense to implement both mutable and immutable copies for these classes? Explain.

+   3. Create an NSMutableDictionary dictionary object and fill it with some key/object pairs. Then make both mutable and immutable copies. Are these deep copies or shallow copies that are made? Verify your answer.

+   4. Who is responsible for releasing the memory allocated for the new AddressCard in the copyWithZone: method as implemented in this chapter? Why?