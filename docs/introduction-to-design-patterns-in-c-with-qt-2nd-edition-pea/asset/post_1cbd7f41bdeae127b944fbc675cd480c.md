
}
private:
    int m_X, m_Y;
    mutable int m_Count;
};

int main() {
    QTextStream cout(stdout);
    Point p(1,1);
    const Point q(2,2);
    p.set(4,4);
    cout << p.toString() << endl;
    //q.set(4,4);
    return 0;
}
```

- 1 C version: __Point_set_int_int (Point* this, int nx, int ny).
- 2 C version: __Point_toString_string_const (const Point* this).
- 3 Error: this->m_X = 5, *this is const.
- 4 Okay, member is mutable.
- 5 mutable can be changed in a const method.
- 6 Okay to reassign p.
- 7 Error: const object cannot call non-const methods.

In a real compiler, the mangled names for set and print would be compressed significantly to save space and hence be less understandable to a human reader. Notice that **mutable** members can be modified inside const member functions, but regular data members cannot.

You can think of the const in the signature of print() as a modifier of the invisible this parameter that points to the host object. This means that the memory pointed to by this cannot be changed by the action of the print() function. The reason that the assignment x = 5; produces an error is that it is equivalent to this->x = 5;. The assignment violates the rules of const.

Suppose that you need to work with a project that contains classes that do not use const correctly. When you start to add const to member functions, parameters, and pointers that need it, you may find that those changes generate a cascade of compiler errors that prevent you from building the project until const has been correctly added throughout the project. When const has finally been added to all the correct places, you can say that your classes are **const correct**.

## 2.14 Subobjects

An object can contain another object, in which case the contained object is considered to be a **subobject**. In Example 2.22, each `Square` has two `Point` subobjects.

```
EXAMPLE 2.22 src/subobject/subobject.h

[ . . . ]
class Point {
public:
Point(int xx, int yy) : m_x(xx), m_y(yy) {}
~Point() {
cout << "Point destroyed: ("
<< m_x << ", " << m_y << ")" << endl;
}
private:
int m_x, m_y;
};

class Square {
public:
Square(int ulx, int uly, int lrx, int lry)
: m_UpperLeft(ulx, uly), m_LowerRight(lrx, lry) 1
{}

Square(const Point& ul, const Point& lr) :
m_UpperLeft(ul), m_LowerRight(lr) 2
private:
Point m_UpperLeft, m_LowerRight; 3
};

[ . . . ]
```

- 1 Member initialization is required here because there is no default ctor.
- 2 Initialize members using the implicitly generated Point copy ctor.
- 3 Embedded subobjects.

Whenever an instance of Square is created, each of its subobjects is created with it so that all three objects occupy a contiguous chunk of memory. When a Square instance is destroyed, all its subobjects are also destroyed.

The Square is composed of two Point objects. Because Point has no default constructor,13 you must properly initialize each Point subobject in the member initialization list of Square,14

Example 2.23 is the client code that creates instances of the classes discussed.

```
EXAMPLE 2.23 src/subobject/subobject.cpp

#include "subobject.h"

int main() {
    Square sq(3,4,5,6);
    Point p1(2,3), p2(8, 9);
    Square sq2(p1, p2);
}
```

Even though no destructor was defined for Square, each of its Point subobjects was properly destroyed whenever the containing object was. As you observed in Section 2.5.1, this is an example of composition, which is discussed in more detail in Section 6.9.

```
point destroyed: (8, 9)
point destroyed: (2, 3)
point destroyed: (8, 9)
point destroyed: (2, 3)
point destroyed: (5, 6)
point destroyed: (3, 4)
```

## 2.15 Exercise: Classes

- 1. Examples 2.24 through 2.26 are part of a single program. Use them together for the following problems.

13 Why not?

14 Why can't you simply initialize m_x and m_y here?

### EXAMPLE 2.24 src/early-examples/thing/thing.h

```
#ifndef THING_H_
#define THING_H_

class Thing {
public:
	void set(int num, char c);
	void increment();
	void show();

private:
	int m_Number;
	char m_Character;
};
#endif
```

### EXAMPLE 2.25 src/early-examples/thing/thing.cpp

```
#include <QTextStream>
#include "thing.h"

void Thing::set(int num, char c) {
	m_Number = num;
	m_Character = c;
}

