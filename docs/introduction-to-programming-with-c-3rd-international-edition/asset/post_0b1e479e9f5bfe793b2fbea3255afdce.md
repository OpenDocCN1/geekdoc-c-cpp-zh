
An aggregation relationship is usually represented as a data field in the aggregating class. For example, the relationship in Figure 10.12 can be represented as follows:

![](img/ee1edca5e149dc7b6a059a942086b278_423_0.png)

Aggregation may exist between objects of the same class. For example, a person may have a supervisor. This is illustrated in Figure 10.13.

![](img/ee1edca5e149dc7b6a059a942086b278_423_1.png)

### FIGURE 10.13 A person may have a supervisor.

In the relationship "a person has a supervisor," as shown in Figure 10.13, a supervisor can be represented as a data field in the Person class, as follows:

```
class Person
{
private:
    Person supervisor; // The type for the data is the class itself
} ...
```

If a person may have several supervisors, as shown in Figure 10.14, you may use an array to store supervisors (for example, 10 supervisors).

![](img/ee1edca5e149dc7b6a059a942086b278_423_2.png)

```
class Person
{
...
private:
    Person supervisors[10];
}
```

### FIGURE 10.14 A person may have several supervisors.

> **Note** Since aggregation and composition relationships are represented using classes in similar ways, we will not differentiate them and call both compositions.

- 10.25 What is object composition?
- 10.26 What is the difference between aggregation and composition?
- 10.27 What is UML notation of aggregation and composition?
- 10.28 Why both aggregation and composition are together referred to as composition?

## 10.9 Case Study: The StackOfIntegers Class

This section designs a class for modeling stacks.

Key Point Recall that a stack is a data structure that holds data in a last-in, first-out fashion, as shown in Figure 10.15.

![](img/ee1edca5e149dc7b6a059a942086b278_424_0.png)

FIGURE 10.15 A stack holds data in a last-in, first-out fashion.

Stacks have many applications. For example, the compiler uses a stack to process function invocations. When a function is invoked, its parameters and local variables are placed in an activation record that is pushed into a stack. When a function calls another function, the new function’s parameters and local variables are placed in a new activation record that is pushed into the stack. When a function finishes its work and returns to its caller, its activation record is released from the stack.

You can define a class to model stacks. For simplicity, assume the stack holds the int values. So, name the stack class StackOfIntegers. The UML diagram for the class is shown in Figure 10.16.

| Member | Description |
|---|---|
| StackOfIntegers | |
| - elements[100]: int | An array to store integers in the stack. |
| - size: int | The number of integers in the stack. |
| + StackOfIntegers() | Constructs an empty stack. |
| + isEmpty(): bool const | Returns true if the stack is empty. |
| + peek(): int const | Returns the integer at the top of the stack without removing it from the stack. |
| + push(value: int): void | Stores an integer into the top of the stack. |
| + pop(): int | Removes the integer at the top of the stack and returns it. |
| + getSize(): int const | Returns the number of elements in the stack. |

FIGURE 10.16 The StackOfIntegers class encapsulates the stack storage and provides the operations for manipulating the stack.

Suppose that the class is available, as defined in Listing 10.14. Let us write a test program in Listing 10.15 that uses the class to create a stack (line 7), stores ten integers 0, 1, 2, ..., and 9 (lines 9–10), and displays them in reverse order (lines 12–13).

### LISTING 10.14 StackOfIntegers.h

```
#ifndef STACK_H
#define STACK_H

class StackOfIntegers
{
public:
   StackOfIntegers();
   bool isEmpty() const;
   int peek() const;
   void push(int value);
   int pop();
   int getSize() const;

private:
   int elements[100];
   int size;
};
#endif
```

### LISTING 10.15 TestStackOfIntegers.cpp

```
#include <iostream>
#include "StackOfIntegers.h"
using namespace std;

int main()
{
   StackOfIntegers stack;

   for (int i = 0; i < 10; i++)
      stack.push(i);

   while (!stack.isEmpty())
      cout << stack.pop() << " ";

   return 0;
}
```

