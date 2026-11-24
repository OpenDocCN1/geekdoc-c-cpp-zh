
forms. The new designs inherit all of the characteristics of the general form, saving the architect from having to redraw the common pieces. In some cases she replaces existing parts of a design, such as when she substitutes a wider door for a reception area than appears in the basic secretarial office. The replacement part overrides what was originally specified in the more general form.

In addition to the components of individual floors, the architect can specify characteristics that are common to all floors, such as a color scheme. Each floor will then inherit these general properties. Sometimes she hides or deletes portions of the general properties, such as when she customizes the color scheme for a particular floor that has been rented in advance by a company with its own corporate colors.

## Inheritance and the Object-Oriented Design Process

Now let's consider how a class hierarchy originates in the object-oriented design process. During the problem-solving phase, we discover that we need a class that is a variation of an existing one. For example, in the case study of Chapter 14, we discovered that the Entry class from Chapter 12 was appropriate, but noted that it lacked a ComparedTo member function. We also decided that the class should have a second parameterized constructor that took a Name object and a TimeOfDay object as parameters.

We solved this problem by copying the code for Entry, and then using that copy to create a new class with the extra responsibilities. The result was two classes named Entry that are unrelated. Later, if we find a bug in the original Entry class, we must remember to check the extended class for the same bug. But wouldn't it be nice if a fix or an improvement to the original could be automatically propagated to any derived classes?

We can achieve this goal by making Entry a base class or superclass, and defining the other class as a derived class or subclass of Entry. For example, if we add an email field and responsibilities to Entry, the property of inheritance causes it to be added to all of the derived classes automatically.

- **Base class (superclass)** A class that is extended by one or more derived classes (its subclasses).
- **Derived class (subclass)** A class that is derived from another class (its base class).
- **Inheritance** A mechanism by which one class (a derived class) acquires the properties—the data and operations—of another class (its base class).

In general, you can take an existing class A, the base class, and create from it a new class B, the derived class. The derived class B inherits all of the properties of its base class A. In particular, the data and operations defined for A are now also defined for B. (Notice the is-a relationship—every B is also an A.) The idea is then to specialize class B, usually by adding specific properties to those already inherited from A. To see how this process works, let’s look at an example in C++.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_0.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_1.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_2.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_3.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_4.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_5.png)

FIGURE 15.4 A Hierarchy of Floor Types

## Deriving One Class from Another Class

Let's solve the Entry problem with inheritance. That is, let's create class ExpandedEntry that has the ComparedTo function and the additional parameterized constructor. Here is the specification file for the new class:

```
class ExpandedEntry : public Entry
{
public:
    ExpandedEntry(Name newName, TimeOfDay newTime);
    // Creates an ExpandedEntry object with newName as the name
    // attribute and newTime as the Entry attribute
    RelationType ComparedTo(ExpandedEntry otherEntry);
    // Post: Returns
    // BEFORE if instance's time object is earlier than entry's
    // SAME if they are identical
    // AFTER if instance's time object is later than entry's
}
```

The statement `class ExpandedEntry : public Entry` states that **ExpandedEntry** is derived from **Entry**. The reserved word **public** declares **Entry** to be a public base class of **ExpandedEntry**. As a consequence, all public members of **Entry** (except constructors) are also public members of **ExpandedEntry**. In other words, **Entry**'s member functions **GetNameStr** and **GetTimeStr** can also be invoked for **ExpandedEntry** objects.¹ However, the public part of **ExpandedEntry** specializes the base class by adding the **ComparedTo** function and providing an additional constructor. This relationship is pictured in **FIGURE 15.5**.

Figure 15.5 shows that each **ExpandedEntry** object is an **Entry** object, and more. C++ uses the terms “base class” and “derived class” instead of “superclass” and “subclass.” The terms “superclass” and “subclass” can be confusing because the prefix *sub* usually implies something smaller than the original (for example, a subset of a mathematical set). In contrast, a subclass is often “bigger” than its superclass—that is, it has more data and/or functions.

Figure 15.5 includes arrows between the two ovals labeled **GetNameStr** and **GetTimeStr**. Because **Entry** is a public base class of **ExpandedEntry**, and because **GetNameStr** and **GetTimeStr** are not redefined by **ExpandedEntry**, the two functions available to clients of **ExpandedEntry** are the same as the ones inherited from **Entry**. We use the arrow between the corresponding ovals to indicate this fact. (Notice in FIGURE 15.5 that **Entry**'s constructors are operations on **Entry**, not on **ExpandedEntry**. The **ExpandedEntry** class must have its own constructors.)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1034_0.png)

Figure 15.5 Class Interface Diagram for ExpandedEntry Class

## Specification of the ExpandedEntry Class

Following is the fully documented specification of the **ExpandedEntry** class with the default constructor added. Notice that the preprocessor directive

```
#include "Entry.h"
```

is necessary for the compiler to verify the consistency of the derived class with its base class.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1035_0.png)

## Implementation of the ExpandedEntry Class

When the default constructor of a derived class has no code, the default constructor for the base class is automatically called in its place. Because there are no new data fields in ExpandedEntry to be initialized, it makes sense to let the default constructor for Entry do the work for us. However, we will need a constructor initializer for the new parameterized constructor. We must take the name and time parameters and break them apart, because the constructor for the Entry class takes them as individual values.

```
ExpandedEntry::ExpandedEntry(Name newName, TimeOfDay newTime) :
    Entry(newName.GetFirstName(), newName.GetMiddleName(),
        newName.GetLastName(), newTime.GetHours(),
        newTime.GetMinutes(), newTime.GetSeconds())
{ }
```

The ComparedTo function must compare the time in the instance with the time in the parameter. Now, we have a problem: We don't have access to the time field in the Entry class from the ExpandedEntry class.

With C++, inheritance does not imply unrestricted access. Although a derived class inherits the members of its base class, both private and public, it cannot directly access the private members of the base class. Figure 15.5 shows the variables name and time to be encapsulated within the Entry class. Neither external client code nor ExpandedEntry member functions can refer to these two variables directly. If a derived class could access the private members of its base class, any programmer could then write code to directly inspect or modify the private data, thereby defeating the benefits of encapsulation.

The solution to the problem is to add a getter function to the base class—in this case, Entry. The derived class can then see the value in the field, without having access to it. To make Entry as widely usable as possible, we should add two getter functions: GetTime and GetName.

We use GetTime to access the time in the instance and the time in the parameter.

```
RelationType ExpandedEntry::ComparedTo(ExpandedEntry otherEntry)
{
    return (GetTime().ComparedTo(otherEntry.GetTime()));
}
```

This little Return statement illustrates two important concepts. First, the function GetTime by itself applies to the class instance. Second, to get the time in the parameter, GetTime must be explicitly applied to it. Because we are adding getter functions to the class, we can remove the functions that return the name and time as strings. Users would then have the tools to format name and time themselves.

Following is the specification file for the revised Entry class.
