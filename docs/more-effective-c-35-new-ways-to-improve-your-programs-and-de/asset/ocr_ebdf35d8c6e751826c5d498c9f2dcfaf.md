```
```cpp
Lizard& Lizard::operator=(const Lizard& rhs)
{
    if (this == &rhs) return *this;

    Animal::operator=(rhs); // error! attempt to call
    // private function. But
    // Lizard::operator= must
    // call this function to
    // assign the Animal parts
    // of *this!
    ...
}
```
```

We can solve this latter problem by declaring Animal::operator= protected, but the conundrum of allowing assignments between Animal objects while preventing partial assignments of Lizard and Chicken objects through Animal pointers remains. What's a poor programmer to do?

The easiest thing is to eliminate the need to allow assignments between Animal objects, and the easiest way to do that is to make Animal an abstract class. As an abstract class, Animal can't be instantiated, so there will be no need to allow assignments between Animals. Of course, this leads to a new problem, because our original design for this system presupposed that Animal objects were necessary. There is an easy way around this difficulty. Instead of making Animal itself abstract, we create a new class — AbstractAnimal, say — consisting of the common features of Animal, Lizard, and Chicken objects, and we make *that* class abstract. Then we have each of our concrete classes inherit from AbstractAnimal. The revised hierarchy looks like this.

![](bbox=[0.182, 0.582, 0.818, 0.722])

and the class definitions are as follows:

```
```cpp
class AbstractAnimal {
protected:
    AbstractAnimal& operator=(const AbstractAnimal& rhs);

public:
    virtual ~AbstractAnimal() = 0; // see below
    ...
};
```
```