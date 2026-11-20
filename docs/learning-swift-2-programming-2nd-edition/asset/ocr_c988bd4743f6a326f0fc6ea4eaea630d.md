# for Loops

At its most basic, a for loop allows you to execute code over and over again. This is also called “looping.” How many times the code gets executed is up to you (maybe infinitely). In the Swift language, there are two distinct types of for loops to consider. There is the traditional for-condition-increment loop, and there is the for-in loop. for-in is often associated with a process known as fast enumeration—a simplified syntax that makes it easier to run specific code for every item. for-in loops give you far less code to write and maintain than your typical C for loops.

# for-condition-increment Loops

You use a for-condition-increment loop to run code repeatedly until a condition is met. On each loop, you typically increment a counter until the counter reaches the desired value. You can also decrement the counter until it drops to a certain value, but that is less common. The basic syntax of this type of loop in Swift looks something like:

Click here to view code image

```
for initialization; conditional expression; increment {
    statement
}
```

As in Objective-C and C, in Swift you use semicolons to separate the different components of the for loop. However, Swift doesn’t group these components into parentheses. Aside from this slight syntactic difference, for loops in Swift function as they would in any C language.

Here's a simple example of a for-condition-increment loop that simply prints Hello a few times:

Click here to view code image

```
for var i = 0; i < 5; ++i {
    print("Hello there number \(i)")
}
// Hello there number 0
// Hello there number 1
// Hello there number 2
// Hello there number 3
// Hello there number 4
```

This is fairly straightforward, but notice the following:

+   - Variables or constants declared in the initialization expression only exist within the scope of the loop. If you need to access these values outside the scope of the for loop, then the variable must be declared prior to entering the loop, like this:
+   
+      var i = 0
+      for i; i < 5; ++i { ...

+   - If you're coming from another language, particularly Objective-C, you will notice that the last example uses ++i instead of i++. Using ++i increments i before returning its value, whereas using i++ increments i after returning its value. Although this won’t make much of a difference in the earlier example, Apple specifically suggests that you use the ++i implementation unless the behavior of