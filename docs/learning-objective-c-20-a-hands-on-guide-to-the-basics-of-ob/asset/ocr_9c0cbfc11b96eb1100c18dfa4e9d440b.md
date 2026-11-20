The following example reuses the code from the previous section, but it has been rewritten using a while loop:

```
NSMutableArray *displayList = ... // Array of graphic objects to draw
GraphicObject *graphicObject;

NSEnumerator *myEnumerator = [displayList objectEnumerator];

while ( graphicObject = [myEnumerator nextObject] )
{
    [graphicObject draw];
}
```

The truth value of the assignment expression (note the single =) in the parentheses is the value of graphicObject. Each time through the loop, the return value of nextObject is assigned to graphicObject and then graphicObject is tested to see if it evaluates to true or false. If nextObject returns an object, graphicObject is some non-nil value that counts as true. The body of the loop is executed. When the collection is exhausted, nextObject returns nil. The truth value of graphicObject is then false (remember, nil is just an alias for 0) and the loop ends.

At this point, the enumerator object is depleted. If you want to loop over the collection again, you must obtain a fresh NSEnumerator object before beginning the second loop:

```
myEnumerator = [displayList objectEnumerator];
```

The enumerator for arrays enumerates the array’s objects in order. The order of enumeration for sets and dictionaries is unspecified. Some collection classes also have specialized enumerators: NSArray provides reverseObjectEnumerator, which goes through the array backwards, starting with the object at the highest index. NSDictionary provides keyEnumerator, which iterates over the set of keys used for the dictionary rather than over the objects the dictionary contains.

# Modifying a Mutable Collection While Enumerating

It is not safe to modify (add or remove objects) a mutable collection that is being enumerated. The results may be unpredictable. There are two ways to work around this problem:

+   - Obtain a new array that contains all the objects in the collection and enumerate the new array while modifying the original collection.
+   - Enumerate the collection and create a list of the required changes. When you are finished enumerating the collection, you can proceed and make your changes.

Assume that a GraphicObject class implements an isBitmap method that tells whether the receiver is a bitmap graphic. Here is how you would remove all the bitmap graphics from an array displayList by enumerating a copy of displayList: