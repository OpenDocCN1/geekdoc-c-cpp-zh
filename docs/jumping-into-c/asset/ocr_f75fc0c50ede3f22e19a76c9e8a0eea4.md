```
PlayerColor _whose_move;

public:
    int getMove ();
    void makeMove (int from_x, int from_y, to_x, to_y);
};
```

In my own code, I always start with a public section, followed by a private section. This emphasizes that the public section is meant for users of the class (other programmers) because it is the first thing that a user of the class will see.68

# Declaring an instance of a class

Declaring an instance of a class is just like declaring an instance of a structure:

```
ChessBoard b;
```

Making a method call on a class is also exactly the same:

```
b.getMove ();
```

There is one small terminology difference though. When you declare a new variable of a particular class, that variable is generally called an object. The word object should evoke images of real world things like the steering wheel—something that exposes a pretty narrow interface hiding lots of complexity. When you go to turn your car left, you rotate the steering wheel—you don't worry about how the gears work. All you need to do is turn the wheel and press the gas. All the details are hidden behind a basic user interface. In C++, all the details of an object's implementation are hidden behind the set of public function calls—these functions are what make up its "user interface". Once you've defined an interface, your class can implement it however it wants to—how the data is represented, and how the methods are implemented, is up to you.

# The responsibilities of a class

Whenever you create a class in C++, think of it as creating a new kind of variable—a new data type. Your new type is just like an int or a char, but more powerful. You've already seen this idea—in C++, a string is a class, and the string class is, in fact, a new type of data you can use. The idea of public and private makes perfect sense when you think about creating a new type of data: you want to provide some specific functionality and a specific interface. For example, a string provides the ability to display itself, work with substrings or individual characters, and get basic attributes like the length of the string. It really doesn't matter is how the string is implemented.

If you think of creating a class a defining a new type, then it makes sense that the first you should do is figure out what you want to be public: what you want your class to do. Anything that is public can be used by any programmer who uses the class—you should treat it as an interface, just like a function has an interface consisting of its arguments and return value. It's something you want to think about carefully, because once you start to use the interface, changing the interface will require changing all the users of that interface. Since the method is public, there could be many many callers—you have no easy way to limit how much change will be required. No one is going to come up with a totally new way to drive a car because everyone would have to learn how to drive all over again! But it's OK to come up

68 These users are, of course, other programmers, not the end users of the software. In many cases, you will be the user of your own class in the future.