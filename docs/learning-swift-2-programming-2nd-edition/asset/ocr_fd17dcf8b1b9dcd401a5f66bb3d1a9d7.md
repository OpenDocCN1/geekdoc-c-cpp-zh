# 4. Structuring Code: Enums, Structs, and Classes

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

# Enums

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

```
enum Suit {
case Hearts
case Clubs
case Diamonds
case Spades
```