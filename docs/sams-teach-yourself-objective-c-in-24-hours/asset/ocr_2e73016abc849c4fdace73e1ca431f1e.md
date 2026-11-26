TIP
If you convert each line to an object, chances are you will be storing them in a collection.
▶ Based on your evaluation, you may stop the enumeration.

# NSArray enumerateObjectsUsingBlock:

This method starts from the beginning of the array and continues with each item until it reaches the end or until you set the block variable stop to YES.

Note that you get each object in turn back in obj; you also get its index in idx. Based on either value (or something else entirely), you can stop the enumeration.

```
- (void)enumerateObjectsUsingBlock:(void (^)(id obj, NSUInteger idx, BOOL *stop)){...}
```

Listing 20.1 shows an example of how you would use that method on an array called myArray:

# LISTING 20.1 Using enumerateObjectsUsingBlock:

```
[myArray enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
do something with obj and/or idx
if (someTest)
{stop = YES;}
}];
```

# NSSet enumerateObjectsUsingBlock:

Sets are not ordered, so if you compare the NSSet method with the NSArray method, you will see that the index is not returned or set:

```
- (void)enumerateObjectsUsingBlock:(void (^)(id obj, BOOL *stop)) { ... }
```

# NSDictionary enumerateKeysAndObjectsUsingBlock:

Dictionaries are not ordered, but for each value there is a key. Thus, the basic enumeration method for NSDictionary looks a bit like the method for NSArray, returning a value and a key for NSDictionary compared with a value and an index for NSArray:

```
- (void)enumerateKeysAndObjectsUsingBlock:(void (^)(id key, id obj, BOOL *stop)) { ... }
```