void Thing::increment() {
	++m_Number;
	++m_Character;
}

void Thing::show() {
	QTextStream cout (stdout);
	cout << m_Number << '\t' << m_Character << endl;
}
```

### EXAMPLE 2.26 src/early-examples/thing/thing-demo.cpp

```
#include <TextStream>
#include "thing.h"

void display(Thing t, int n) {
    int i;
    for (i = 0; i < n; ++i)
        t.show();
}

int main() {
    QTextStream cout(stdout);
    Thing t1, t2;
    t1.set(23, 'H');
    t2.set(1234, 'w');
    t1.increment();
    //cout << t1.m_Number;
    display(t1, 3);
    //cout << i << endl;
    t2.show();
    return 0;
}
```

- a. Uncomment the two commented lines of code in Example 2.26, and try to build the program using the commands
  - qmake -project
  - qmake
  - make

Explain the difference between the errors reported by the compiler.

- b. Add public member functions to the definition of the class Thing so that the data members can be kept private, and the client code can still output their values.

- 2. Given the UML diagram in Figure 2.5, define the class, and each member function specified, for an enhanced Fraction class. You can use Example 2.4 as a starting point.

![](img/12fdd2321a174fc4308428425c32fe0d_131_0.png)

FIGURE 2.5 Fraction Class Diagram

Write some client code to test all the new operations and verify that proper calculations are done.

- 3. Suppose that you want to write an application for a company that matches employers and job seekers. A first step would be to design appropriate classes. Look at Figure 2.6 as a starting point. In this diagram, the Person has two subobjects: Employer and Position.

![](img/12fdd2321a174fc4308428425c32fe0d_131_1.png)

FIGURE 2.6 The Company Chart

To do this exercise, you need to use forward class declarations (Section 2.10).

  - a. Write classes for Person, Position, and Employer, as described in Figure 2.6.
  - b. For Person::getPosition() and getEmployer(), create and return something funny if the person has not yet been hired by a company.
  - c. For the hire(...) function, set the Person's state so that future calls to getPosition() and getEmployer() give the correct result.
  - d. In the main() program, create at least two Employers: the “StarFleet Federation” and the “Borg.”
  - e. Create at least two employees: Jean-Luc Picard and Wesley Crusher.
  - f. For each class, write a toString() function that gives you a string representation of the object.
  - g. Write a main program that creates some objects and then prints out each company’s list of employees.

- 4. Critique the design shown in Figure 2.6. What problems do you see with it? In particular, how would you write Employer::getEmployees() or Position::getEmployer()? Suggest how to improve its design.

- 5. Define a class to represent a modern automobile as suggested by Figure 2.7.

![](img/12fdd2321a174fc4308428425c32fe0d_132_0.png)

FIGURE 2.7 Hondurota

Here are some features of this class.

  - In addition to the four named data members, the constructor should initialize the speed. Zero seems reasonable; it would be awkward to construct a moving automobile.
  - The drive() function should be reasonably smart:
    - It should not permit the car to drive if there is no fuel.
    - It should adjust the odometer and the fuel amount correctly.
    - It should return the amount of fuel left in the tank.
    - The addFuel() function should adjust the fuel amount correctly and return the resulting amount of fuel in the tank. addFuel(0) should fill the tank to its capacity.

Write client code to test this class.

- 6. The previous problem really did not use the speed member. The drive() function assumed an average speed and used an average fuel consumption rate. Now use the speed member to make things a bit more realistic. Add a member function to the Hondurota class that has the prototype

```
double highwayDrive(double distance, double speedLimit);
```

The return value is the elapsed time for the trip.

When driving on a highway, it is usually possible to travel at or near the speed limit. Unfortunately, various things happen that can cause traffic to move more slowly—sometimes much more slowly.

Another interesting factor is the effect that changing speed has on the fuel consumption rate. Most modern automobiles have a speed that is optimal for fuel efficiency (e.g., 45 mph). Calculating how long it will take to travel a particular distance on the highway and how much fuel the trip will consume is the job of this new function.

  - Write the function so that it updates the speed, the odometer, and the fuel amount every minute until the given distance has been traveled.
  - Use 45 mph as the speed at which fuel is consumed precisely at the stored m_FuelConsumptionRate.
