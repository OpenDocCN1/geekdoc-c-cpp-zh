
```
}
setCurrentPoint()
func moveForward() -> Bool {
    if currentPoint.1 - 1 < 0 {
        print("Off Stage")
        return false
    }
    if isWall(currentPoint.0,currentPoint.1 - 1) {
        print("Hit Wall")
        return false
    }
    currentPoint.1 -= 1
    if isWin(currentPoint.0,currentPoint.1) {
        print("You Won!")
    }
    return true
}
func moveBack() -> Bool {
    if currentPoint.1 + 1 > map.count - 1 {
        print("Off Stage")
        return false
    }
    if isWall(currentPoint.0,currentPoint.1 + 1) {
        print("Hit Wall")
        return false
    }
    currentPoint.1 += 1
    if isWin(currentPoint.0,currentPoint.1) {
        print("You Won!")
    }
    return true
}
func moveLeft() -> Bool {
    if currentPoint.0 - 1 < 0 {
        return false
    }
    if isWall(currentPoint.0 - 1,currentPoint.1) {
        print("Hit Wall")
        return false
    }
    currentPoint.0 -= 1
    if isWin(currentPoint.0,currentPoint.1) {
        print("You Won!")
    }
    return true
}
func moveRight() -> Bool {
    if currentPoint.0 + 1 > map.count - 1 {
        print("Off Stage")
        return false
    }
    if isWall(currentPoint.0 + 1,currentPoint.1) {
        print("Hit Wall")
        return false
    }
    currentPoint.0 += 1
    return true
}

func isWall(spot: (Int, Int)) -> Bool {
    if map[spot.0][spot.1] == 1 {
        return true
    }
    return false
}

func isWin(spot: (Int, Int)) -> Bool {
    print(spot)
    print(map[spot.0][spot.1])
    if map[spot.0][spot.1] == 2 {
        return true
    }
    return false
}

moveLeft()
moveLeft()
moveLeft()
moveLeft()
moveBack()
moveBack()
moveBack()
moveBack()
```

This is a map game. This game allows the user to navigate through the map by using function calls. The goal is to find the secret present (the number 2). If the player combines the right moves in the move function, he or she can find the secret present. Your current status will read out in the console log.

Let's step through this code:

- You have a multidimensional array map, which is an array within an array.
- The function setCurrentPoint finds the 3, which is the starting point, and sets it as the current point.
- You have four directional functions that move the current point's x or y position.
- In each of those functions, you check whether you hit a wall using the isWall function.
- In each of those functions, you also move the player's actual position.
- After the position is moved, you check whether you won the game by seeing whether you landed on a 2.
- You can call each function one by one and the console will trace out whether you won. It will not move if you are going to hit a wall. It also will not move if you are going to go offstage.

## Summary

This chapter just scratches the surface of using functions in Swift. You learned most of what there is to learn syntactically, but there is more to come with the possibilities of implementation. Now that you know all the different ways to use functions in Swift, it is time to start experimenting and implementing. Functions are one of the puzzle pieces of object-oriented programming, but you need more pieces to complete the picture. Next you will learn how to turn functions into methods of a class, struct, and enum. You will learn the basic building blocks of structuring code. When combined with classes, structs, and enums, functions become a part of that bigger object-oriented programming picture.

## 4. Structuring Code: Enums, Structs, and Classes

This chapter covers the basic structural methods of Swift: enums, structs, and classes.
With these tools, you can more easily organize your code for reuse. You will find yourself
typing less code when using these tools properly. Structs, enums, and classes are similar to
functions in that they allow you to group some code together for reuse. They are different
from functions because they can contain functions.

If you are familiar with Objective-C, C, C++, or Java and other languages, you should
know about enums because they are a part of many languages. You write typedef
because in Objective-C and C (but not C++), you have to always precede an enum with
the word enum. You create a typedef to make a shortcut to the enum to reduce the
typing. In Swift, you use enum types anytime you need to represent a fixed set of
constants, including things like the planets in our solar system. You use it in situations
in which you know all the possible values—for example, menu options or command-line
options.

Structs and classes have a lot of similarities in their intended functionalities. Structs,
enums, and classes can have methods, which are functions within the enum, struct, or
class. These methods provide that specific object with something it can do. Methods are
doors. Methods (which you can think of as functions within classes, structs, or enums)
give you some information about the object.

Structs and classes are very similar in that they contain a design for representing objects.
The big difference is that structs are always created new or copied when passed around,
and classes are passed around by reference. If your friend wanted to borrow something
from you, you would definitely lend it to him because you two are best buds. If that to-be-
borrowed something was a struct, you would have to pull out the 3D printer and print your
friend a brand-new one and hand it over. If that something was a class, you would give
your friend a card that told exactly where to find that something anytime he looked for it.

## Enums

Enums, structs, classes, and protocols are all written in a very similar way. Here is how
you create an enum for the suits in a deck of cards:

Click here to view code image

```
enum Suit {
//... enum implementation goes here
}
```

You should choose a singular name (not plural) for the enum—like Suit in this case. You
write the word enum and then give the enum a name and write a pair of curly brackets.
The enum implementation goes inside the curly brackets. Here is a simple enum that
declares all possible suits in a deck of cards:

Click here to view code image

```
enum Suit {
case Hearts
case Clubs
case Diamonds
case Spades
}
```

Now you can declare Suit.Clubs:

Click here to view code image

```
var thisCardSuit = Suit.Clubs
```

Now thisCardSuit is of type Suit. Each of the choices is called a “member” of the enum. Each member is a constant and cannot be changed. You want to name your enums so they are easily read. When you read the preceding declaration, you can think of it as saying, “This card suit is a suit which is clubs” (or, simplified, “This card suit is clubs”), which reads like a sentence.

If the variable you declare is already declared as a type Suit, you do not have to write the full name of the enum. You can use this instead:

Click here to view code image

```
var thisCardSuit:Suit // declaring the type suit.
thisCardSuit = .Clubs // Because suit is declared, we don’t need to write
Suit.Clubs // Just .Clubs
```

Notice how you can write just .Clubs. A good example of this is UIImagePickerControllerSourceType, which you use when allowing the user to choose an image from the camera (to take a picture right now), saved photo albums, or the photo library. If you were to create a function that took a UIImagePickerControllerSourceType as a parameter, you could pass it just .Camera, like this:

Click here to view code image

```
func showImagePickerForSourceType(imageView:UIImageView,
sourceType:UIImagePickerControllerSourceType) (...) {
...
}
showImagePickerForSourceType(imageView, .Camera)
```

In this example, you can pass the function .Camera because it knows that sourceType must be of type UIImagePickerControllerSourceType.

## Which Member Was Set?

After the sourceType for UIImagePickerControllerSourceType is set, how do you figure out which enum value was set? You use a switch statement. Let’s go back to the suits in the deck of cards example. You will reuse the thisCardSuit variable like so:

```
switch thisCardSuit {
case .Hearts:
print("was hearts")
case .Clubs:
print("was clubs")
case .Diamonds:
print("was diamonds")
case .Spades:
print("was spades")
}
// was clubs
```
