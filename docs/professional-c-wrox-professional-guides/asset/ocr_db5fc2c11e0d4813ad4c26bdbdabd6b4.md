```
{
};
int main()
{
    DogBird myConfusedAnimal;
    myConfusedAnimal.eat(); // BUG! Ambiguous call to method eat()
    return 0;
}
Code snippet from DogBird\\nDogBird.cpp
```

The solution to the ambiguity is to either explicitly upcast the object, essentially hiding the undesired version of the method from the compiler, or to use a disambiguation syntax. For example, the following code shows two ways to invoke the Dog version of eat():

```
static_cast<Dog*>(myConfusedAnimal).eat(); // Slices, calling Dog::eat()
myConfusedAnimal.Dog::eat(); // Calls Dog::eat()
Code snippet from DogBird\\nDogBird.cpp
```

Methods of the subclass itself can also explicitly disambiguate between different methods of the same name by using the same syntax used to access parent methods, the :: operator. For example, the DogBird class could prevent ambiguity errors in other code by defining its own eat() method. Inside this method, it would determine which parent version to call.

```
void DogBird::eat()
{
    Dog::eat(); // Explicitly call Dog's version of eat()
}
Code snippet from DogBird\\nDogBird.cpp
```

Another way to provoke ambiguity is to inherit from the same class twice. For example, if the Bird class inherited from Dog for some reason, the code for DogBird would not compile because Dog becomes an ambiguous base class.

```
class Dog {};
class Bird : public Dog {};
class DogBird : public Bird, public Dog(); // BUG! Dog is an ambiguous base class.
```

Most occurrences of ambiguous base classes are either contrived “what-if” examples, as in the preceding, or arise from untidy class hierarchies. Figure 8-8 shows a class diagram for the preceding example, indicating the ambiguity.

Ambiguity can also occur with data members. If Dog and Bird both had a data member with the same name, an ambiguity error would occur when client code attempted to access that member.

![](bbox=[0.8, 0.76, 0.95, 0.9])