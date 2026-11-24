| Method | Description |
| :--- | :--- |
| + (id) setWithObjects: obj1, obj2, ..., nil | Creates a new set from the list of objects |
| - (id) anyObject | Returns any object from the set |
| - (id) initWithObjects: obj1, obj2, ..., nil | Initializes a newly allocated set with a list of objects |
| - (NSUInteger) count | Returns the number of members in the set |
| - (BOOL) containsObject: obj | Determines whether the set contains obj |
| - (BOOL) member: obj | Determines whether the set contains obj (using the isEqual: method) |
| - (NSEnumerator *) objectEnumerator | Returns an NSEnumerator object for all the objects in the set |
| - (BOOL) isSubsetOfSet: nsset | Determines whether every member of the receiver is present in nsset |
| - (BOOL) intersectsSet: nsset | Determines whether at least one member of the receiver appears in nsset |
| - (BOOL) isEqualToSet: nsset | Determines whether the two sets are equal |

| Method | Description |
| :--- | :--- |
| + (id) setWithCapacity: size | Creates a new set with an initial capacity to store size members |
| - (id) initWithCapacity: size | Sets the initial capacity of a newly allocated set to size members |
| - (void) addObject: obj | Adds obj to the set |
| - (void) removeObject: obj | Removes obj from the set |
| - (void) removeAllObjects | Removes all members of the receiver |
| - (void) unionSet: nsset | Adds each member of nsset to the receiver |
| - (void) minusSet: nsset | Removes all members of nsset from the receiver |
| - (void) intersectSet: nsset | Removes all members from the receiver that are not also in nsset |

# NSIndexSet

Let's take a look at another type of set: the NSIndexSet. This class is used to store ordered indexes into some other data structure, typically an array. You can use this class, for example, to efficiently generate a list of index numbers from an array of objects, where each object satisfies some criteria that you specify. You'll want to note that there is no mutable version of the NSIndexSet class.