You don't have to write animations: explicitly with the trailing version because Swift automatically knows that animations is the last parameter and it is a closure. This makes your code cleaner because you don't have to keep track of the closing parentheses, and it also means less writing for you. Furthermore, in certain situations, you can even do away with the parentheses. If the closure is the function's only argument, you need not include the parentheses at all. For example, say that you have a function like this that takes only one argument:

Click here to view code image

```
```swift
func gimmeAClosure(yumClosures: () -> ()) {
    //some good stuff goes here
}
```
```

Then when you call this function, you don't need to include the parentheses at all:

```
```swift
gimmeAClosure {
    //some closure stuff
}
```
```

# ## Note

This is superconvenient but it could have been potentially confusing if you had never read that you can call functions and pass in closures without parentheses. If you had run into this syntax while examining someone's code, you might have found yourself a tad confused.

# ## Summary

In this chapter you have learned how closures work—how they “enclose” values in their context. You have learned that Swift provides specific closure syntax for writing them. Closures in the wild can be confusing if you aren’t used to all the syntactic possibilities. In this chapter you have learned pretty much everything you might wind up running into.

Often when learning a new language, you find yourself trying to relate bits and pieces to other languages you already know. When converting Objective-C to Swift (which you’re sure to do often), you’ll notice that you can directly replace blocks with closures. When replacing them, you often have multiple syntax choices that can make your writing even shorter.