
Now, suppose that there is one CarFactory object in a program. When code in the program, such as a car dealer, wants a new car, it calls buildCar() on the CarFactory object. Depending on whether that car factory was really a ToyotaFactory or a FordFactory, the code would get either a Toyota or a Ford. Figure 29-4 shows the objects in a car dealer program using a ToyotaFactory.

![](img/54b594caaf7430c479dc1b5dd490a4e6_1027_0.png)

Figure 29-5 shows the same program, but with a FordFactory instead of a ToyotaFactory. Note that the CarDealer object and its relationship with the factory stay the same.

![](img/54b594caaf7430c479dc1b5dd490a4e6_1027_1.png)

This example demonstrates the main benefit: You can use polymorphism with factories. When you ask the car factory for a car, you might not know whether it's a Toyota factory or a Ford factory, but either way it will give you a Car that you can drive. This approach leads to easily extensible programs; simply changing the factory instance can allow the program to work on a completely different set of objects and classes.

## Implementation of a Factory

One reason for using factories is if the type of the object you want to create depends on some condition. For example, if you are a dealer who needs a car right away, you might want to put your order into the factory that has the fewest requests, regardless of whether the car you eventually get is a Toyota or a Ford. The following implementation shows how to write such factories in C++.

The first thing you'll need is the hierarchy of cars. To keep this example simple, the Car class simply has an abstract method that returns a description of the car. Both Car subclasses are also defined in the following example:

```
#include <iostream>

class Car
{
public:
    virtual void info() = 0;
};

class Ford : public Car
{
    public:
        virtual void info() { std::cout << "Ford" << std::endl; }
};
class Toyota : public Car
{
    public:
        virtual void info() { std::cout << "Toyota" << std::endl; }
};
```

Code snippet from CarFactory/Car.h

The CarFactory base class is a bit more interesting. Each factory keeps track of the number of cars in production. When the public requestCar() method is called, the number of cars in production at the factory is increased by one, and calling the pure virtual createCar() method returns a new car. The idea is that individual factories will override createCar() to return the appropriate type of car. The CarFactory itself implements requestCar(), which takes care of updating the number of cars in production. CarFactory also provides a public method to query the number of cars being produced at each factory.

The class definitions for the CarFactory class and subclasses are shown here:

![](img/54b594caaf7430c479dc1b5dd490a4e6_1028_0.png)

```
#include "Car.h"
class CarFactory
{
    public:
        CarFactory();
        Car* requestCar();
        int getNumCarsInProduction() const;
    protected:
        virtual Car* createCar() = 0;
    private:
        int mNumCarsInProduction;
};
class FordFactory : public CarFactory
{
    protected:
        virtual Car* createCar();
};
class ToyotaFactory : public CarFactory
{
    protected:
        virtual Car* createCar();
};
```

Code snippet from CarFactory/CarFactory.h

As you can see, the subclasses simply override createCar() to return the specific type of car that they produce. The implementation of the CarFactory hierarchy is as follows:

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

## Using a Factory

The simplest way to use a factory is to instantiate it and to call the appropriate method, as in the following piece of code:

```
ToyotaFactory myFactory;
Car* myCar = myFactory.requestCar();
```

A more interesting example makes use of the virtual constructor idea to build a car in the factory that has the fewest cars in production. To do this, you will need a function that looks at several factories and chooses the least busy one, such as the following function:

![](img/54b594caaf7430c479dc1b5dd490a4e6_1030_0.png)

```
shared_ptr<CarFactory> getLeastBusyFactory(
    const vector<shared_ptr<CarFactory>>& inFactories)
{
    if (inFactories.size() == 0)
        return nullptr;
    shared_ptr<CarFactory> bestSoFar = inFactories[0];
    for (size_t i = 1; i < inFactories.size(); ++i) {
        if (inFactories[i]->getNumCarsInProduction() <
            bestSoFar->getNumCarsInProduction()) {
            bestSoFar = inFactories[i];
        }
    }
    return bestSoFar;
}
```

Code snippet from CarFactory/CarFactoryTest.cpp

The following code makes use of this function to build 10 cars, whatever brand they might be, from the currently least busy factory.

![](img/54b594caaf7430c479dc1b5dd490a4e6_1030_1.png)

```
vector<shared_ptr<CarFactory>> factories;
// Create 3 Ford Factories and 1 Toyota factory.
auto factory1 = make_shared<FordFactory>();
auto factory2 = make_shared<FordFactory>();
auto factory3 = make_shared<FordFactory>();
auto factory4 = make_shared<ToyotaFactory>();
// To get more interesting results, preorder some cars.
factory1->requestCar();
factory2->requestCar();
factory2->requestCar();
factory4->requestCar();
// Add factories to a vector.
factories.push_back(factory1);
factories.push_back(factory2);
factories.push_back(factory3);
factories.push_back(factory4);
// Build 10 cars from the least busy factory.
for (size_t i = 0; i < 10; ++i) {
    shared_ptr<CarFactory> currentFactory = getLeastBusyFactory(factories);
    shared_ptr<Car> theCar(currentFactory->requestCar());
    theCar->info();
}
```

Code snippet from CarFactory/CarFactoryTest.cpp

When executed, the program will print out the make of each car produced:

```
Ford
Ford
Toyota
Ford
Ford
Ford
Toyota
Ford
Ford
```

The results are rather predictable because the loop effectively iterates through the factories in a round-robin fashion. However, one could imagine a scenario where multiple dealers are requesting cars, and the current status of each factory isn’t quite so predictable.

## Other Uses of Factories

You can also use the factory pattern for more than just modeling real-world factories. For example, consider a word processor in which you want to support documents in different languages, where each document uses a single language. There are many aspects of the word processor in which the choice of document language requires different support: the character set used in the document (whether or not accented characters are needed), the spellchecker, the thesaurus, and the way the document is displayed to name a few. You could use factories to design a clean word processor by writing an abstract LanguageFactory superclass and concrete factories for each language of interest, such as EnglishLanguageFactory and FrenchLanguageFactory. When the user specifies a language for a document, the program instantiates the appropriate language factory and attaches it to the document. From then on, the program doesn’t need to know which language is supported in the document. When it needs a language-specific piece of functionality, it can just ask LanguageFactory. For example, when it needs a spellchecker, it can call the createSpellchecker() method on the factory, which will return a spellchecker in the appropriate language.

## THE PROXY PATTERN

The proxy pattern is one of several patterns that divorce the abstraction of a class from its underlying representation. A proxy object serves as a stand-in for a real object. Such objects are generally used when using the real object would be time-consuming or impossible. For example, take a document editor. A document could contain several big objects, such as images. Instead of loading all those images when opening the document, the document editor could substitute all images with image proxies. These proxies don’t immediately load the images. Only when the user scrolls down in the document and reaches an image, the document editor will ask the image proxy to draw itself. Then, the proxy will delegate the work to the real image class, which will load the image.

## Example: Hiding Network Connectivity Issues

Consider a networked game with a Player class that represents a person on the Internet who has joined the game. The Player class would include functionality that requires network connectivity, such as an instant messaging feature. In the event that a player’s connection becomes slow or unresponsive, the Player object representing that person can no longer receive instant messages.
