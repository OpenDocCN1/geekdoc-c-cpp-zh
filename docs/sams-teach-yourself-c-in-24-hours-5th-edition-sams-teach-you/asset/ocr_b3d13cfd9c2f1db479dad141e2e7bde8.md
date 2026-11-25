In Listing 16.4, Mammal's constructor has been overloaded on line 10 to take an integer, the Mammal object's age. The implementation on lines 58-63 initializes age with the value passed into the constructor, and weight with the value 5.

Dog has overloaded five constructors on lines 32-36. The first is the default constructor. The second takes the age, which is the same parameter that the Mammal constructor takes. The third constructor takes both the age and the weight; the fourth takes the age and breed; and the fifth takes the age, weight, and breed.

Note that on line 71, Dog's default constructor calls Mammal's default constructor. Although it is not strictly necessary to do this, it serves as documentation that you intended to call the base constructor, which takes no parameters. The base constructor would be called in any case, but actually doing so makes your intentions explicit.

The implementation for the Dog constructor, which takes an integer, is on lines 77-82. In its initialization phase (lines 78-79), dog initializes its base class, passing in the parameter; and then it initializes its breed.

Another Dog constructor is on lines 84-90. This one takes two parameters. It initializes its base class by calling the appropriate constructor, but this time also assigns weight to its base class's variable weight. Note that you cannot assign to the base class variable in the initialization phase. So, you cannot write this code:

```
```cpp
Dog::Dog(int age, int newWeight):
Mammal(age),
breed(YORKIE),
weight(newWeight) // error!
{
    std::cout << "Dog(int, int) constructor ...\n";
}
```
```

Why? You are not allowed to initialize a value in the base class. Similarly, you may not write the following:

```
```cpp
Dog::Dog(int newAge, int newWeight):
Mammal(newAge, newWeight), // error!
breed(YORKIE)
{
    std::cout << "Dog(int, int) constructor ...\n";
}
```
```

Mammal does not have a constructor that takes the weight parameter. You must do this assignment within the body of the Dog constructor.

```
```cpp
Dog::Dog(int newAge, int weight):
Mammal(newAge), // base constructor
```
```