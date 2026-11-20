# Adding an Object to an NSMutableArray

Adding an object to an NSMutableArray lengthens the array by one. You can only insert objects in the existing range of indices or add them at the end of the array. You can’t add an object at an arbitrary index.

If you try the following:

```
NSMutableArray *mutableFruitBasket =
[NSMutableArray arrayWithObjects:
@"Apple", @"Orange", @"Banana", nil];
```

```
[mutableFruitBasket insertObject: @"Kiwi" atIndex: 6];
```

you will get an out of bounds error just like the previous example.

If you insert an object in the middle of an array, all the objects at the insertion index and above move over by one:

```
NSMutableArray *mutableFruitBasket =
[NSMutableArray arrayWithObjects:
@"Apple", @"Orange", @"Banana", nil];
```

```
NSLog( @"Fruit basket before adding kiwi: %@, mutableFruitBasket );
```

```
[mutableFruitBasket insertObject: @"Kiwi" atIndex: 1];
```

```
NSLog( @"Fruit basket after adding kiwi: %@, mutableFruitBasket );
```

The result of the previous code is:

```
Fruit basket before adding kiwi: (
Apple,
Orange,
Banana
)
```

```
Fruit basket after adding kiwi: (
Apple,
Kiwi,
Orange,
Banana
)
```

Similarly, if you remove an object from a mutable array, all the objects at indices higher than the index of the removed object move over by one to fill in the hole. The length of the array decreases by one.

# Memory Management for Objects in an NSArray

Objects are sent a retain message when they are added to an NSArray, and they are sent a release message when they are removed or when the array is deallocated. This means you have to be careful when you intend to use an object that you have removed