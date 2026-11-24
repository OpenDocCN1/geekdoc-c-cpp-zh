The print method uses the fast enumeration technique previously described to retrieve each element from the set. You also defined a macro called `INT2OBJ` to create an object from an integer value. This enables you to make your program more concise and saves some unnecessary typing. Of course, your `print` method is not that general because it works only with sets that have integer members in them. But it's a good reminder here of how to add methods to a class through a category. (Note that the C library's `print` routine is used in the `print` method to display the elements of each set on a single line.)

`setWithObjects:` creates a new set from a `nil`-terminated list of objects. After creating three sets, the program displays the first two using your new `print` method. The `isEqualToSet:` method then tests whether `set1` is equal to `set2`—it isn't.

The `containsObject:` method sees first whether the integer 1 is in `set1` and then whether it is in `set2`. The Boolean values the method returns verify that it is in the first set, not the second.

The program next uses the `addObject:` and `removeObject:` methods to add and remove 4 and 10 from `set1`, respectively. Displaying the contents of the set verifies that the operations were successful.

You can use the `intersect:` and `union:` methods to calculate the intersection and union of two sets. In both cases, the result of the operation replaces the receiver of the message.

The Foundation framework also provides a class called `NSCountedSet`. These sets can represent more than one occurrence of the same object; however, instead of the object appearing multiple times in the set, a count of the number of times is maintained. So the first time an object is added to the set, its count is 1. Subsequently adding the object to the set increments the count, whereas removing the object from the set decrements the count. If it reaches zero, the actual object itself is removed from the set. The `countForObject:` retrieves the count for a specified object in a set.

One application for a counted set might be a word counter application. Each time a word is found in some text, it can be added to the counted set. When the scan of the text is complete, each word can be retrieved from the set along with its count, which indicates the number of times the word appeared in the text.

We have just shown some basic operations with sets. Tables 15.9 and 15.10 summarize commonly used methods for working with immutable and mutable sets, respectively. Because `NSMutableSet` is a subclass of `NSSet`, it inherits its methods.

In Tables 15.9 and 15.10, `obj1`, `obj2`, and `obj2` are any objects; `nset` is an `NSSet` or `NSMutableSet` object; and `size` is an `NSUInteger` integer.

* A more general method could invoke each object's `description` method for displaying each member of the set. That would allow sets containing any types of objects to be displayed in a readable format. Also note that you can display the contents of any collection with a single call to `NSLog`, using the "print object" format characters "@".