
```cpp
23: Tricycle::Tricycle()
24: {
25:     // do nothing
26: }
27:
28: // get the trike's speed
29: int Tricycle::getSpeed()
30: {
31:     return speed;
32: }
33:
34: // set the trike's speed
35: void Tricycle::setSpeed(int newSpeed)
36: {
37:     if (newSpeed >= 0)
38:         speed = newSpeed;
39:     }
40:
41: // pedal the trike
42: void Tricycle::pedal()
43: {
44:     setSpeed(speed + 1);
45:     std::cout << "\nPedaling; tricycle speed " << getSpeed() << " mph\n";
46: }
47:
48: // apply the brake on the trike
49: void Tricycle::brake()
50: {
51:     setSpeed(speed - 1);
52:     std::cout << "\nBraking; tricycle speed " << getSpeed() << " mph\n";
53: }
54:
55: // create a trike and ride it
56: int main()
57: {
58:     Tricycle wichita(5);
59:     wichita.pedal();
60:     wichita.pedal();
61:     wichita.brake();
62:     wichita.brake();
63:     wichita.brake();
64:     wichita.brake();
65:     return 0;
66: }
```

This program produces the following output, which reflects an initial trike speed of 5 mph:

```
Pedaling; tricycle speed 6 mph
Pedaling; tricycle speed 7 mph
Braking; tricycle speed 6 mph
Braking; tricycle speed 5 mph
Braking; tricycle speed 4 mph
```

## Summary

Over the history of computer programming there have been several popular methodologies for creating programs. The one introduced in this hour is called object-oriented programming (OOP) because of how it conceives of programs.

In OOP, a program consists of one or more objects, each of which has its own data in the form of member data and functions in the form of functions. The objects are separate from each other and specialize in a specific and narrow purpose.

By designing objects to be independent of each other, you create code that’s more easily reused elsewhere. If you created a Printer class in a program to print documents, that class can be used by other programs you write if they need printing capabilities.

You learn more about OOP in the next hour as you delve deeper into classes.

## Q&A

**Q.** _How big is a class object?_

**A.** A class object’s size in memory is determined by the sum of the sizes of its member variables. Class functions don’t take up room as part of the memory set aside for the object.

Some compilers align variables in memory in such a way that 2-byte variables actually consume somewhat more than 2 bytes.

**Q.** _Why shouldn’t I make all the member data public?_

**A.** Making member data private enables the client of the class to use the data without worrying about how it is stored or computed. For example, if the Tricycle class has a member function getSpeed(), clients of the Tricycle class can ask for the trike’s speed without knowing if the trike stores its speed in a member variable or computes it on-the-fly. Public data is like global data—any code that uses the object can access the data. So if it becomes changed, there’s often a difficult time figuring out where it happened.

### Q. Why do lawn gnomes protect our yards instead of lawn elves, lawn dwarves, lawn halflings, lawn half-elves, or lawn half-orcs?

A. Lawn gnomes date back to 19th century Germany, where in the village of Thuringia the ceramic artisan Phillip Griebel created the first yard protectors in honor of local myths about how gnomes protected gardens at night.

The gnomes proved popular enough to spread all over Germany, then over to England, and finally the world. They’re typically bearded males with a red hat who smoke pipes.

A popular prank in recent years is “gnoming,” which is stealing someone’s lawn gnome and having him photographed at remote locations, perhaps even on a foreign vacation. In France in the late 1990s, a group calling itself the Garden Gnome Liberation Front stole more than 150 in a bid to give them their freedom.

## Workshop

Now that you’ve gotten to see classes and objects, you can answer a few questions and complete a couple of exercises to firm up your knowledge and understanding.

## Quiz

- 1. Which of the following does not take up computer memory?
- A. Class
- B. Object
- C. Both

- 2. What keyword prevents some member data and functions from being used outside of the class?
- A. public
- B. private
- C. Neither

- 3. Why did the author's parents leave his tricycle behind when he was 4?
- A. Cruel indifference
- B. A moving truck ran out of room
- C. Because adversity builds character

## Answers

- 1. A. A class occupies no memory because it is just a definition of how an object would be created. An object is the implementation of that class.

- 2. B. Private data and functions can be accessed only within the class itself. Public data and functions can be accessed outside of the class. You generally want to keep all your class data items private and the functions public (so they can be called).

- 3. B. The U-Haul van they were renting ran out of room. I've been told I received a new tricycle shortly after we arrived in Dallas, but I don't remember it.

## Activities

- 1. Modify the Tricycle application to add a second trike. Give it an initial value and try the pedal() and brake() member functions on it.

- 2. Modify the NewTricycle application to add a member variable called wheelSize that must be at least 4 in value when set with an accessor.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

## Moving into Advanced Classes

### What You'll Learn in This Hour:

- What constant member functions are
- How to separate the class interface from its implementation
- How to manage your classes
- How to find and avoid bugs

### const Member Functions

If you declare a member function to be constant with the const keyword, it indicates that the function won't change the value of any members of the class. To declare a function as constant, put the keyword const after the parentheses, as in this example:

```
void displayPage() const;
```

Accessors used to retrieve a variable's value, which also are called getter functions, often are constant functions. The Tricycle class from the preceding hour has two accessors:

```
void setSpeed(int newSpeed);
int getSpeed();
```

The setSpeed() function cannot be const because it changes the member variable speed. The getSpeed() function, on the other hand, can be const because it doesn't change the class at all. It simply returns the current value of the member variable speed. Therefore, the declaration of the functions can become this:

```
int getSpeed() const;
```

If you declare a function to be `const` and the implementation of that function changes the object by changing the value of any of its members, the compiler will flag it as an error.

It is good programming practice to declare as many function to be `const` as possible. Each time you do, you enable the compiler to catch unintended changes to member variables, instead of letting these errors show up when your program is running.

### Interface Versus Implementation

The parts of a program that create and use objects are the clients of the class. The class declaration serves as a contract with these clients. The contract tells clients what data the class has available and what the class can do.

For example, in the `Tricycle` class declaration, you promise in the contract that every `Tricycle` object will be able to retrieve its speed, that you can initialize the speed at construction and set or retrieve it later, and that every `Tricycle` will know how to `pedal()` and `brake()` .

If you make `getSpeed()` a `const` function, the contract also promises that it won't change the `Tricycle` on which it is called.

### Organizing Class Declarations and Function Definitions

Class definitions often are kept separate from their implementations in the source code of `C++` programs. Each function that you declare for your class must have a definition. Like functions, the definition of a class function has a header and a body.

The definition must be in a file that the compiler can find. Most C++ compilers want that file to end with `.cpp`.

Although you can put the declaration in the source code file, a convention that most programmers adopt is putting the declaration in a header file with the same name but ending in `.hpp` (or less commonly `.h` or `.hp`).

So if you've put the declaration of the `Tricycle` class in a file named `Tricycle.hpp`, the definition of the class functions would be in `Tricycle.cpp`. The header file can be incorporated into the `.cpp` file with a preprocessor directive:

```
#include "Tricycle.hpp"
```

The reason to separate them is because clients of a class don't care about the implementation specifics. Everything they need to know is in the header file.
