# Chapter 26 quiz solution

1. When does the destructor for a superclass get run?
A. Only when the object is destroyed via a call to delete on a pointer to the superclass
B. Prior to the destructor of the subclass being called
C. After the destructor of the subclass is called
D. While the destructor of the subclass is called

2. Given the following class hierarchy, what would you need to do in the constructor for Cat?

```
class Mammal {
  public:
    Mammal (const string& species_name);
};

class Cat : public Mammal
{
  public:
    Cat ();
};
```

A. Nothing special
B. Use the initializer list to call Mammal's constructor with an argument of "cat"
C. Call Mammal's constructor from within the Cat constructor with an argument of "cat"
D. You should remove the Cat constructor and use the default constructor, which will solve this problem for you

3. What is wrong with the following class definition?

```
class Nameable
{
  virtual string getName ();
};
```

A. It doesn't make the getName method public
B. It doesn't have a virtual destructor
C. It doesn't have an implementation getName, but it doesn't declare getName to be pure virtual
D. All of the above

4. When you declare a virtual method in an interface class, what does a function need to do to be able to use the interface method to call a method on a subclass?
A. Take the interface as a pointer (or a reference)
B. Nothing, it can just copy the object
C. It needs to know the name of the subclass to call the method on
D. I'm lost! What's a virtual method?

5. How does inheritance improve reuse?
A. By allowing code to inherit methods from its superclasses
B. By allowing a superclass to implement virtual methods for a subclass
C. By allowing code to be written expecting an interface, rather than a concrete class, allowing new classes to implement the interface and use that old code
D. By allowing new classes to inherit the traits of a concrete class that can be used with virtual methods

6. Which of the following is a correct statement about class access levels?
A. A subclass can access only public methods and data of its parent class