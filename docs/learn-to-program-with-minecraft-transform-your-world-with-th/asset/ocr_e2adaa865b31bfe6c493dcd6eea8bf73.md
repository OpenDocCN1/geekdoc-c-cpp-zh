Let's start with our three-dimensional diamond cube list:

```
cube = [[[57, 57, 57, 57],
 [57, 0, 0, 57],
 [57, 0, 0, 57],
 [57, 57, 57, 57]],
 #
 [[57, 0, 0, 57],
 [0, 0, 0, 0],
 [0, 0, 0, 0],
 [57, 0, 0, 57]],
 #
 [[57, 0, 0, 57],
 [0, 0, 0, 0],
 [0, 0, 0, 0],
 [57, 0, 0, 57]],
 #
 [[57, 57, 57, 57],
 [57, 0, 0, 57],
 [57, 0, 0, 57],
 [57, 57, 57, 57]]]
```

I want to change the bottom-left block on the front of my cube to gold. First I need to access the index of the cube list that contains the front of the cube, which is 0. So the first part of the expression will look like this:

```
cube[0]
```

If I printed the value of this expression, I would get the following output (which I've formatted to make it easier to read):

```
[[57, 57, 57, 57],
 [57, 0, 0, 57],
 [57, 0, 0, 57],
 [57, 57, 57, 57]]
```

This two-dimensional list represents the front of the cube. Next, I want to access the bottom row, which is index 3. So I add [3] to my expression:

```
cube[0][3]
```

If I printed the list stored at this position, I would get the following:

```
[57, 57, 57, 57]
```

Finally, I want to access the leftmost block in the row, which is index 3. So the final expression to change the bottom-left block to a gold block looks like this:

```
cube[0][3][3] = 41
```