
make age and weight public, but that is not desirable. You don't want other classes accessing these data members directly.

What you want is to make the data visible to this class and its derived classes, which is accomplished by protected. Protected data members and functions are fully visible to derived classes, but are otherwise private.

There are three access specifiers: public, protected, and private. If a function has an instance of a class, it can access all the public member data and functions of that class. The member functions of a class, however, can access all the private data members and functions of any class from which they derive.

Therefore, the function Dog::wagTail() can access the private data breed and can access the protected data in the Mammal class.

Even if other classes are layered between Mammal and Dog (for example, DomesticAnimals), the Dog class will still be able to access the protected members of Mammal, assuming that these other classes have public inheritance.

The Mammal2 program in Listing 16.2 demonstrates how to create objects of type Dog and access its data and member functions.

### LISTING 16.2 The Full Text of Mammal2.cpp

```cpp
#include <iostream>

enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };

class Mammal
{
  public:
    // constructors
    Mammal(): age(2), weight(5) {}
    ~Mammal() {}

    // accessors
    int getAge() const { return age; }
    void setAge(int newAge) { age = newAge; }
    int getWeight() const { return weight; }
    void setWeight(int newWeight) { weight = newWeight; }

    // other methods
    void speak() const { std::cout << "Mammal sound!\n"; }
    void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }

  protected:
    int age;
    int weight;
};

class Dog : public Mammal
{
  public:
    // constructors
    Dog(): breed(YORKIE) {}
    ~Dog() {}

    // accessors
    BREED getBreed() const { return breed; }
    void setBreed(BREED newBreed) { breed = newBreed; }

    // other methods
    void wagTail() { std::cout << "Tail wagging ...\n"; }
    void begForFood() { std::cout << "Begging for food ...\n"; }

  private:
    BREED breed;
};

int main()
{
    Dog fido;
    fido.speak();
    fido.wagTail();
    std::cout << "Fido is " << fido.getAge() << " years old\n";
    return 0;
}
```

When you run Mammal2, this output appears:

```
Mammal sound!
Tail wagging ...
Fido is 2 years old
```

On lines 5–25, the Mammal class is declared with several inline member functions. On lines 27–44, the Dog class is declared as a derived class of Mammal. These declarations give all Dog objects an age, weight, and breed.

On line 48, a Dog is declared called fido, which inherits all the attributes of a Mammal and the attributes of a Dog. Thus, fido knows how to wagTail(), speak(), and sleep().

## Constructors and Destructors

An important aspect to understand about inheritance in C++ is that more than one constructor is called when an object of a derived class is created.

Dog objects are Mammal objects. When fido was created in the Mammal2 program, his base class constructor was called first, creating a Mammal, and then the Dog constructor was called, completing the construction of the Dog object. Because fido was created with no parameters, the default constructor was called in each case.

When the fido object is destroyed, the Dog destructor is called first, followed by the destructor for the Mammal part of Fido. Each destructor is given an opportunity to clean up after its own part of the object. Constructors are called in order of inheritance. Destructors are called in reverse order of inheritance.

The Mammal3 program in Listing 16.3 demonstrates how constructors and destructors are called for objects belonging to derived classes.

### LISTING 16.3 The Full Text of Mammal3.cpp

