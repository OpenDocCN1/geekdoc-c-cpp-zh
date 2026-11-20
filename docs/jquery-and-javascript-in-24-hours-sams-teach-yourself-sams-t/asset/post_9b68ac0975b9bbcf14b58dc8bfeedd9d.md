
Classes have a special member function called a constructor that is called when an object of the class is instantiated. The job of the constructor is to create a valid object of the class, which often includes initializing its member data. The constructor is a function with the same name as the class but no return value. Constructors may or may not have parameters, just like any other function of the class.

Here's a constructor for the Tricycle class:

```
Tricycle::Tricycle(int initialSpeed)
{
   setSpeed(initialSpeed);
}
```

This constructor sets the initial value of the speed member variable using a parameter.

When you declare a constructor, you also should declare a destructor. Just as constructors create and initialize objects of your class, destructors clean up after objects and free any memory that was allocated for them. A destructor always has the name of the class preceded by a tilde (~). Destructors take no parameters and have no return value.

Here's a Tricycle destructor:

```
Tricycle::~Tricycle()
{
   // do nothing
}
```

As currently written, the class requires no special actions to free up memory, so the destructor only includes a comment.

## Default Constructors

There are several ways to call constructors when setting up an object.

One is to specify one or more parameters in parentheses:

```
Tricycle wichita(5);
```

The parameter (or parameters) is sent to the constructor. In this example, it sets the initial speed of the trike.

You also can set an object up without specifying parameters:

```
Tricycle wichita;
```

This calls the default constructor of the class, which is a constructor with no parameters.

## Constructors Provided by the Compiler

If you declare no constructors, as you did in the Tricycle program in Listing 8.1, the compiler creates a default constructor.

The default constructor the compiler provides takes no action; it is as if you declared a constructor with no parameters whose body was empty.

There are two important points to note:

- The default constructor is any constructor that takes no parameters. You can define it yourself or be provided one as a default from the compiler.
- If you define any constructor (with or without parameters), the compiler does not provide a default constructor for you. In that case, if you want a default constructor, you must define it yourself.

If you fail to define a destructor, the compiler also provides one of those, which also has an empty body and does nothing.

If you define a constructor, it’s a good practice to define a destructor even if your destructor does nothing. This helps you remember to make use of the destructor when you need to take explicit steps to free memory.

The NewTricycle program in Listing 8.2 rewrites the Tricycle class to use a constructor to initialize the object, setting its speed to an initial value. It also demonstrates where the destructor is called.

## LISTING 8.2 The Full Text of NewTricycle.cpp

```
#include <iostream>

class Tricycle
{
  public:
    Tricycle(int initialAge);
    ~Tricycle();
    int getSpeed();
    void setSpeed(int speed);
    void pedal();
    void brake();
  private:
    int speed;
};

// constructor for the object
Tricycle::Tricycle(int initialSpeed)
{
   setSpeed(initialSpeed);
}
// destructor for the object
Tricycle::~Tricycle()
{
// do nothing
}

// get the trike's speed
int Tricycle::getSpeed()
{
return speed;
}

// set the trike's speed
void Tricycle::setSpeed(int newSpeed)
{
if (newSpeed >= 0)
{
speed = newSpeed;
}
}

// pedal the trike
void Tricycle::pedal()
{
setSpeed(speed + 1);
std::cout << "\nPedaling, tricycle speed " << getSpeed() << " mph\n";
}

// apply the brake on the trike
void Tricycle::brake()
{
setSpeed(speed - 1);
std::cout << "\nBraking, tricycle speed " << getSpeed() << " mph\n";
}

// create a trike and ride it
int main()
{
Tricycle wichita(5);
wichita.pedal();
wichita.pedal();
wichita.brake();
wichita.brake();
wichita.brake();
wichita.brake();
return 0;
}
```

This program produces the following output, which reflects an initial trike speed of 5 mph:

