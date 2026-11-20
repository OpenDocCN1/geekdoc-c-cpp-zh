
```
var name = "Skip Tastic"
function sayYourName() {
    console.log(name);
}
    return sayYourName;
}
var yourName = nameClosure()
yourName()
```

When nameClosure is called, it returns sayYourName and therefore is the inner function itself. Now you have a reference to the inner function sayYourName. The inner function has a reference to the local variable name even though init has been called and passed. So when you call the variable you set as yourName, you get the console to log the local variable. This is actually similar to summoning the dead. Try this example:

- 1. Open Google Chrome.
- 2. On any tab, right-click the screen and click Inspect Element.
- 3. When the developer tools open, choose the Console tab, which is like a dumbed-down JavaScript playground.
- 4. Type in the preceding JavaScript code.

You could write this same example in Swift. Here’s how:

Click here to view code image

```
func nameClosure() -> () -> () {
    var name = "Skip Tastic"
    func sayYourName() {
        print(name)
    }
    return sayYourName
}
var yourName = nameClosure()
yourName()
```

You can see that this code is almost exactly the same as the JavaScript code. One change is that you replace function with func. In Swift, you have to be a little more specific if you are going to return a function. You need to tell Swift that this function returns its own function. Because functions on their own have types, you need to return a function that returns Void. The way you express a function that returns nothing or Void is to say that the function returns an empty tuple, which is essentially void. So the type of return value of nameClosure is () -> (). This is because sayYourName does not return anything.

In the end, you will see that the Swift code prints out the result of the local variable, as promised. This is good because after you understand closures, you can apply them to any language. Swift happens to be a great place to learn closures, and the excitement doesn’t stop with what you’ve seen so far. In fact, it goes so much further that I think your mind will be blown by the end of the chapter.

## How Closures Work and Why They're Awesome

Swift defines a closure syntax that is different from the regular function syntax. This syntax allows you to do a couple things: It allows you to infer the type of the object from the context, and it allows you to return a value without actually writing `return`. There are several ways to write closures in Swift, and some of them take very little code. If you are used to replacing or rewriting Objective-C syntax, you may have seen blocks as the last parameter of a function. Swift allows you to write closures outside functions when they are the last parameters. This gives you a nice, clean-looking syntax.

Let's take a look at the `sort` function in Swift. For this example, you are going to pass two parameters to the `sort` function. The first is an `inout` parameter of the array you would like to sort. The second parameter is the function you would like to use to sort the array. The function must take two `String`s as parameters and return a `Bool`. You will check whether each string is less than the other string in order to sort the string alphabetically. (When you compare two strings with a less-than or greater-than operator, Swift sorts strings alphabetically in either a reverse or a forward direction.) The following code sorts the array alphabetically:

Click here to view code image

```
var names = ["john","sam","zed","bob","harry","noa"]
func alphabetical(s1:String,s2:String) -> Bool {
    return s1 < s2
}
names.sort(alphabetical)
```

The `sort` function takes each of the strings in the array, one at a time, and compares them to each other by running them through the function. Notice that there is a global function to do the sorting. You pass this function into `sort`. We talked previously about the type of a function. In this case, the function is of type `(s1: String, s2: String) -> Bool`. You can find this out by three-finger-clicking the function name. If you three-finger-click the `sort` function, you see what it needs in order to work: `func sort<T>(inout array: [T], predicate: (T, T) -> Bool)`. This syntax may look a little foreign at this point because we haven't covered anything like it. This is the syntax for generics, which you'll learn about in [Chapter 9, “Becoming Flexible: Generics.”](https://example.com/chapter9). You can think of the `T` as standing for anything you want. It could be a `String`, an `Int`, a car, a cat, or whatever. So the `sort` function takes an `inout` array with any type in it. It also takes a function/closure that has two parameters of the same type and then returns a `Bool`. Note that `T` is different from `AnyObject`. Whereas `AnyObject` can be a `String` or an `Int`, `T` must be of one type. Using `T` is like saying you don't know the type yet but we will choose it later. Using `AnyObject` allows you to have a mix of a bunch of types.

## The Closure Syntax

You can rewrite that last alphabetical function to be an inline closure. It would look like this:

Click here to view code image

```
var alphabetical = {(s1:String, s2:String) -> Bool in s1 < s2}
```

You remove the `func` keyword and the name of the function. You put the whole thing in some curly brackets, put the actual content after the word `in`, and remove the keyword `return`. The closure knows that it should return stuff. The closure by itself doesn’t do much. You need to either save it to a variable or pass it directly into the `sort` function. Notice how it still matches the signature of the previous function you used. It takes two `String`s and returns a `Bool`. Now you can pass this into the `sort` function:

[Click here to view code image]()

```
sort(&names, {(s1:String, s2:String) -> Bool in s1 < s2})
```

What is so cool about this is that you can define a whole reusable functionality within the `sort` function itself. The `sort` function does not have to go anywhere else to get the closure it will use to sort the array.

### Inferring Using Context

The `sort` function must take an array and a function with a specific signature. In the example we’ve been working with, the function must take two parameters that are `String`s. You cannot use any other types in this case. You and I know this, and Swift does, too. You can shorten the closure syntax because you know that `s1` and `s2` are `String`s. You can also shorten the closure because you know that the return type must be a `Bool`. Who the heck needs to write a return type when you already know it must be a `Bool`? Here is a shorter closure you can pass to the `sort` function:

[Click here to view code image]()

```
names = names.sort({s1, s2 in s1 < s2})
```

Now you have a much shorter, easier closure. Let’s review what has happened so far: You first took a regular old function and passed it to the `sort`. Then you rewrote the function as a closure and passed it to the `sort`. Then you realized you didn’t need to do any typing because Swift can infer types from the context. So you rewrote the closure by removing the types and parentheses. Notice that you never had to write the `return` keyword because it is also inferred.

### Arguments Have a Shorthand, Too

As it turns out, you don’t even have to declare `s1` and `s2` as the parameters. You can use a special syntax to get the `n`th parameter. You can write `$0` to get the first parameter and `$1` to get the second parameter and so on. Now the closure gets even shorter because you no longer need to declare the names of parameters. You can pass the closure to `sort` like so:

[Click here to view code image]()

```
names = names.sort({$0 < $1})
```

You are able to write this because of all the things mentioned before plus the fact that you don’t have to declare parameters if you use a special argument shorthand. Why declare something that does not need to be declared? You don’t need the `return` keyword, and you don’t need to declare a type for the parameters because it is inferred. This closure
