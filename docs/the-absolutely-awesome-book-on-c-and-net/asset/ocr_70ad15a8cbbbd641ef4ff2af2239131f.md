```
Range range = 1..5;
```

The starting index of a range is inclusive, and the ending index is exclusive. Alternatively, the ending can be specified as an offset from the end:

```
Range range = 1..^1;
```

The new type can be used as indexer for arrays. Both ranges specified above will give the same result when used with the following snippet of code:

```
var array = new[] { 0, 1, 2, 3, 4, 5 };
var subArray = array[range];
```

```
Assert.AreEqual(new int[] { 1, 2, 3, 4 }, subArray);
```

Open-ended ranges are supported as well:

```
Assert.AreEqual(new int[] { 1, 2, 3, 4, 5 }, array[1..]);
Assert.AreEqual(new int[] { 0, 1, 2, 3, 4 }, array[..^1]);
```

The syntax for specifying offset from the end is not limited to ranges. It can also be used to specify an index, again as an offset:

+   from the start:

```
Index index = 5;
```

+   or from the end:

```
Index index = ^1;
```

When used as an indexer for arrays, the value at the given offset will be returned. Both the indices shown above specify the same value in the following array:

```
var array = new[] { 0, 1, 2, 3, 4, 5 };
Assert.AreEqual(5, array[index]);
```

There's no need to add additional indexers for the new Range and Index types to make existing types usable with the new syntax. The compiler implicitly adds support for the new indexers to the types which already have the following members: