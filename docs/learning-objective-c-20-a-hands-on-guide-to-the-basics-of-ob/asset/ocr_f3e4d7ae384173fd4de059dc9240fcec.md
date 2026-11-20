```
// Add some entries
[favoriteFruits setObject: @"Orange" forKey: @"FavoriteCitrusFruit"];
[favoriteFruits setObject: @"Apple" forKey: @"FavoritePieFruit"];
[favoriteFruits setObject: @"Blueberry" forKey: @"FavoriteBerry"];

NSLog(@"Favorite fruits are: %@", favoriteFruits);

// Replace an entry
[favoriteFruits setObject: @"Raspberry" forKey: @"FavoriteBerry"];

NSLog(@"Favorite fruits are: %@", favoriteFruits );

// Retrieve an entry by key
id pieFruit = [favoriteFruits objectForKey: @"FavoritePieFruit"];

NSLog(@"Favorite pie fruit is: %@", pieFruit );
```

The result of running the preceding example is:

```
Favorite fruits are = {
    FavoriteBerry = Blueberry;
    FavoriteCitrusFruit = Orange;
    FavoritePieFruit = Apple;
}
Favorite fruits are = {
    FavoriteBerry = Raspberry;
    FavoriteCitrusFruit = Orange;
    FavoritePieFruit = Apple;
}
Favorite pie fruit is: Apple
```

The argument to the convenience constructor dictionaryWithCapacity just specifies the dictionary’s initial capacity. An NSMutableDictionary will automatically grow to the required size as entries are added.

The method setObject:forKey: is used to add entries to a mutable dictionary. A key can only be used once in a given dictionary. If you add an entry using a key that is already used in the dictionary, the original value associated with the key is replaced with the new value. In the preceding example, reusing the key "FavoriteBerry" causes the value @"Blueberry" to be replaced with @"Raspberry".

The method objectForKey: is used to retrieve the values from an NSDictionary or NSMutableDictionary. If there is no entry corresponding to the key supplied as the argument, the method returns nil.

Values are sent a retain message when they are added to a dictionary, but the corresponding key is copied, not sent a retain message. Both the key (the dictionary’s copy, not the original) and the value are sent a release message when an entry is removed or the dictionary is released. As with NSMutableArray, if you want to use an object that