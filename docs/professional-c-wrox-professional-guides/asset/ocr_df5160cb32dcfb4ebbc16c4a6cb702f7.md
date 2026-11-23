again determines which class's version of the method to call. It calls eatBy() on the run-time type of the inPrey object. Note that the run-time type of this is always the same as the compile-time type so that the compiler can call the correct overloaded version of eatBy() for the argument (in this case Bear).

Following are the class definitions for the Animal hierarchy using double dispatch. Note that forward class declarations are necessary because the base class uses references to the subclasses.

```
// forward declarations
class Fish;
class Bear;
class Dinosaur;
class Animal
{
public:
    virtual bool eats(const Animal& inPrey) const = 0;
    virtual bool eatBy(const Bear& inBear) const = 0;
    virtual bool eatBy(const Fish& inFish) const = 0;
    virtual bool eatBy(const Dinosaur& inDinosaur) const = 0;
};
class Bear : public Animal
{
public:
    virtual bool eats(const Animal& inPrey) const;
    virtual bool eatBy(const Bear& inBear) const;
    virtual bool eatBy(const Fish& inFish) const;
    virtual bool eatBy(const Dinosaur& inDinosaur) const;
};
class Fish : public Animal
{
public:
    virtual bool eats(const Animal& inPrey) const;
    virtual bool eatBy(const Bear& inBear) const;
    virtual bool eatBy(const Fish& inFish) const;
    virtual bool eatBy(const Dinosaur& inDinosaur) const;
};
class Dinosaur : public Animal
{
public:
    virtual bool eats(const Animal& inPrey) const;
    virtual bool eatBy(const Bear& inBear) const;
    virtual bool eatBy(const Fish& inFish) const;
    virtual bool eatBy(const Dinosaur& inDinosaur) const;
};
```

Code snippet from DoubleDispatch/DoubleDispatch.cpp

The implementations follow. Note that each Animal subclass implements the eats() method in the same way, but it cannot be factored up into the parent class. The reason is that if you attempt to do so, the compiler won't know which overloaded version of the eatBy() method to call because *this would be an Animal, not a particular subclass. Method overload resolution is determined according to the compile-time type of the object, not its run-time type.