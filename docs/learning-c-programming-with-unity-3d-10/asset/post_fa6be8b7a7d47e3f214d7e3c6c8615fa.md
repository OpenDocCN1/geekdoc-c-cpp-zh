
construction information. This info is used to instruct Unity 3D what objects to instantiate for the GameObject.

Specifically, in code, the C# file you attach is instantiated by the GameObject when the game starts. As a matter of fact, practically every object in a Unity 3D Scene is a GameObject. The camera, lights, boxes, and so forth, everything you see in the scene, is a different instance of the GameObject class, each one with different attachments.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_153_0.png)

Everything you see in the Hierarchy panel is a GameObject. They are all instances of the GameObject class found in the UnityEngine library. This point is significant because this means that Unity 3D has done some automatic code generation for you. This is, of course, what a game engine is supposed to do. The Unity 3D engineers put a great deal of work building tools with a pretty User Interface. As a level designer you’re able to manipulate your values in your code while the game is running.

GameObject is made up of several other classes. You can see what other classes are being used in the GameObject when it’s selected. The Inspector panel shows you some of the classes that are a part of the selected GameObject.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_153_1.png)

The Transform, Mesh Filter, Box Collider, and Mesh Renderer are all classes that are all members of the GameObject in the scene. To dig another level deeper, Transform has Position, Rotation, and Scale as data members. Each other class listed in the Inspector panel has data members as well. For every script you add to each GameObject, you’re adding new data members to the GameObject.

So, to a certain extent, when you add objects to the scene, you’re adding code to the scene. When you attach components to a GameObject, you’re writing code to instantiate your class in that GameObject. At all levels, every action you take in Unity 3D is calling some class function, or manipulating the data of a member of a class. This goes same for every other piece of software you use every day; it’s all code.

This might seem somewhat existential, but it’s our advantage to understand that a GameObject is a class. Every time we add our code as a component, we’re telling GameObject to instantiate our class. Once instantiated, our code has become a part of the Unity 3D Scene and can both read and write data to the scene it’s in.

Once we get a better grip of the rest of the terms required for writing code, we’ll start adding and removing objects in the Unity 3D Scene, but for now, just get used to the idea that everything you do is simply executing some code in Unity 3D.

## 4.10.3 What We've Learned

Figuring out what we have to work with is pretty simple. MonoDevelop assists in various ways, from telling us when we’ve done something wrong, or what might break. MonoDevelop also provides us with plenty of clues to help us figure out what options we have so far as functions and classes are concerned.

Learning the tricks required to make these clues into functions which do what we want takes a bit of learning and practice. Asking the right questions on forums will only get us so far. By spending time to learn how to use the data we have and how to apply the data through logic, we’ll be able to accomplish quite a lot on our own.

To learn how to do all of these things takes time and effort. It’s also a good idea to do plenty of research on your own before asking for help. Many problems have already been solved in many different ways. It’s up to you to find one that you can work with.

## 4.11 Logic and Operators

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_154_0.png)

Logic allows you to control what part of a function is evaluated based on changes to variables. Using logic, you’ll be able to change which statements in your code will run. Simply put, everything you write must cover each situation you plan to cover. Logic is controlled through a few simple systems, primarily the if keyword and variations of if.

### 4.11.1.1 Booleans

Using George Boole's logic is a basic tool in nearly every programming paradigm. In C# booleans, or bools for short, are either true or false. It's easiest to think of these as switches either in on or off position. To declare a var as a bool, you use something like the following.

To start off, we'll begin with the Bool project in Unity 3D.

```
public class Example : MonoBehaviour
{
    public bool SomeBool;
}
```

By using public you'll expose the boolean variable to Unity 3D's editor. This declaration will also make the variable appear in the inspector panel like so. The boolean needs to appear here to be seen by the rest of the class and Unity 3D. We'll learn why this is so in Section 4.1.3 on scope, but we'll digress for now.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_155_0.png)

SomeBool appears in the Inspector as an empty check box. This decision means that you can set the bool as either true by checking it on or false by leaving it unchecked. This allows you to set your public variables before running the assigned script in the game.

NOTE: C# does a pretty good job of automatically initializing many of its built-in types. Number values are always initialized to 0 when they are not given a value. Bools are initialized as false when not given a value. This is handy to know since not all languages do this.
For instance, Lua, another commonly used game programming language, assumes nothing about the value until it's given one. Therefore, when any variable is first declared, it's initialized as nil, which is similar to C#'s behavior when creating a variable of a more complex data type. Though C# calls this uninitialized state nil, this means the same as nothing. For good measure, UnrealScript uses the keyword none to mean the same as nothing.

Changes made before the game is run will be saved on that object. For making a game, for example, you can place treasure chests throughout a dungeon and set the amount of gold in each one. This is great since you will not need to make a different script for each treasure chest.

```
public class Example : MonoBehaviour
{
    public int Gold;
}
```

For instance setting a number for gold in the treasure chest will allow you to change the gold in each instance.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_155_1.png)

### 4.11.2 Equality Operators

Equality operators create boolean conditions. There are many ways to set a boolean variable. For instance, comparisons between values are a useful means to set variables. The most basic method to determine equality is using the following operator: ==

There's a difference between use of a single and a double equals to symbol. = is used to assign a value whereas == is used to compare values.

#### 4.11.2.1 A Basic Example

When you need to compare two values you can use the following concept. You'll need to remember that these operators are called equality operators, if you need to talk to a programmer. The syntax here may look a bit confusing at first, but there are ways around that.

```
void Start ()
{
    SomeBool = (1 == 1);
}
```

There are other operators to be aware of. You will be introduced to the other logical operators later in the chapter. In this case, we are asking if two number values are the same. When the game is started, you'll be able to watch the `SomeBool` check itself to true. To explain how this works, we'll need to look at the order of operation that just happened. First, the right side of the first `==` was calculated. `1 == 1` is a simple comparison, asking if `1` is the same as `1`, which results with a true value. Test this out and check for the result in Unity 3D.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_156_0.png)

To make this a more clear, we can break out the code into more lines. Now, we're looking at a versus `b`. Clearly, they don't look the same; they are different letters after all. However, they do contain the same integer value, and that's what's really being compared here.

```
void Start ()
{
    int a = 1;
    int b = 1;
    SomeBool = (a == b);
}
```

Evaluations have a left and a right side. The single equal to operator (`=`) separates the different sides. The left side of the `=` is calculated and looks to the value to the right to get its assignment. Because `1 == 1`, that is to say, `1` is equivalent to `1`, the final result of the statement is that `SomeBool` is true. The check box is turned on and the evaluated statement is done.

```
void Start ()
{
    int a = 1;
    int b = 3;
    SomeBool = (a == b);
}
```

As you might expect, changing the value in one of the variables will change the outcome of this equality test. `SomeBool` will be clicked off because the statement is no longer true. Or in plain language, Is `a` equal to `b`? The answer is no, or as far as `SomeBool` is concerned, false.

### 4.11.3 If and Branching

In the bool project from the downloaded content, we can control the rotation of the cube in the scene by adding an `if` logic statement. `If` statements are sometimes called branching statements. Branching means that the operation of code will change what code is executed.
