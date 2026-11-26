definition can be used for several blocks. The previous declaration can become a `typedef` as follows:

```
typedef float(^MyBlockType)(int, float);
```

To create a variable, use the `typedef` just as you ordinarily would, and provide the code for the block:

```
MyBlockType myBlock = ^(int myInt, float myDivisor) {
    return myInt / myDivisor;
};
```

# Using a Block Variable

Use a block variable just as you would a function:

```
float myFloat = myBlock(17, 2.0);
```

# Make a Block from a Callback Function

Using the callback function example from the previous section, you can convert it into block syntax using the following steps:

+   1. Create a `typedef` for the block. This is similar to the `typedef` for a function pointer, but it is introduced by a `^`.

```
typedef float(^TypeDefBlock)(int, float);
```

> TIP Note that this code is simplified for the sake of example. Following the name of the block, the pair of parentheses can contain a list of arguments to the block that you can fill in when you use the block. If there are no arguments, use void.

+   2. Create a function that uses that `typedef` to declare a block for a function that can be passed in at runtime:

```
TypeDefBlock myBlock = ^(int myInt, float myDivisor) {
    return myInt / myDivisor;
};
```

This definition of the block can reference variables in scope at the time the block is created with this code. They are evaluated and placed into the block as read-only values, but they are available to you as the block executes.