# # 7. Creating Your Own Syntax: Subscripts and Advanced Operators

Swift is such a powerful language that it allows you to create your own new full-fledged language. You will hear people talk about writing functional Swift and writing jQuery-like Swift. It is great to have such flexibility. With Swift you can take an existing syntax and apply it to other things. For example, subscripts allow you to provide functionality to the square-brackets notation. What you do with that square-brackets notation is up to you. You can provide subscripts for enumerations, structures, and classes. You can use subscripts to query a class to get some sort of information back.

You probably know subscripts from arrays and dictionaries. You use subscripts to access members of an array by using the square-brackets notation (for example, myArray[5] to get the sixth element of an array). You use the square-brackets notation in dictionaries as well to access values by their key. In both arrays and dictionaries, this implementation is written using subscripts. You can prove this by looking at the Swift source code. I’ll show you how to do that in a second.

With advanced operators, you have the ability to program on the bit and byte levels. Swift gives you basic operators as well as advanced operators—operators like the bitwise AND operator, which combines the bits of two numbers.

I combined subscripts and advanced operators in one chapter because Swift allows you to write your own custom operators. This is obviously all a part of the master plan to describe your own custom language syntax. Often it’s important to define your own custom operators in your custom classes, structs, and enums. Think of the custom Car class you have been using in other chapters. How would you add two cars together with the standard + operator? One thing is for sure: Swift doesn’t know how to add two cars together for you. You have to tell Swift how to do this. And to do that, you need to define your own custom syntax for writing Swift.

# ## Writing Your First Subscript

To create a subscript, you use the keyword `subscript` in your class, struct, or enum. A basic subscript looks like this:

+   [Click here to view code image]

```
class Hand {
    let fingers = ["thumb","index","middle","ring","pinky"]
    subscript(i:Int) -> String{
        return fingers[i]
    }
}

let hand = Hand()
print("I had to use my \(hand[2]) finger on the way into work today.")
```

Here you are creating a class called Hand, which has five fingers. You can access each finger by index. After you create a new instance of hand, you can access the thumb by using hand[0]. This directly accesses the fingers array. You can read and write to