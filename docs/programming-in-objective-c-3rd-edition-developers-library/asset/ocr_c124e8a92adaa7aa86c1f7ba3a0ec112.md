As an example, the `NSArray` method `indexOfObjectsPassingTest:` takes a block as its argument. The blocks gets executed for each element in the array, passing in the array element, the index number, and a `pointer` to a `BOOL` variable. The code in the block will presumably test the element against some criteria and return `YES` if the array element satisfies the criteria, and `NO` if it does not. Even if the method returns `YES`, the method will continue processing the next element from the array until all elements have been processed. You can stop processing at any time by setting the value the `BOOL` pointer reference to `YES`. (Refer back to Chapter 13, for a discussion on pointers.)

If the `indexOfObjectsPassingTest:` finds a match (meaning you returned `YES` from your block on at least one occasion), it will return the lowest matching index from the set. Otherwise, if no match is found, it will return `NSNotFound`. Here’s a modified version of the lookup: method from our AddressBook class.

```
- (AddressCard *) lookup: (NSString *) theName
{
    NSUInteger result = [book indexOfObjectsPassingTest:
                         ^ (id obj, NSUInteger idx, BOOL *stop)
                         {
                             if ([(obj) name caseInsensitiveCompare: theName] ==
                                 NSOrderedSame) {
                                 *stop = YES;     // found a match, one is enough
                                 return YES;
                             }
                             else
                                 return NO;     // keep looking
                         }];

    // See if we found a match

    if (result != NSNotFound)   // there should only be one element
        return [book objectAtIndex: result];
    else
        return nil;
}
```

If you were looking to find all the matching entries from the array, you could store each match inside an array inside the block and never set the `stop` pointer to `YES`. In that way the `indexOfObjectsPassingTest:` method would examine all the elements in the array. Here’s what such a method might look like:

```
- (NSMutableArray *) lookupAll: (NSString *) theName
{
    NSMutableArray *matches = [NSMutableArray array];

    NSIndexSet *result = [book indexOfObjectsPassingTest:
                          ^ (id obj, NSUInteger idx, BOOL *stop)
                          {
                              if ([(obj) name caseInsensitiveCompare: theName] ==
                                  NSOrderedSame) {
```