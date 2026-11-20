Input management is our first goal. You should decide if you're dealing with either keyboard and mouse or touch screen taps and gestures. Testing and iterating on a good input management system takes time and effort. The amount of time usually spans the length of the entire project. Constant tweaks and updates create a constant loop between game play and input.

In Chapter 3, we added a cube to a scene and attached an Example.cs script to it. This is actually nearly enough to call a sand box. Depending on your game, you might want to add in a floor and walls. This can be done by adding in some cubes and stretching them out to build a simple room to run around in.

There are many different books already on building games and environments in Unity 3D, and you can defer to those as reference. However, it can't be overlooked that Unity 3D has many different assets already for you to use on the Asset Store. This is a huge bonus for you as a programmer as well.

The Asset Store includes source code written in C#. Downloading free assets from the Asset Store, or even trials, will reveal a wealth of C# techniques both good and bad. After downloading free assets from the Asset Store, it would be difficult to tell what's good and what's bad.

In both cases of good and bad code, code is a very creative art. As in visual crafts like painting and drawing, there are good artists and there are bad ones. The differences also apply to programming. There's plenty of bad code to learn from, or rather learn what not to do. There's also plenty of code that is useful and clever.

Later on, when you've learned more, you'll be able to tell the differences more easily. Large unreadable code assets tend to stand out, as so clean tidy code assets. In general, if you see a great deal of unreadable, uncommented, and messy formatting, you're looking at garbage. If you see clear simple short statements, the chances are you're looking at a winner.

# 4.3.7 What We've Learned

So far we're just getting started. Along our road toward zombie destruction, we're going to need to do a great deal of footwork and studying. Some of what we're about to get into might seem a bit mundane, but it's only the beginning.

We're learning a new language with new words and concepts. With the help of Unity 3D we're going to have a foundation on which pretty much any game can be built. Stick to it and you'll be writing code in no time.

# 4.4 Creating a Class

A class is the set of instructions and tools necessary to build an object. This was mentioned before, but we didn't look at what's involved with writing a new class. To write a new class, open Unity 3D, start a new Project named MyNewClass.

To get our heads around what a class is, we're going to write a class inside of a class. This is what is called a nested class. Open the FirstExample.cs to follow along.

To write a nested class you start with a class declaration. A class declaration is basically the keyword class followed by an identifier. As a reminder, an identifier is simply a word you use to name any data you've created. Once a class has been declared, it's a matter of filling it with all of the useful things that classes can do.

```
class MyNewClass
{
    //code goes here...
}
```