How do you implement the StackOfIntegers class? The elements in the stack are stored in an array named elements. When you create a stack, the array is also created. The no-arg constructor initializes size to 0. The variable size counts the number of elements in the stack, and size – 1 is the index of the element at the top of the stack, as shown in Figure 10.17. For an empty stack, size is 0.

![](img/ee1edca5e149dc7b6a059a942086b278_425_0.png)

FIGURE 10.17 The StackOfIntegers class encapsulates the stack storage and provides the operations for manipulating the stack.

The StackOfIntegers class is implemented in Listing 10.16.

### LISTING 10.16 StackOfIntegers.cpp

```
#include "StackOfIntegers.h"

StackOfIntegers::StackOfIntegers()
{
size = 0;

}

bool StackOfIntegers::isEmpty() const
{
return size == 0;
}

int StackOfIntegers::peek() const
{
return elements[size - 1];
}

void StackOfIntegers::push(int value)
{
elements[size++] = value;
}

int StackOfIntegers::pop()
{
return elements[--size];
}

int StackOfIntegers::getSize() const
{
return size;
}
```

StackOfIntegers header

constructor

initialize size

![](img/ee1edca5e149dc7b6a059a942086b278_426_0.png)

**10.29** When a stack is created, what are the initial values in the `elements` array?
**10.30** When a stack is created, what is the value of variable `size`?

![](img/ee1edca5e149dc7b6a059a942086b278_426_1.png)

## 10.10 Class Design Guidelines

*Class design guidelines are helpful for designing sound classes.*

This chapter is concerned mainly with object-oriented design. While there are many object-oriented methodologies, UML has become the industry-standard notation for object-oriented modeling, and itself leads to a methodology. The process of designing classes calls for identifying the classes and discovering the relationships among them.

You have learned how to design classes from the examples from this chapter and from many other examples in the preceding chapters. Here are some guidelines.

coherent purpose

### 10.10.1 Cohesion

A class should describe a single entity, and all the class operations should logically fit together to support a coherent purpose. You can use a class for students, for example, but you should not combine students and staff in the same class, because students and staff are different entities.

A single entity with too many responsibilities can be broken into several classes to separate responsibilities.

separating responsibilities

### 10.10.2 Consistency

Follow standard programming style and naming conventions. Choose informative names for classes, data fields, and functions. A popular style in C++ is to place the data declaration after the functions, and place constructors before functions.

Choose names consistently. It is a good practice to choose the same names for similar operations using function overloading.

In general, you should consistently provide a public no-arg constructor for constructing a default instance. If a class does not support a no-arg constructor, document the reason. If no constructors are defined explicitly, a public default no-arg constructor with an empty body is assumed.

### 10.10.3 Encapsulation

A class should use the private modifier to hide its data from direct access by clients. This makes the class easy to maintain.

Provide a get function only if you want the field to be readable, and provide a set function only if you want the field to be updatable. A class should also hide functions not intended for client use. Such functions should be defined as private.

### 10.10.4 Clarity

Cohesion, consistency, and encapsulation are good guidelines for achieving design clarity. Additionally, a class should have a clear contract that is easy to explain and easy to understand.

Users can incorporate classes in many different combinations, orders, and environments. Therefore, you should design a class that imposes no restrictions on what the user can do with it or when, design the properties in a way that lets the user set them in any order and with any combination of values, and design functions independently of their order of occurrence. For example, the Loan class in Listing 9.13 contains the functions setLoanAmount, setNumberOfYears, and setAnnualInterestRate. The values of these properties can be set in any order.

You should not declare a data field that can be derived from other data fields. For example, the following Person class has two data fields: birthDate and age. Since age can be derived from birthDate, age should not be declared as a data field.

```
class Person
{
public:
  ...
private:
  Date birthDate;
  int age;
}
```

### 10.10.5 Completeness

Classes are designed for use by many different customers. In order to be useful in a wide range of applications, a class should provide a variety of ways for customization through properties and functions. For example, the string class contains more than 20 functions that are useful for a variety of applications.

### 10.10.6 Instance vs. Static

A variable or function that is dependent on a specific instance of the class should be an instance variable or function. A variable that is shared by all the instances of a class should be declared static. For example, the variable numberOfObjects in Circle in Listing 10.9 is
