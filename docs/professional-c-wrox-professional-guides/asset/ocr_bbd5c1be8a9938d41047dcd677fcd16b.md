```
#include "CarFactory.h"
// Initialize the count to zero when the factory is created.
CarFactory::CarFactory() : mNumCarsInProduction(0) {}
// Increment the number of cars in production and return the new car.
Car* CarFactory::requestCar()
{
    mNumCarsInProduction++;
    return createCar();
}

int CarFactory::getNumCarsInProduction() const
{
    return mNumCarsInProduction;
}

Car* FordFactory::createCar()
{
    return new Ford();
}

Car* ToyotaFactory::createCar()
{
    return new Toyota();
}
```

Code snippet from CarFactory/CarFactory.cpp

The implementation approach used in this example is called an *abstract factory* because the type of object created depends on which *concrete subclass* of the factory class is being used. A similar pattern can be implemented in a single class instead of a class hierarchy. In that case, a single `create()` method takes a type or string parameter from which it decides which object to create. For example, a `CarFactory` object would provide a `buildCar()` method that takes a string representing the type of car and constructs the appropriate type. The Microsoft MFC library uses such a concept. MFC has a function called `CRunTimeClass::CreateObject()` which accepts one parameter, a string which is the name of the class of which you want to create an object. The `CreateObject()` method is compiled into the MFC library in binary form, but still, due to the factory pattern, it is able to create objects of types unknown at the time the library was compiled.

> Factory methods are one way to implement virtual constructors: methods that create objects of different types. For example, the `buildCar()` method creates both Toyotas and Fords, depending on the concrete factory object on which it is called.

# Using a Factory

The simplest way to use a factory is to instantiate it and to call the appropriate method, as in the following piece of code:

```
ToyotaFactory myFactory;
Car* myCar = myFactory.requestCar();
```