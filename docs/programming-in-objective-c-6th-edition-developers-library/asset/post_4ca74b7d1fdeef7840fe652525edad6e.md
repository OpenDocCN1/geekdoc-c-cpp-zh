

## Table 15.10 Common NSMutableSet Methods

| Method | Description |
| :--- | :--- |
| `+(instancetype) setWithCapacity: size` | Creates a new set with an initial capacity to store |
| `-(instancetype) initWithCapacity: size` | Sets the initial capacity of a newly allocated set to `size` members |
| `-(void) addObject: obj` | Adds `obj` to the set |
| `-(void) removeObject: obj` | Removes `obj` from the set |
| `-(void) removeAllObjects` | Removes all members of the receiver |
| `-(void) unionSet: nsset` | Adds each member of `nsset` to the receiver |
| `-(void) minusSet: nsset` | Removes all members of `nsset` from the receiver |
| `-(void) intersectSet: nsset` | Removes all members from the receiver that are not also in `nsset` |

## NSIndexSet

Let's take a look at another type of set: the NSIndexSet. This class is used to store ordered indexes into some other data structure, typically an array. You can use this class, for example, to efficiently generate a list of index numbers from an array of objects, where each object satisfies some criteria that you specify. Note that there is no mutable version of the NSIndexSet class.

For example, the NSArray method indexOfObjectPassingTest: takes a block as its argument. The block gets executed for each element in the array, passing in the array element, the index number, and a pointer to a BOOL variable. The code in the block will presumably test the element against some criteria and return YES if the array element satisfies the criteria, and NO if it does not. You can stop processing at any time by setting the value the BOOL pointer reference to YES. (Refer back to Chapter 13, for a discussion on pointers.)

If the indexOfObjectPassingTest: finds a match (meaning you returned YES from your block on one occasion), it returns the lowest matching index from the set. Otherwise, if no match is found, it returns NSNotFound.

Here's a modified version of the lookup: method from our AddressBook class.

Click here to view code image

```
- (AddressCard *) lookup: (NSString *) theName
{
    NSUInteger result = [book indexOfObjectPassingTest:
                         ^ (id obj, NSUInteger idx, BOOL *stop)
                         {
                             if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame) {
                                 return YES;
                             }
                             else
                                 return NO; // keep looking
                         } ];
    // See if we found a match
    if (result != NSNotFound) // there should only be one element
        return book[result];
    else
        return nil;
}
```

If you're looking for more than one match from an array, you can use the indexesOfObjectsPassingTest: method. This method returns an NSIndexSet containing the indexes of all the elements from the array that matched the criteria. The following uses this new method to find and return the index numbers of all matching address cards:

Click here to view code image

```
-(NSIndexSet *) lookupAll: (NSString *) theName
{
    NSIndexSet *result = [book indexesOfObjectsPassingTest:
        ^(id obj, NSUInteger idx, BOOL *stop)
        {
            if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame)
                return YES; // found a match, keep going
            else
                return NO; // keep looking
        } ];
    // Return the result
    return result;
}
```

It's left as an exercise for you to change the lookupAll: method to also return an array of the matching address cards as the first version does. (Hint: After the indexesOfObjectsPassingTest: method is done, enumerate each index for the index set and add the corresponding element to an array that you will return. Better yet, look at the NSArray method objectsAtIndexes:.)

Table 15.11 describes some representative NSIndexSet methods. In the table, idx is an NSUInteger integer. You are encouraged to look up this class in your documentation and learn more about it. Also, take a look at the NSOrderedSet and NSMutableOrderedSet classes, which provide for dealing with ordered sets (similar to an array) of distinct objects.

## Table 15.11 Some NSIndexSet Methods

| Method | Description |
| :--- | :--- |
| +(instancetype) indexSet | Creates an empty index set. |
| -(BOOL) containsIndex: idx | Returns YES if the index set contains the index idx, NO otherwise. |
| -(NSUInteger) count | Returns the numbers of indexes in the indexed set. |
| -(NSUInteger) firstIndex | Returns the first index in the set or NSNotFound if the set is empty. |
| -(NSUInteger) indexLessThanIndex: idx | Returns the closest index in the set less than idx or NSNotFound if none is less than idx (see also indexLessThanOrEqualToIndex:, indexGreaterThanIndex:, and indexGreaterThanOrEqualToIndex:). |
| -(NSUInteger) lastIndex | Gives the last index in the set or NSNotFound if the set is empty. |
| -(NSIndexSet *) indexesPassingTest: (BOOL (^) (NSUInteger idx, BOOL *stop) block | Block is applied to each element in the set. Return YES to have idx added to the resultant NSIndexSet, NO otherwise. Set the variable pointed to by stop to YES to end processing. |

## Exercises

- 1. Look up the NSDate class in your documentation. Then add a new category to NSDate called ElapsedDays. In that new category, add a method based on the following method declaration:
  - Click here to view code image
  - `-(unsigned long) elapsedDays: (NSDate *) theDate;`
  - Have the new method return the number of elapsed days between the receiver and the argument to the method. Write a test program to test your new method.

- 2. Modify the lookup: method developed in this chapter for the AddressBook class so that partial matches of a name can be made. The message expression [myBook lookup: @"steve"] should match an entry that contains the string steve anywhere within the name.

- 3. Using the result from Exercise 2, modify the lookup: method to search the address book for all matches. Have the method return an array of all such matching address cards, or nil if no match is made. (Note that the example presented at the end of this chapter returns an NSIndexSet result, but we want an array of AddressCards here.)

- 4. Add new fields of your choice to the AddressCard class. Some suggestions are separating the name field into first and last name fields, and adding address (perhaps with separate state,

- 5. After completing Exercise 4, modify the `lookup:` method from Exercise 3 to perform a search on all the fields of an address card. Can you think of a way to design your `AddressCard` and `AddressBook` classes so that the latter does not have to know all the fields stored in the former?

- 6. Add the method `removeName:` to the `AddressBook` class to remove someone from the address book given this declaration for the method:

  Click here to view code image

  `-(BOOL) removeName: (NSString *) theName;`

  Use the `lookup:` method developed in Exercise 3. If the name is not found or if multiple entries exist, have the method return NO. If the person is successfully removed, have it return YES.

- 7. Using the `Fraction` class defined in Part I, “The Objective-C Language,” set up an array of fractions with some arbitrary values. Add a description method for your `Fraction` class as described in the text. Then use three different techniques to display the values of your fractions: 1) a regular for loop, 2) fast enumeration, and finally, 3) just using %@.

- 8. Using the `Fraction` class defined in Part I, set up a mutable array of fractions with arbitrary values. Then sort the array using the `sortUsingSelector:` method from the `NSMutableArray` class. Add a `Comparison` category to the `Fraction` class and implement your comparison method in that category.

- 9. Define three new classes, called `Song`, `Playlist`, and `MusicCollection`. A `Song` object will contain information about a particular song, such as its title, artist, album, and playing time. A `Playlist` object will contain the name of the playlist and a collection of songs. A `MusicCollection` object will contain a collection of playlists, including a special master playlist called `library` that contains every song in the collection. Define these three classes and write methods to do the following:

  Create a `Song` object and set its information.

  Create a `Playlist` object, and add songs to and remove songs from a playlist. A new song should be added to the master playlist if it’s not already there. Make sure that if a song is removed from the master playlist, it is removed from all playlists in the music collection as well.

  Create a `MusicCollection` object, and add playlists to and remove playlists from the collection.

  Search and display the information about any song, any playlist, or the entire music collection.

