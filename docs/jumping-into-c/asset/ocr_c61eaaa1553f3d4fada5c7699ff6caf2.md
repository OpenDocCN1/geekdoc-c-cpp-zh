How would you do this? First, let's just define what it means to be able to be drawn:

```
```cpp
class Drawable
{
public:
    void draw ();
};
```
```

This simple class, Drawable, defines only a single method—draw. This method draws the current object. Wouldn't it be great if we could create a vector<Drawable*> and then store anything that implements the draw method in that vector?70 If we could do that, we could write code to draw everything onto the screen just by looping over everything in the vector, and calling the draw method.

Anyone using objects stored in that vector could only use the methods that make up the Drawable interface, but that's all we need to do here anyway!

Guess what? C++ actually supports this! Let's look at how to make that happen.

# Inheritance in C++

First, let's introduce a new term: inheritance. Inheritance means that one class gets traits from another class. In this case, the trait that is inherited will be the interface of the Drawable class, specifically the method named draw. A class that inherits traits from another class is called a subclass.71 The class being inherited from is the superclass.71 A subclass often defines an interface method (or methods) that can be implemented differently by each subclass. In our example, Drawable is a superclass. Each Drawable object in the game will be a subclass of Drawable; each class will inherit the property of having a draw method, allowing code that gets a Drawable to know that the draw method is available. Each class will then implement its own version of the draw method—in fact, it must implement its own version of the draw method, guaranteeing that all subclasses of Drawable have a valid draw method.

Okay, got the basic concept? Let's move on to the syntax:

```
```cpp
class Ship : public Drawable
{
};
```
```

The “: public Drawable” indicates that the class Ship inherits from the class Drawable. By writing this code, Ship inherits all public methods and public data from its superclass, Drawable. Right now, Ship has inherited the method draw. The full method, in fact. If you were to write:

```
```cpp
Ship s;
s.draw ();
```
```

The call to draw would invoke the implementation of the draw method that was written into Drawable. That's not quite what we want in this case, since the Ship class should have its own way of drawing itself, rather than using the version that comes as part of the Drawable interface.

70 If you're wondering why I'm putting a pointer in the vector the reason is that we need to use a pointer to get the kind of behavior we're about to see.

71 The term parent class is sometimes used instead of superclass, and the term child class is sometimes used instead of subclass. I'll use superclass and subclass in this book.