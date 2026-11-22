This defines a block that takes an integer parameter, x, and returns that value multiplied by two. Aside from the caret (^), this resembles a normal function: it has a parameter list in parentheses, an instruction block enclosed in curly braces, and an (optional) return value. In C#, this is written as:

```
x => x * 2;
```

But, blocks aren't limited to simple expressions—they can contain an arbitrary number of statements, just like a function. For example, you can add an NSLog() call before returning a value:

```
^(int x) {
    NSLog(@"About to multiply %i by 2.", x);
    return x * 2;
};
```

# Parameter-less Blocks

If your block doesn't take any parameters, you can omit the parameter list altogether:

```
^ {
    NSLog(@"This is a pretty contrived block.");
    NSLog(@"It just outputs these two messages.");
};
```

# Using Blocks as Callbacks

On its own, a block isn't all that useful. Typically, you'll pass them to another method as a callback function. This is a very powerful language feature, as it lets you treat functionality as a parameter, rather than being limited to data. You can pass a block to a method as you would any other literal value:

```
[anObject doSomethingWithBlock:^(int x) {
    NSLog(@"Multiplying %i by two");
    return x * 2;
}];
```

The doSomethingWithBlock: implementation can run the block just like it would run a function, which opens the door to a lot of new organizational paradigms.

As a more practical example, let's take a look at the sortUsingComparator: method defined by NSMutableArray. This provides the exact same functionality as the sortedArrayUsingFunction: method we used in the Data Types chapter, except you define the sort algorithm in a block instead of a full-fledged function: