```
#include <iostream>
using namespace std;

class DomesticAnimal
{
public:
    virtual void eat()
    {
        cout << "Animal eating: Munch munch." << endl;
    }
};

class Cow:public DomesticAnimal
{
public:
    void giveMilk()
    {
        cout << "Cow giving milk." << endl;
    }
};

class Dog:public DomesticAnimal
{
public:
    void guardHouse()
    {
        cout << "Dog guarding house." << endl;
    }
};
```

Note that the eat member function has been declared as a virtual member function in order to make all the classes polymorphic.

Many applications work with collections, usually arrays of objects belonging to the same inheritance hierarchy. For example, our farm may have two cows and two dogs, which can be stored in an array as follows:

```
DomesticAnimal *a[4] = {new Dog, new Cow,
                         new Dog, new Cow
                        };
```

We have to use an array of pointers since an array of DomesticAnimal would not be able to hold Dog or Cow objects, either of which would normally require more storage than a DomesticAnimal. Now suppose that we wanted to go through the entire array of animals and milk all the cows. We couldn't just go through the array with a loop such as

```
for (int k = 0; k < 4; k++)
    a[k]->giveMilk();
```

for then we would cause run-time errors whenever a[k] points to a Dog. A dynamic_cast will take a pointer such as a[k], look at the actual type of the object being pointed to, and return the address of the object if the object matches the target type of the dynamic_cast. If the object does not match the target type of the cast, then 0 is returned in place of the