```
Pedaling, tricycle speed 6 mph
Pedaling, tricycle speed 7 mph
Braking, tricycle speed 6 mph
Braking, tricycle speed 5 mph
Braking, tricycle speed 4 mph
```

The Tricycle class definition in Listing 8.2 has two new additions: a declaration for a constructor that takes an integer parameter and a declaration for a constructor.

Lines 17–20 show the implementation of the constructor, which is similar to the implementation of the SetAge() accessor function. There is no return value.

Lines 23–26 show the implementation of the destructor ~Tricycle().

A Tricycle object is created in Line 60 and given an initial value of 5 with a parameter to the constructor.

## Summary

Over the history of computer programming there have been several popular methodologies for creating programs. The one introduced in this hour is called object-oriented programming (OOP) because of how it conceives of programs.

In OOP, a program consists of one or more objects, each of which has its own data in the form of member data and functions in the form of functions. The objects are separate from each other and specialize in a specific and narrow purpose.

By designing objects to be independent of each other, you create code that’s more easily reused elsewhere. If you created a Printer class in a program to print documents, that class can be used by other programs you write if they need printing capabilities.

You learn more about OOP in the next hour as you delve deeper into classes.

## Q&A

Q. How big is a class object?

A. A class object's size in memory is determined by the sum of the sizes of its member variables. Class functions don't take up room as part of the memory set aside for the object. Some compilers align variables in memory in such a way that two-byte variables actually consume somewhat more than two bytes.

Q. Why shouldn't I make all the member data public?

A. Making member data private enables the client of the class to use the data without worrying about how it is stored or computed. For example, if the Tricycle class has a member function getSpeed(), clients of the Tricycle class can ask for the trike's speed without knowing if the trike stores its speed in a member variable or computes it on-the-fly. Public data is like global data—any code that uses the object can access the data. So if it becomes changed, there's often a difficult time figuring out where it happened.

Q. Why do lawn gnomes protect our yards instead of lawn elves, lawn dwarves, lawn halflings, lawn half-elves, or lawn half-orcs?

A. Lawn gnomes date back to 19th century Germany, where in the village of Thuringia the ceramic artisan Phillip Griebel created the first yard protectors in honor of local myths about how gnomes protected gardens at night. The gnomes proved popular enough to spread all over Germany, then over to England, and finally the world. They're typically bearded males with a red hat who smoke pipes. A popular prank in recent years is "gnoming," which is stealing someone's lawn gnome and having him photographed at remote locations, perhaps even on a foreign vacation. In France in the late 1990s, a group calling itself the Garden Gnome Liberation Front stole more than 150 in a bid to give them their freedom.

## Workshop

Now that you've gotten to see classes and objects, you can answer a few questions and complete a couple of exercises to firm up your knowledge and understanding.

## Quiz

- 1. Which of the following does not take up computer memory?

- A. Class

- B. Object

- C. Both

- 2. What keyword prevents some member data and functions from being used outside of the class?

- A. public

- B. private

- C. Neither

- 3. Why did the author's parents leave his tricycle behind when he was four?

- A. Cruel indifference

- B. A moving truck ran out of room

- C. Because adversity builds character

## Answers

- 1. A class occupies no memory because it is just a definition of how an object would be created. An object is the implementation of that class.

- 2. B. Private data and functions can be accessed only within the class itself. Public data and functions can be accessed outside of the class. You generally want to keep all your class data items private and the functions public (so they can be called).

- 3. B. The U-Haul van and they were renting ran out of room. I’ve been told I received a new tricycle shortly after we arrived in Dallas, but I don’t remember it. Watch the movie Citizen Kane to understand more about toy-based childhood lamentation.

## Activities

- 1. Modify the Tricycle application to add a second trike. Give it an initial value and try the pedal() and brake() member functions on it.

- 2. Modify the NewTricycle application to add a member variable called wheelSize that must be at least 4 in value when set with an accessor.

To see solutions to these activities, visit this book’s website at http://cplusplus.cadenhead.org.
