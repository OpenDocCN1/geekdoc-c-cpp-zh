the properties of its base class A. In particular, the data and operations defined for A are now also defined for B. (Notice the is-a relationship—every B is also an A.) The idea is then to specialize class B, usually by adding specific properties to those already inherited from A. To see how this process works, let's look at an example in C++.

# Deriving One Class from Another Class

Let's solve the Entry problem with inheritance. That is, let's create class ExpandedEntry that has the ComparedTo function and the additional parameterized constructor. Here is the specification file for the new class:

```
class ExpandedEntry : public Entry
{
public:
  ExpandedEntry(Name newName, TimeOfDay newTime);
  // Creates an ExpandedEntry object with newName as the name
  // attribute and newEntry as the Entry attribute
  RelationType ComparedTo(ExpandedEntry otherEntry);
  // Post: Returns
  // BEFORE if instance's time object is earlier than entry's
  // SAME if they are identical
  // AFTER if instance's time object is later than entry's
}
```

The statement

```
class ExpandedEntry : public Entry
```

states that ExpandedEntry is derived from Entry. The reserved word public declares Entry to be a public base class of ExpandedEntry. As a consequence, all public members of Entry (except constructors) are also public members of ExpandedEntry. In other words, Entry's member functions GetNameStr and GetTimeStr can also be invoked for ExpandedEntry objects. However, the public part of ExpandedEntry specializes the base class by adding the ComparedTo function and providing an additional constructor. This relationship is pictured in Figure 15.5.

Figure 15.5 shows that each ExpandedEntry object is an Entry object, and more. C++ uses the terms "base class" and "derived class" instead of "superclass" and "subclass." The terms "superclass" and "subclass" can be confusing because the prefix sub usually implies something smaller than the original (for example, a subset of a mathematical set). In contrast, a subclass is often "bigger" than its superclass—that is, it has more data and/or functions.

Figure 15.5 includes arrows between the two ovals labeled GetNameStr and GetTimeStr. Because Entry is a public base class of ExpandedEntry, and because GetNameStr and

1. If a class declaration omits the word public and begins as
class DerivedClass : BaseClass
or if it explicitly uses the word private,
class DerivedClass : private BaseClass
then BaseClass is called a private base class of DerivedClass. Public members of BaseClass are not public
members of derivedClass. That is, clients of DerivedClass cannot invoke BaseClass operations on derivedClass
objects. We do not work with private base classes in this book.