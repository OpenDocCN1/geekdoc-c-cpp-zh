
## Creating Basic Classes

### What You'll Learn in This Hour:

- What types are
- What classes and objects are
- How to define a new class and create objects of that class

## What Is a Type?

One of the things that distinguishes humans is our ability to categorize. We don’t see hundreds of shapes in nature; we see animals, rocks, insects, and trees. We don’t just see animals; we see bears, foxes, raccoons, sasquatches, and so forth. We divide things into various classes that tell us what type of thing they are.

A sasquatch is a type of mammal. A mammal is a type of animal. An animal is a type of living thing.

In C++, a type is an object with data and a set of abilities. You’ve worked with built-in types such as int, long, and float numbers. You also can create your own types, as you discover this hour.

Computer programs are written to solve real-world problems, such as keeping track of employee paychecks or scheduling the games in a children’s soccer league. One of the best ways to write a program to accomplish large, complex tasks is to create representations of the objects that work together to perform the task.

So, if you’re creating a league schedule, you could have objects to represent each team in the league, each day that games can be played and each game on the schedule. The closer these objects correspond to reality, the easier it is to write the program.

## Creating New Types

As you work with built-in types in C++, each variable's type tells you quite a bit about it. For example, if you write a program with height and width declared as unsigned short integers, you know that each variable can hold a number between 0 and 65,535.

The type also tells you capabilities of the variable. Short integers can be added together, so by declaring height and width as that type, you know they can be added together.

The type of a variable tells you several things:

- Its size in memory
- The information it can hold
- The actions that can be performed on it

In C++ you define your own types to model a problem you are trying to solve. The mechanism for declaring a new type is to create a class. A class is a definition of a new type.

## Classes and Members

A C++ class is a template used to create objects. Once you define a class, objects created from that class can be put to use like any other data type.

A class is a collection of related variables and functions bundled together. The variables can be of any other type, including other classes.

Variables make up the data in the class, and functions perform tasks using that data. Bundling these together is called encapsulation.

This will make more sense in relation to a real object, such as the red tricycle my parents left behind during a move out of Wichita Falls, Texas, when I was 4 years old. (The U-Haul ran out of room. This is a touchy subject for me.)

One way to think about a trike is that it's a collection of objects connected together—wheels, a seat, handlebars, and pedals. Another way is in terms of what it can do: move, accelerate, stop, and impress 4-year-old girls.

Combining these together—the physical aspects and performance—is encapsulating the object.

Encapsulation of a class makes it possible for other programs to use the class without knowing how it works. Users of your class only need to know what it does, not how it does it.

The variables of the class are called its member variables. A Tricycle class might have member variables representing the wheel size, top speed, and whether a baseball card has been embedded in the spokes.

Member variables, also known as data members or instance variables, are part of your class, just like the wheel and brake are part of a trike.

The functions in the class use and modify the member variables. They are called the member functions (or methods) of the class. Member functions of the Tricycle class might include pedal() and brake().

Member functions are as much a part of your class as member variables. They determine what the objects of your class can do.

## Declaring a Class

To declare a class, use the class keyword followed by information about the member variables and member functions of the class. An opening brace and closing brace enclose the class definition. Here's an example for a Tricycle class:

```cpp
class Tricycle
{
public:
    unsigned int speed;
    unsigned int wheelSize;
    pedal();
    brake();
};
```

This code creates a class called Tricycle with two member variables, speed and wheelSize, and two member functions, pedal() and brake(). All four can be used by other classes because the public keyword precedes them in the class definition. You learn more about this topic later in the hour.

Declaring this class does not allocate memory for a Tricycle. It just tells the compiler what the Tricycle class is—what data it contains (speed and wheelSize) and what it can do (pedal() and brake()).

It also tells the compiler how much room the compiler must set aside for each of the Tricycle objects that you create. In this example, if an integer is 4 bytes, Tricycle is only 8 bytes big: speed is 4 bytes and wheelSize is another 4. The two functions take up no room because no storage space is set aside for member functions.

## Defining an Object

An object is created from a class by specifying its class and a variable name, just as you’ve done with built-in types in the preceding 7 hours. For example:

```cpp
Tricycle wichita;
```

This statement creates a Tricycle object named wichita. The Tricycle class is used as a template for the object. The object will have all member variables and member functions defined for the class.

C++ differentiates between the class Tricycle, which is the concept of a tricycle, and each individual Tricycle object.

An object is just an individual instance of a class. When you create an object, you are said to “instantiate” it from the class.

> Because C++ is case sensitive, all class names should follow the same convention to minimize errors. Instead of having to remember whether a class is called Tricycle, tricycle, or TRICYCLE, if you always capitalize the first letter of a class name you’ll know it is Tricycle. Some programmers prefix every class name with a particular lowercase letter (for example, cTricycle or cSkateboard). The convention used in this book is initial capitalization, as in Tricycle and Sasquatch. Member variables and functions also should follow the same naming rules. This book begins both with lowercase letters, as in speed and pedal().

## Accessing Class Members

After you create an object, you use the dot operator (.) to access the member functions and variables of that object. As you might recall, the Tricycle class has a member variable called speed. To set this variable, use the dot operator:

```cpp
Tricycle wichita;
wichita.speed = 6;
```

After the member function pedal() function has been defined, the dot operator is used to call it:

```cpp
wichita.pedal();
```

## Private Versus Public Access

The Tricycle class has two public member variables and two public member functions. The public keyword makes these parts of the class available to the public—in other words, other classes and programs that use Tricycle objects.

All member variables and functions are private by default. Private members can be accessed only within functions of the class itself. Public members can be accessed everywhere else. Here's a modified definition of Tricycle:

```cpp
class Tricycle
{
    unsigned int speed;
    unsigned int wheelSize;
    pedal();
    brake();
};
```

When the public keyword appears in a class definition, all member variables and functions after the keyword are public:

```cpp
class Tricycle
{
    int model = 110;
    public:
    unsigned int speed;
    unsigned int wheelSize;
    pedal();
    brake();
};
```

The preceding code declares everything in the Tricycle class public except for the model member variable.

There's also a private keyword to make all subsequent member variables and functions private.

Each use of public or private changes access control from that point on to the end of the class or until the next access control keyword.

Keeping member data private limits access and controls how their values can be changed.

Although member variables can be public, it's a good idea to keep them all private and make them available only via functions.

A function used to set or get the value of a private member variable is called an accessor. Other classes must call the accessor instead of working directly with the variable.
