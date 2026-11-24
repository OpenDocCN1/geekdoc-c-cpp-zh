# 374 Chapter 15 Numbers, Strings, and Collections

the set increments the count, whereas removing the object from the set decrements the count. If it reaches zero, the actual object itself is removed from the set. The countForObject: retrieves the count for a specified object in a set.

One application for a counted set might be a word counter application. Each time a word is found in some text, it can be added to the counted set. When the scan of the text is complete, each word can be retrieved from the set along with its count, which indicates the number of times the word appeared in the text.

We have just shown some basic operations with sets. Tables 15.8 and 15.9 summarize commonly used methods for working with immutable and mutable sets, respectively. Because NSMutableSet is a subclass of NSSet, it inherits its methods.

In Tables 15.8 and 15.9, obj1, obj2, and obj2 are any objects; nsset is an NSSet object and nsmutableset is an NSMutableSet integer.

| Method | Description |
| --- | --- |
| +(id) setWithObjects: obj1, obj2, ..., nil | Creates a new set from the list of objects |
| -(id) initWithObjects: obj1, obj2, ..., nil | Initializes a newly allocated set with a list of objects |
| -(NSUInteger) count | Returns the number of members in the set |
| -(BOOL) containsObject: obj | Determines whether the set contains obj |
| -(BOOL) member: obj | Determines whether the set contains obj (using the isEqual: method) |
| -(NSEnumerator *) objectEnumerator | Returns an NSEnumerator object for all the objects in the set |
| -(BOOL) isSubsetOfSet: nsset | Determines whether every member of the receiver is present in nsset |
| -(BOOL) intersectsSet: nsset | Determines whether at least one member of the receiver appears in nsset |
| -(BOOL) isEqualToSet: nsset | Determines whether the two sets are equal |

| Method | Description |
| --- | --- |
| -(id) setWithCapacity: size | Creates a new set with an initial capacity to store size members |
| -(id) initWithCapacity: size | Sets the initial capacity of a newly allocated set to size members |
| -(void) addObject: obj | Adds obj to the set |