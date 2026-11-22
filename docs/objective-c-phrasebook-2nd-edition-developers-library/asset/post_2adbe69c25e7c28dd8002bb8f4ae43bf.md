
## Using Arrays

```
NSArray *array = [NSArray arrayWithObjects:
                     @"array", @"containing", @"string", @"objects",
                     nil];
NSMutableArray *mutable = [array mutableCopy];
[mutable sortUsingSelector: @selector(
                             localizedCaseInsensitiveCompare:)];
[mutable addObject: [NSNumber numberWithInteger:
                     122]];
[mutable removeAllObjects];
```

From: nsarray.m

In addition to C arrays, Foundation provides the NSArray class and its mutable subclass NSMutableArray. These implement an abstract data type that maps from integers, in a contiguous range starting at zero, to objects. Internally, it may be implemented by C arrays, skip lists, or some other data structure, depending on how it was created.

For example, if you create an array by appending two immutable arrays, you may get a composite array that doesn't store anything internally, and just accesses the other two arrays. Or you might get a completely new array, depending on what the people implementing the relevant NSArray subclass thought would be more efficient for that specific case.

The easiest way of creating an Objective-C array is to use the +arrayWithObjects: method, implemented by both NSArray and NSMutableArray. This is another example of a variadic method, taking a list of objects as arguments and using nil to signify the end of the list. You must be careful when using variables as arguments to this method, that none of the variables are nil, or the array will see that as the end of the argument list and ignore the later values.

> Note: Most Objective-C collections don't allow you to store nil as a value. If you need to signify a null value, rather than an absence of a value, you can use the NSNull class. This provides a singleton object that can be accessed with [NSNull null].

Arrays are class clusters. The two primitive methods in NSArray are -objectAtIndex and -count. All of the other methods are implemented in terms of these. Some concrete subclasses, of course, will implement more efficient versions, but if you want to create a new NSArray subclass, you must implement these two methods if you want the other methods in the superclass to work.

Subclassing NSMutableArray is a bit harder; it adds another six primitive methods. Most of the time, however, you will be using arrays, not subclassing them. You can insert an object into a mutable array with either -addObject:, which adds it at the end, or -insertObject:atIndex:, which inserts it at the specified index. The latter method moves all subsequent objects along by one in the array to make room. To replace an object, use -replaceObjectAtIndex:withObject:.

## Manipulating Indexes

```
NSMutableIndexSet *indexSet =
[NSMutableIndexSet indexSetWithIndex: 1];
[indexSet addIndexesInRange:
NSMakeRange(5, 20)];
[array removeObjectsAtIndexes:
indexSet];
```

From: indexset.m

Arrays are indexed by integers. Often, you want to do some operation on a group of values in an array. A special class, called NSIndexSet, is used for storing groups of indexes. Internally, this stores a set of ranges, so can be quite dense.

A very common use for index sets is to collect a group of indexes while enumerating an array and then remove them at the end. Removing objects from a collection while enumerating it is a bad idea, and will throw an exception in most cases. If you add each index that you want to remove to an index set, you can remove them all at once when you finish the enumeration.

Operations involving index sets are usually more efficient than the corresponding operations involving individual indexes. This is true even in a relatively naïve implementation, because you need fewer message sends. You also get to avoid some range checking. Each operation on an Objective-C array is bounds checked to make sure that it doesn't refer to an index beyond the end of the array. With an index set, the receiver just has to compare the result of -LastIndex with the last index in the array, and then it can operate on every single element in the index set without range checking.

Like other collections, index sets come in mutable and immutable flavors. Most of the time you will use the mutable version. You manipulate it by adding and removing either individual indexes (NSUIntegers) or ranges. You can use index sets for storing indexes to anything, but they are most useful in conjunction with NSArray, which has several methods designed to take index sets as arguments. You can often use them as an alternative to creating a subarray if you just want to work on some arbitrary subset of the elements in an array.

## Storing Unordered Groups of Objects

```
NSArray *array = [NSArray arrayWithObjects:
    @"set", @"objects", @"containing",
    @"seven", @"objects", @"not",
    @"even", @"objects", nil];

NSSet *set = [NSSet setWithArray: array];
NSMutableSet *set = [set mutableCopy];
NSCountedSet *cSet = [NSCountedSet setWithArray: array];
```

From: nsset.m

If you want to store a collection of objects without a defined order, you can use NSSet and its mutable subclass. This models mathematical set, so inserting the same object twice will only store one copy of it.

How NSSet determines equality between objects is quite complex. Equality is not the same as identity; it will not store two copies of the same object, but it will also not store two objects with the same value. It determines whether two objects are equal by sending one of them an -isEqual: message with the other as an argument.

The simplest way of implementing NSSet would be to compare every new object to every existing object. This would be painfully slow, however, so fortunately NSSet doesn't work this way. Instead, it uses the -hash method. Every object is expected to implement this method and return an integer hash value.

If two objects are equal, they must have the same hash. Collections such as NSSet put objects into buckets based on their hash values. When testing whether an object is already in the set, it just has to test the objects that have the same hash.

A good hash is, therefore, important for good performance of these collection classes. Fortunately, NSString, which is the most commonly used object in this kind of collection, already has a good hash implementation.

One slight problem with this approach is that an object must not change its hash while it is in a collection. This is impossible to enforce for mutable objects without breaking some of the other rules. It is, therefore, important not to modify objects while they are stored in a set.

One other kind of set is NSCountedSet, which is a subclass of NSMutableSet that supports adding the same object multiple times. This adds one method to NSMutableSet, countForObject:, which returns the number of times a particular object has been added to the collection.

Note: In Java, and some other languages, a counted set is called a bag.

It's worth noting that, because NSCountedSet is a subclass of NSSet, some of its methods are designed to allow NSCountedSet instances to be used in place of NSSet instances. If you send a -count message to any of the sets created in the example at the start of this section, you will get the same value. If you iterate over any of the sets, you will get seven objects. You can only tell if an object is in the counted set more than once by sending a -countForObject: message to the set.

## Creating a Dictionary

```
NSMutableDictionary *dict = [[NSMutableDictionary alloc]
dictionaryWithObjectsAndKeys: @"one", @"1",
@"two", @"2", nil];
[dict setObject: @"three" forKey: @"3"];
```

> From: dictionary.m

A dictionary, often called a map or associative array, provides a collection of objects indexed by other objects. Most commonly, dictionaries are indexed by strings. This is not the only option, but there are some restrictions on the classes that can be used as keys in dictionaries.

Dictionaries are similar to sets, and the same constraints apply. Objects used as keys must implement the -hash and -isEqual: methods, returning YES on comparison and the same hash value if they are equal. The hash value must not change as long as they are in the collection.

Additionally, keys must implement the NSCopying protocol. When you add a key-value
