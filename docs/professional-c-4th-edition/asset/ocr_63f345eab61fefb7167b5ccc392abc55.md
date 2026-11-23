has received the fewest requests so far, regardless of whether the car you eventually get is a Toyota or a Ford. The following implementation shows how to write such factories in C++.

The first thing you'll need is the hierarchy of cars. To keep this example concise, the Car class simply has an abstract method that returns a description of the car:

```
class Car
{
public:
    virtual ~Car() = default; // Always a virtual destructor!
    virtual std::string_view info() const = 0;
};

class Ford : public Car
{
public:
    virtual std::string_view info() const override { return "Ford"; }
};

class Toyota : public Car
{
public:
    virtual std::string_view info() const override { return "Toyota"; }
};
```

The CarFactory base class is a bit more interesting. Each factory keeps track of the number of cars produced. When the public requestCar() method is called, the number of cars produced at the factory is increased by one, and the pure virtual createCar() method is called, which creates and returns a new car. The idea is that individual factories override createCar() to return the appropriate type of car. The CarFactory itself implements requestCar(), which takes care of updating the number of cars produced. The CarFactory also provides a public method to query the number of cars produced at each factory.

The class definitions for the CarFactory class and derived classes are as follows:

```
#include "Car.h"
#include <cstddef>
#include <memory>

class CarFactory
{
public:
    virtual ~CarFactory() = default; // Always a virtual destructor!
    std::unique_ptr<Car> requestCar();
    size_t getNumberOfCarsProduced() const;

protected:
    virtual std::unique_ptr<Car> createCar() = 0;

private:
    size_t mNumberOfCarsProduced = 0;
};
```