```cpp
#include <iostream>

enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };

class Mammal
{
public:
  // constructors
  Mammal();
  ~Mammal();

  // accessors
  int getAge() const { return age; }
  void setAge(int newAge) { age = newAge; }
  int getWeight() const { return weight; }
  void setWeight(int newWeight) { weight = newWeight; }

  // other methods
  void speak() const { std::cout << "Mammal sound!\n"; }
  void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }

protected:
  int age;
  int weight;
};

class Dog : public Mammal
{
public:
  // constructors
  Dog();
  ~Dog();

  // accessors
  BREED getBreed() const { return breed; }
  void setBreed(BREED newBreed) { breed = newBreed; }

  // other methods
  void wagTail() { std::cout << "Tail wagging ...\n"; }
  void begForFood() { std::cout << "Begging for food ...\n"; }

private:
  BREED breed;
};

Mammal::Mammal():
    age(1),
    weight(5)
{
    std::cout << "Mammal constructor ...\n";
}

Mammal::~Mammal()
{
    std::cout << "Mammal destructor ...\n";
}

Dog::Dog():
    breed(YORKIE)
{
    std::cout << "Dog constructor ...\n";
}

Dog::~Dog()
{
    std::cout << "Dog destructor ...\n";
}

int main()
{
    Dog fido; // create a dog
    fido.speak();
    fido.wagTail();
    std::cout << "Fido is " << fido.getAge() << " years old\n";
    return 0;
}
```

Here's the program's output:

```
Mammal constructor ...
Dog constructor ...
Tail wagging
Fido is 1 years old
Dog destructor ...
Mammal destructor ...
```

The Mammal3 program displays text as constructors and destructors are called.
When fido is created, Mammal's constructor is called, and then Dog's constructor.
At that point the Dog fully exists, and its member functions can be called. When fido goes out of scope the main() function ends on line 76, Dog's destructor is called, followed by a call to Mammal's destructor.

## Passing Arguments to Base Constructors

It is possible that you’ll want to overload the constructor of Mammal to set a specific age and overload the Dog constructor to set a breed. How do you get the age and weight parameters passed up to the right constructor in Mammal? What if Dog needs to initialize weight but Mammal doesn’t?

Base class initialization can be performed during class initialization by writing the base class name followed by the parameters expected by the base class, as shown in the Mammal4 program (Listing 16.4).

### LISTING 16.4 The Full Text of Mammal4.cpp

```cpp
#include <iostream>

enum BREED { YORKIE, CAIRN, DANDIE, SHETLAND, DOBERMAN, LAB };

class Mammal
{
public:
  // constructors
  Mammal();
  Mammal(int age);
  ~Mammal();

  // accessors
  int getAge() const { return age; }
  void setAge(int newAge) { age = newAge; }
  int getWeight() const { return weight; }
  void setWeight(int newWeight) { weight = newWeight; }

  // other methods
  void speak() const { std::cout << "Mammal sound!\n"; }
  void sleep() const { std::cout << "Shhh. I'm sleeping.\n"; }

protected:
  int age;
  int weight;
};

class Dog : public Mammal
{
public:
  // constructors
  Dog();
  Dog(int age);
  Dog(int age, int weight);
  Dog(int age, BREED breed);
  Dog(int age, int weight, BREED breed);
  ~Dog();

  // accessors
  BREED getBreed() const { return breed; }
  void setBreed(BREED newBreed) { breed = newBreed; }

  // other methods
  void wagTail() { std::cout << "Tail wagging ...\n"; }
  void begForFood() { std::cout << "Begging for food ...\n"; }

private:
  BREED breed;
};

Mammal::Mammal():
    age(1),
    weight(5)
{
    std::cout << "Mammal constructor ...\n";
}

Mammal::Mammal(int age):
    age(age),
    weight(5)
{
    std::cout << "Mammal(int) constructor ...\n";
}

Mammal::~Mammal()
{
    std::cout << "Mammal destructor ...\n";
}

Dog::Dog():
    Mammal(),
    breed(YORKIE)
{
    std::cout << "Dog constructor ...\n";
}

Dog::Dog(int age):
    Mammal(age),
    breed(YORKIE)
{
    std::cout << "Dog(int) constructor ...\n";
}

Dog::Dog(int age, int newWeight):
    Mammal(age),
    breed(YORKIE)
{
    weight = newWeight;
    std::cout << "Dog(int, int) constructor ...\n";
}

Dog::Dog(int age, int newWeight, BREED breed):
    Mammal(age),
    breed(breed)
{
    weight = newWeight;
    std::cout << "Dog(int, int, BREED) constructor ...\n";
}
```
