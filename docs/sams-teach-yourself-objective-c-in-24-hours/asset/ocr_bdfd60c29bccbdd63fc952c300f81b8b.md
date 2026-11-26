# Arrays

In Objective-C, arrays are frequently declared with the Core Foundation opaque CFArray reference. More often, arrays are used as one of the collection objects (NSArray, NSSet, and NSDictionary).

# Control Structures

As in most other programming languages, control passes from one statement to the next one. Functions or methods can be called; they might return a value that is used in a subsequent statement. In common with other object-oriented languages, long sequences of step-by-step code ("spaghetti code") are frowned on. Anything that organizes the control structure makes the code more maintainable. Three basic control structures (other than function and method calling) are used extensively.

# if Statements

Here is a typical use of an if statement.

```
if (someConditionIsTrue ) {
    return (YES);
} else {
    return (NO);
}
```

# switch Statements

For many people, omitting the break at the end of each case is a very common error.

```
switch(type) {
    case oneCase:
        doSomething();
        break;
    case anotherCase:
        doSomethingElse();
        break;
}
```