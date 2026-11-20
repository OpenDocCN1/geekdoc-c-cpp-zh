

```swift
import Foundation

let city = "Boston"
let trainName = "the Red Line"

var subwayStops = [
    // Stop name and busyness on a scale of 1-10
    ("Harvard Square", 6),
    ("Kendall / MIT", 5),
    ("Central Square", 7),
    ("Charles MGH", 4),
    ("Park Street", 10)
]

var passengers = 0

for i in 0..<subwayStops.count {
    var (stopName, busyness) = subwayStops[i]
    // New passengers boarding the train
    var board:Int

    switch (busyness) {
    case 1...4: board = 15
    case 5...7: board = 30
    case 7...9: board = 45
    case 10: board = 50
    default: board = 0
    }

    // Some passengers may leave the train at each stop
    let randomNumber = Int(arc4random_uniform(UInt32(passengers)))

    //Ensure that passengers never becomes negative
    if randomNumber < passengers {
        passengers -= randomNumber
        print("\(randomNumber) leave the train")
    }

    passengers += board
    print("\(board) new passengers board at \(stopName)")
    print("\(passengers) passengers current on board")
}

print("A total of \(passengers) passengers were left on \(trainName) in \(city)")
```

You can paste this code directly into the playground so you can step through it:

- Line 3: You create a city constant (Boston, in this case).
- Line 4: You create a train name constant.
- Lines 6-13: You create the subway stops array. This is of type `[ (String, Int) ]`, which means an array of tuples in which the tuples are of types `String` and `Int`.

### Note

For bonus points, make the array into an array of named tuples or reimplement it as a dictionary.

- Line 15: You specify the current number of passengers.
- Line 17: This is the main game loop, which loops from 0 to the number of subway stops.
- Line 18: You grab values out of the tuples smoothly and simultaneously.
- Line 22: You specify a `switch` with ranges, based on the busyness of the current stop.
- Lines 23–26: If the busyness level is between x and y, you board z number of people.
- Line 27: You need a default because the `switch` is not exhaustive. Your passengers might be exhausted, though.
- Line 31: You choose a random number of passengers between 0 and the number of passengers currently on the train to leave the train at each stop.
- Line 34: You have to make sure `randomNumber` is less than the current number of passengers. You make those people leave the train.
- Line 39: You choose the number of passengers to board from the `switch` statement.
- Line 40: You print the number of new passengers.
- Line 41: You print the number on board.
- Line 44: You finish the game with the total number of passengers left on board.

### Summary

With arrays and dictionaries you are able to store data in many different ways. They are like the tools in a carpenter's kit. Arrays and dictionaries are an essential asset to successful Swift programming. Swift has given us multiple ways of accessing, adding, and removing items from these collections. The ways in which you can use collections is up to you, and you will find there are many different uses for them.

## 3. Making Things Happen: Functions

This chapter discusses functions. You will find that Swift functions are based on a similar implementations of functions in other languages like. Swift functions provide you with lots of flexibility to create parameters that are both “internal” and “external,” which jibes well with Objective-C. Internal and external parameters allow you to have functions that are easy to read. You’ll be able to quickly read the name of a function and know exactly what it does. This is one excellent feature of Objective-C that has made its way into Swift.

A function itself can also be passed as a parameter of another function, also known as anonymous functions. This makes it easy to pass parameters around to different contexts. Functions can contain other functions; these are called _closures_ and are discussed in Chapter 6, “Reusable Code: Closures.” Closures and functions go hand in hand.

A function groups commonly used code together so that it can be reused as many times as is needed. Say that you have a game in which a character jumps in the air, which is a supercommon functionality in a game. You would need to write the code to make the character jump. Jumping in games gets rather complicated, and you wouldn’t want to rewrite that code every time you wanted the character to jump; handling the jumping character that way would be messy and error prone. Instead, you could create a function to wrap all that jumping code into a nice little package of goodness. Then, instead of writing all that code again, you could just use your `jump()` function. This is like using a real-life button press to make something work. That button connects to all the functionality contained within the component you’re activating. You don’t necessarily have to know how it works; you just know that pressing the button will make it work.

When you think about writing Swift code, you have to realize that there is a lot of functionality that just works. You may never know how it was written or how many lines of code it took to write it. You just know that when you call it, it will work.

For example, calling `countElements` on the string "Hi" returns 2, which is the number of characters in the string. You didn’t have to write that function. It came with Swift. With Swift, you can write your own functions and then forget how you made them work. After you’ve written `jump()`, you can call it to have your character jump.

### Defining Functions

In Swift, a function is made up of three components: a name, parameters, and a return type. The syntax for this type of declaration is as follows:

Click here to view code image

```
func functionName(parameterName: parameterType) -> returnType {
    //code
}
```

This syntax is very different from Objective-C method declarations. However, if you have ever used JavaScript, Python, C, or many other languages, then this syntax will be pretty familiar. You will find that although the structure of functions is different, there are parts that make it compatible with Objective-C.

Let's look at some examples, starting with a function that takes no arguments and has no return values:

```
func sayHello() {
    print("Hello!")
}
```

Here you write the keyword func and then name the function sayHello. You use () to house parameters when you need them; for now, you can leave these parentheses empty. You use curly brackets to contain the code that needs to run when the function is called. To call this function, you simply use its name followed by parentheses. You would call sayHello like this:

```
sayHello()
```

This is about as basic a function as you can create. You can go a step further and add an argument that allows the function to “say hello” to a specific person. To do that, you need to allow the function to take a single argument of type String that represents a name. That type of declaration might look like this:

Click here to view code image

```
func sayHello(name: String) {
    print("Hello, \(name)!)"
}
```

Now you've added a parameter to the function. That parameter is of type String and is called name.

### Note

If you’re following along in your own playground, it isn’t necessary to overwrite your old implementation of sayHello. The type inference in Swift allows you to differentiate between your different declarations of sayHello based on the arguments. This means that if you call this, Swift will infer that you are looking for sayHello with no arguments:

```
sayHello()
// Hello!
```

If, however, you add an argument of type String to the function call, like this, Swift will now infer that you’re looking for the implementation of sayHello that takes one argument of type String:

```
sayHello("Skip")
// Hello, Skip!
```

As long as the argument types, the return types, or both are different, declaring functions with the same name will not cause issues with the compiler. You can actually have multiple functions with the same name sitting in the same file, so you shouldn’t erase your other functions.

Next, you’ll create another implementation of your sayHello function that says “hello” to someone a certain number of times. This will give you a chance to look at how to declare a function with multiple parameters:

