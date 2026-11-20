
Although strings are just character arrays in C++, they're commonly referred to as strings because they serve so many useful purposes. Strings can collect user input, present text, and store textual data from files, web documents, and other sources.

There are many other ways to represent data in C++ more sophisticated than simple data types and arrays.

## Q&A

**Q.** What happens if I write to element 25 in a 24-member array?

**A.** The end of the world as we know it. Not really, but it's pretty bad. When you store a value past the end of an array, you write to other memory with potentially disastrous effects on your program. Memory used by the program could be overwritten and the software could run improperly.

This mistake is called a buffer overflow. According to security experts, the most common software exploit used by malicious programmers is to write data past a buffer and use this error to execute new code. The new code often can do anything, such as altering or deleting files, granting system privileges to untrusted users, and replicating viruses.

**Q.** What is in an uninitialized array element?

**A.** An array element that has not been assigned a value. The value is whatever happens to be in memory at a given time. The results of using this element without assigning a value are unpredictable.

**Q.** Why did the number 13 become associated with bad luck?

**A.** Thirteen has been getting bad press since the Middle Ages, partially from the observation that the presence of Judas made the Last Supper a table for 13.

Additionally, the Norse god Loki arrived at a party attended by 12 of his colleagues and ruined the proceedings, according to one myth.

Furthermore, when ancient calendars in Sumer and Babylon ventured too far off the mark, a thirteenth month was added to bring things into line with the seasons. This kludge affected planting schedules and crop yield, so month 13 was not welcome.

Thirteen is also one past a dozen and 12 is considered to be a suitable number for a wide variety of things. This makes 13 one too many and represents transgression and discord.

The number 13 is so terrifying there's a word to describe the fear of it: triskaidekaphobia.

As a person whose birthday falls on April 13, I think the number gets a bad rap.

## Workshop

You just spent the past hour learning about arrays. Now is the time to answer a few questions and perform a couple of exercises to firm up your knowledge of them.

### Quiz

- 1. What is the minimum array subscript for a particular array?
  - A. 0
  - B. 1
  - C. There's a two-drink minimum.

- 2. What happens if you try to store data beyond the maximum allowed array subscript?
  - A. The compiler reports an error.
  - B. The data is ignored.
  - C. The data is written in memory past the array.

- 3. What is another name for a character array that does not have an initial value?
  - A. A string
  - B. A buffer
  - C. A null character

### Answers

- 1. A. All arrays start with zero. The last element is the size of the array minus 1, so the array brains[50] would hold 49.

- 2. C. The data is written to the address right after the end of the array. It is difficult to tell what will happen. If you are lucky, the data is stored in an area of memory the computer doesn't want you to access, and an error results. If you are unlucky, another variable is changed in some strange way that is difficult to debug.

- 3. B. A buffer can be used to store user input or any other character data.

### Activities

- 1. Write a program that asks a user's first and last name and displays it as part of a sentence greeting the user.

- 2. Modify the WeightGoals program to use a foreach loop and add a new milestone for 10%.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## What You'll Learn in This Hour:

- What types are
- What classes and objects are
- How to define a new class and create objects of that class

## What Is A Type?

One of the things that distinguishes humans is our ability to categorize. We don't see hundreds of vague shapes in nature; we see animals, rocks, insects, and trees. We don't just see animals; we see bears, foxes, chupacabras, sasquatches, and so forth. We divide things into various classes that tell us what type of thing they are.

A sasquatch is a type of mammal. A mammal is a type of animal. An animal is a type of living thing.

In C++, a type is an object with data and a set of abilities. You've worked with built-in types such as int, long, and float numbers. You also can create your own types, as you discover this hour.

Computer programs are written to solve real-world problems, such as keeping track of employee paychecks or scheduling the games in a children's soccer league. One of the best ways to write a program to accomplish large, complex tasks is to create representations of the objects that work together to perform the task.

So, if you're creating a league schedule, you could have objects to represent each team in the league, each day that games can be played and each game on the schedule. The closer these objects correspond to reality, the easier it is to write the program.

## Creating New Types

As you work with built-in types in C++, each variable's type tells you quite a bit about it. For example, if you write a program with `height` and `width` declared as unsigned short integers, you know that each variable can hold a number between 0 and 65,535.

The type also tells you capabilities of the variable. Short integers can be added together, so by declaring `height` and `width` as that type, you know they can be added together.

The type of a variable tells you several things:

- Its size in memory
- The information it can hold
- The actions that can be performed on it

In C++ you define your own types to model a problem you are trying to solve. The mechanism for declaring a new type is to create a class. A class is a definition of a new type.

## Classes and Members

A C++ class is a template used to create objects. After you define a class, objects created from that class can be put to use like any other data type.

A class is a collection of related variables and functions bundled together. The variables can be of any other type, including other classes.

Variables make up the data in the class, and functions perform tasks using that data. Bundling these together is called encapsulation.

This will make more sense in relation to a real object, such as the red tricycle my parents left behind during a move from Wichita Falls, Texas, to Dallas when I was four years old. (The U-Haul ran out of room. This is a touchy subject for me.)

One way to think about a tricycle is that it's a collection of objects connected together—wheels, a seat, handlebars, and pedals. Another way is in terms of what it can do: move, accelerate, stop, and impress other four-year-olds.

Combining these together—the physical aspects and performance—is encapsulating the object.

Encapsulation of a class makes it possible for other programs to use the class without knowing how it works. Users of your class only need to know what it does, not how it does it.

The variables of the class are called its member variables. A `Tricycle` class might have member variables representing the wheel size, top speed, and the height of its fluorescent orange safety flag.

Member variables, also known as data members or instance variables, are part of your class, just like the wheel and brake are part of a trike.

The functions in the class use and modify the member variables. They are called the member functions (or methods) of the class. Member functions of the Tricycle class might include pedal() and brake().

Member functions are as much a part of your class as member variables. They determine what the objects of your class can do.

## Declaring a Class

To declare a class, use the class keyword followed by information about the member variables and member functions of the class. An opening brace and closing brace enclose the class definition. Here’s an example for a Tricycle class:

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

This code creates a class called Tricycle with two member variables, speed and wheelSize, and two member functions, pedal() and brake(). All four can be used by other classes because the public keyword precedes them in the class definition. You learn more about this keyword later in the hour.

Declaring this class does not allocate memory for a Tricycle. It just tells the compiler what the Tricycle class is, what data it contains (speed and wheelSize) and what it can do (pedal() and brake()).

It also tells the compiler how much room the compiler must set aside for each of the Tricycle objects that you create. In this example, if an integer is four bytes, Tricycle is only eight bytes total: speed is four bytes and wheelSize is another four. The two functions take up no room because no storage space is set aside for member functions.

## Defining an Object

An object is created from a class by specifying its class and a variable name, just as you’ve done with built-in types in the preceding seven hours. For example:

```cpp
Tricycle wichita;
```
