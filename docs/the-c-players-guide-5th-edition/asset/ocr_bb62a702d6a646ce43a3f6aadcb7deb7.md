In some programming languages, objects are flexible. Variables and methods can be added and stripped from an object over time. This scheme is great for tiny programs because there is low formality and high flexibility. But you can never be sure that an object has a particular piece of data or is capable of performing a specific method. As your programs get larger in this scheme, this problem grows out of control.

In C#, types matter. Rather than morphing over their lifetime, C# objects are categorized into *classes*. By defining a class, you establish the variables and methods of any object belonging to the class. You can think of a class definition as a blueprint or pattern for objects that belong to the class.

Programmers will also refer to objects that fit into a class as an *instance* of that class. For example, if we define a **Score** class, an object that belongs to the **Score** class might be called an instance of the **Score** class or a **Score** instance. The words "object" and "instance" are almost synonyms, though "object" is used more often when the specific class matters less, while "instance" is typically used in conjunction with a type name.

Defining a class also defines a new type that you can use for variables. Classes are reference types, putting them in the same bucket as strings and arrays. Variables whose type is a class hold only a reference; the object’s data lives somewhere on the heap. In this book, I sometimes use the word “value” to indicate the contents of a value type and “object” to indicate the contents of a reference type, though these terms are often blurred together in the programming world.

# ## DEFINING A NEW CLASS

Before we can use a class, we must first define it. Many C# programmers place each class in a separate file. Indeed, as your programs grow big enough to have 10 or 100 classes defined, you will not want to keep it all in a single file. We will see how to split your program across many files later (Level 33, though you can probably figure it out on your own). For now, you can place them in the same place we have placed enumerations, at the bottom of our main file, after all other statements and methods.

Defining a new class is done with the **class** keyword, followed by the class’s name, followed by a set of curly braces. Names are usually capitalized with UpperCamelCase, just like enumerations and methods. Inside the class’s curly braces, we can place the variables and methods that the class will need to do its job.

Using the *Tetris* score table example from the previous level, we know we need three variables: a name, a point total, and the level the player reached. A simple **Score** class looks like this:

```
```csharp
// <-- Your main method goes here.

class Score
{
    public string name;
    public int points;
    public int level;
}

// <-- Other classes and enumerations can go here.
```
```

These variables are not the same thing as local variables or parameters. They are another category of variables called *fields* or *instance variables*. Local variables and parameters belong