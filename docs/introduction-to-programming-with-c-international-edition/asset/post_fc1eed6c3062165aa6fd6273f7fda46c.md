
```
double BMI::getWeight() const
{
   return weight;
}
double BMI::getHeight() const
{
   return height;
}
```

## Procedural versus Object-Oriented Paradigms

The mathematic formula for computing the BMI using weight and height is given in Section 3.7, “Case Study: Computing Body Mass Index.” The instance function getBMI() returns the BMI. Since the weight and height are instance data fields of the object, the getBMI() function can use these properties to compute the BMI for the object.

The instance function getStatus() returns a string that interprets the BMI. The interpretation is also given in Section 3.7.

This example demonstrates the advantages of using the object-oriented over the procedural paradigm. The procedural paradigm focuses on designing functions. The object-oriented paradigm couples data and functions together into objects. Software design using the object-oriented paradigm focuses on objects and operations on objects. The object-oriented approach combines the power of the procedural paradigm with an added dimension that integrates data with operations into objects.

In procedural programming, data and operations on the data are separate, and this methodology requires sending data to functions. Object-oriented programming places data and the operations that pertain to them within a single entity called an object; this approach solves many of the problems inherent in procedural programming. The object-oriented programming approach organizes programs in a way that mirrors the real world, in which all objects are associated with both attributes and activities. Using objects improves software reusability and makes programs easier to develop and easier to maintain.

## 10.21 What is the output of the following code?

```
#include <iostream>
#include <string>
#include "BMI.h"
using namespace std;

int main()
{
   string name("John Doe");
   BMI bmi(name, 18, 145, 70);
   name[0] = 'P';
   cout << "name from bmi.getName() is " << bmi.getName() <<
      endl;
   cout << "name is " << name << endl;

   return 0;
}
```

## 10.22 In the following code, what will be the output from a.s and b.k in the main function?

```
#include <iostream>
#include <string>
using namespace std;
class A
{
public:
A()
{
s = "John";
}
string s;
}
class B
{
public:
B()
{
k = 4;
};
int k;
};
int main()
{
A a;
cout << a.s << endl;
B b;
cout << b.k << endl;
return 0;
}
```

## 10.23 What is wrong in the following code?

```
#include <iostream>
#include <string>
using namespace std;
class A
{
public:
A() { };
string s("abc");
};
int main()
{
A a;
cout << a.s << endl;
return 0;
}
```

## 10.24 What is wrong in the following code?

```
#include <iostream>
#include <string>
using namespace std;
class A
{
    public:
        A() {};
    private:
        string s;
    };

    int main()
    {
        A a;
        cout << a.s << endl;
        return 0;
    }
```

## 10.8 Object Composition

*An object can contain another object. The relationship between the two is called composition.*

aggregation
has-a relationship

In Listing 10.11, you defined the BMI class to contain a string data field. The relationship between BMI and string is composition.

Composition is actually a special case of the aggregation relationship. Aggregation models has-a relationships and represents an ownership relationship between two objects. The owner object is called an aggregating object and its class an aggregating class. The subject object is called an aggregated object and its class an aggregated class.

composition

An object may be owned by several other aggregating objects. If an object is exclusively owned by an aggregating object, the relationship between the object and its aggregating object is referred to as composition. For example, “a student has a name” is a composition relationship between the Student class and Name class, whereas “a student has an address” is an aggregation relationship between the Student class and the Address class, since an address may be shared by several students. In UML, a filled diamond is attached to an aggregating class (e.g., Student) to denote the composition relationship with an aggregated class (e.g., Name), and an empty diamond is attached to an aggregating class (e.g., Student) to denote the aggregation relationship with an aggregated class (e.g., Address), as shown in Figure 10.12.

![](img/a3e51f581794c1a71fc8822a36605679_422_0.png)

FIGURE 10.12 A student has a name and an address.

multiplicity

Each class involved in a relationship may specify a multiplicity. A multiplicity could be a number or an interval that specifies how many objects of the class are involved in the relationship. The character * means an unlimited number of objects, and the interval m .. n means that the number of objects should be between m and n, inclusive. In Figure 10.12, each student has only one address, and each address may be shared by up to three students. Each student has one name, and a name is unique for each student.

An aggregation relationship is usually represented as a data field in the aggregating class. For example, the relationship in Figure 10.12 can be represented as follows:

![](img/a3e51f581794c1a71fc8822a36605679_423_0.png)

Aggregation may exist between objects of the same class. For example, a person may have a supervisor. This is illustrated in Figure 10.13.

![](img/a3e51f581794c1a71fc8822a36605679_423_1.png)

FIGURE 10.13 A person may have a supervisor.

In the relationship “a person has a supervisor,” as shown in Figure 10.13, a supervisor can be represented as a data field in the Person class, as follows:

```
class Person
{
private:
    Person supervisor; // The type for the data is the class itself
} ...
```

If a person may have several supervisors, as shown in Figure 10.14, you may use an array to store supervisors (for example, 10 supervisors).

![](img/a3e51f581794c1a71fc8822a36605679_423_2.png)

FIGURE 10.14 A person may have several supervisors.

> **Note**
> Since aggregation and composition relationships are represented using classes in similar ways, we will not differentiate them and call both compositions.

- 10.25 What is object composition?
- 10.26 What is the difference between aggregation and composition?
- 10.27 What is UML notation of aggregation and composition?
- 10.28 Why both aggregation and composition are together referred to as composition?

## 10.9 Case Study: The StackOfIntegers Class

This section designs a class for modeling stacks.

Recall that a stack is a data structure that holds data in a last-in, first-out fashion, as shown in Figure 10.15.

![](img/a3e51f581794c1a71fc8822a36605679_424_0.png)

FIGURE 10.15 A stack holds data in a last-in, first-out fashion.

Stacks have many applications. For example, the compiler uses a stack to process function invocations. When a function is invoked, its parameters and local variables are placed in an activation record that is pushed into a stack. When a function calls another function, the new function's parameters and local variables are placed in a new activation record that is pushed into the stack. When a function finishes its work and returns to its caller, its activation record is released from the stack.

You can define a class to model stacks. For simplicity, assume the stack holds the int values. So, name the stack class StackOfIntegers. The UML diagram for the class is shown in Figure 10.16.

| Member | Description |
|---|---|
| -elements[100]: int | An array to store integers in the stack. |
| -size: int | The number of integers in the stack. |
| +StackOfIntegers() | Constructs an empty stack. |
| +isEmpty(): bool const | Returns true if the stack is empty |
| +peek(): int const | Returns the integer at the top of the stack without removing it from the stack. |
| +push(value: int): void | Stores an integer into the top of the stack. |
| +pop(): int | Removes the integer at the top of the stack and returns it. |
| +getSize(): int const | Returns the number of elements in the stack. |

FIGURE 10.16 The StackOfIntegers class encapsulates the stack storage and provides the operations for manipulating the stack.

Suppose that the class is available, as defined in Listing 10.14. Let us write a test program in Listing 10.15 that uses the class to create a stack (line 7), stores ten integers 0, 1, 2, ..., and 9 (lines 9-10), and displays them in reverse order (lines 12-13).

## LISTING 10.14 StackOfIntegers.h

```
#ifndef STACK_H
#define STACK_H


```
