
A generic kitchen appliance would be a place to put food and a button to press to process food. Each version of a kitchen appliance does different things to food. A wise programmer would make sure that all the appliances inherit from the generic kitchen appliance.

Inheritance allows many classes to share common attributes and behaviors. If you wanted a toaster with more than one slot and a knob to adjust the darkness of your toast you would want to inherit the original toaster’s functions first. This means that the base of both toaster and blender is a kitchen appliance. A dual slot toaster inherits from toaster, which inherits from kitchen appliance. This in turn means that if any changes are made to kitchen appliance that change or addition is inherited by all of the sub-classes inheriting from kitchen appliance.

This would mean inheriting the original toaster’s electronic systems, casing, and original button. All of these components may also be made from other classes. This would mean only changing one electronic part to adapt a toaster for sale, say, in Europe.

Aggregating many different classes into a single class allows another layer of flexibility. By aggregating many separate components or classes into a single useful toaster or blender means you can more easily swap individual parts for new behaviors. A toaster is the aggregate total of many smaller parts.

You may find yourself writing code for a zombie or a toaster and see some similarities between those things and other objects in your game. When your player attacks a zombie or a toaster, they may both break apart. Both the zombie and toaster can share functions related to getting attacked.

As far as your code may be concerned, one object chases after you trying to eat your brains, and the other object turns bread into delicious toast. Keep this in mind when you start writing your own code. Even though some things may seem unrelated, maybe even humans and zombies can both enjoy toast.

## 3.9.2 What We've Learned

I'll let this sink in a little bit. Being new to programming is usually a very intimidating experience. Having to learn any new language is a daunting task. Because much of programming is taught in English we’ve got a slight advantage. At least the mentioned 80 keywords aren’t written in a foreign language.

The main take away from this chapter is the fact that OOP is the process of building objects, instantiating them, and then using them. Using objects involves reading data, using logic on the data, and then carrying out tasks based on the logic.

As we move on, feel free to jump back between chapters to refresh your memory if there are concepts which you might have forgotten. It’s important to proceed at your own pace; jumping ahead before you’re clear on a topic leads to confusion, then frustration, and leading to quitting altogether.

We’re here to learn and have fun while learning. Building a game for modern gaming platforms is easy once you’ve got your head wrapped around this whole C# thing, so stick to it and you’ll reap the rewards. Not only will you be able to write your own games from scratch, you’ll also be able to write plenty of other apps using other development tools which use C#.

We’ve also come across a great deal of vocabulary related to classes. If you’re not completely clear as to what these words mean we’ll be covering chapters dedicated to these more complex concepts. When you’re ready, it’s time to continue learning and getting ready to make some games.

## 3.10 Variables

To follow along open the Variables.cs script from the Chapter3 Unity Project. Programming is only able to accomplish a task once it’s able to read, manipulate and create data. Variables are the little bits of data or information which make up the game world. Everything you see in a game scene, and even things that are implicitly assumed, like gravity, can be interpreted as data that can be stored into a variable. Logic behavior can be controlled by comparing values stored in variables.

The concept of a variable is something you might take for granted in day-to-day life. When you save a contact in your phone you’ve assigned values to a name; you added “Mom” with a phone number to your address book.

A variable can be either something that's constantly changing or something you've set once and shouldn't change. For instance, an object's location should be updating if it's falling or getting pushed on by other forces in the world. This object's location is a variable, which the programmers at Unity have named transform.position. The Position value has three parts, an x, y, and z component.

![](img/c2d973d966e3bd0374c67db0671bafd0_105_0.png)

Various numbers used in common math operations have been named with easy to remember identifiers. A value like PI, which doesn't need to change, lives in Unity 3D's API. It can be found as UnityEngine.Mathf.PI.

### 3.10.1 Identifiers

Identifiers, which are considered symbols or tokens, are words that you invent and then assign a meaning. Identifiers can be as simple as the letter i or as complex as @OHAiCanHasIdentifier01. We'll get into properly creating names later, but identifier is the word that's used to name any function, variable, or type of data you create. From the address book example above, the entry "Mom" is the identifier, and its value is the phone number you assigned.

With a GameObject or a Camera in a Unity Scene, a collection of variables can be seen in the Inspector panel. The Camera has a Transform Component, the Transform has a Position, Rotation, and Scale. Inside of each of these are X, Y and Z variables. The Camera component has a longer list of variables starting with Clear Flags and ending with Target Display. Each of the Identifiers name a different type of data you're able to modify and save in the scene.

![](img/c2d973d966e3bd0374c67db0671bafd0_105_1.png)

### 3.10.2 Data

Data, in a general sense, is sort of like a noun. Like nouns, data can be a person, place, or thing. Programmers refer to these nouns as objects, and these objects are stored in memory as variables. The word variable infers something that might change, but this isn’t always the case. It’s better to think of a variable as a space in your computer’s memory to put information.

When you play word games like MadLibs you might ask for someone’s name, an object, an adverb, and a place. Your result could turn out like “Garth ate a jacket, and studiously played at the laundromat.” In this case the name, object, adverb, and place are variable types. The data is the word you use to assign the variable with.

Programmers use the word type to denote what kind of data is going to be stored. Computers aren’t fluent in English and don’t usually know the difference between the English types noun and adjective, but they do know the difference between letters and a whole variety of numbers. There are many predefined types that Unity 3D is aware of. If you add to that the ability to create new types of data, the kinds of data we can store is practically unlimited.

The C# built-in types are sometimes called POD, or plain old data. The term POD came from the original C++ standard which finds its origin dating back to 1979. POD types have not fundamentally changed from their original implementation.

Programmers define the word type to describe the variety of data to be stored. Variables are created using declarations. Declaration is defined as a formal statement or announcement.

Each set of words a programmer writes is called a statement. In English we’d use the word sentence, but programmers like to use their own vocabulary. Declaration statements for variables define both the type and the identifier for a variable.

![](img/c2d973d966e3bd0374c67db0671bafd0_106_0.png)

The Unity Inspector panel allows us to see variables in action. With the Variables GameObject in the Variables_Scene selected, the Inspector panel reveals three variables declared as seen in the example code below.

```
public float MultiplyBy;/* */
public float InputValue;/* */ values are
public float Result;/* */ assigned
void Update()/* */
/* *
/* *
Result = InputValue * MultiplyBy;/*
/* */ result is
/* */ operation
/* */ updated is performed
}
```
