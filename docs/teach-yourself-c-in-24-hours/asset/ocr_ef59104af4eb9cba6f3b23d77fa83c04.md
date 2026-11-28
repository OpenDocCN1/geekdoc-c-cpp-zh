The game will have a whole set of farm animals, including horses, cows, dogs, cats, sheep, and so forth. You will create member functions for these classes so that they can act in the ways the child might expect, but for now you'll stub out each method with a simple cout statement.

Stubbing out a function means to write only enough to show that the function was called, leaving the details for later. You do not have to fill in all the details as you work on the problem; the stubs act as placeholders.

# # The Syntax of Derivation

When you create a class that inherits from another class in C++, in the class declaration you put a colon after the class name and specify the access level of the class (public, protected, or private) and the class from which it derives.

Access control is covered later. For now, you use public, as in this example:

```
class Dog : public Mammal
```

This statement creates a derived class called Dog that inherits from the base class Mammal. The Mammal1 program in Listing 16.1 creates a full Dog class derived from Mammal.

# # LISTING 16.1 The Full Text of Mammal1.cpp

```
1: #include <iostream>
2:
3: enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };
4:
5: class Mammal
6: {
7:   public:
8:     // constructors
9:     Mammal();
10:    ~Mammal();
11:
12:    // accessors
13:    int getAge() const;
14:    void setAge(int);
15:    int getWeight() const;
16:    void setWeight();
17:
18:    // other methods
19:    void speak();
20:    void sleep();
21:
22:   protected:
23:    int age;
24:    int weight;
25: };
```