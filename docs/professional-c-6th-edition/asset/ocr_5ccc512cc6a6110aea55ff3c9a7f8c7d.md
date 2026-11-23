received the fewest requests so far, regardless of whether the car you eventually get is a Toyota or a Ford. The following implementation shows how to write such factories in C++.

The first thing we need is the hierarchy of cars:

```
export class ICar
{
    public:
    virtual ~ICar() = default; // Always a virtual destructor!
    virtual std::string info() const = 0;
};

export class Ford : public ICar
{
    public:
    std::string info() const override { return "Ford"; }
};

export class Toyota : public ICar
{
    public:
    std::string info() const override { return "Toyota"; }
};
```

The CarFactory base class is a bit more interesting. Each factory keeps track of the number of cars produced. When the public non-virtual requestCar() member function is called, the number of cars produced at the factory is increased by one, and the private virtual createCar() member function is called, which creates and returns a new concrete car. This idiom is also called the non-virtual interface idiom (NVI). The idea is that individual factories override createCar() to return the appropriate type of car. The CarFactory itself implements requestCar(), which takes care of updating the number of cars produced. The requestCar() member function is an example of the template method design pattern.

The CarFactory also provides a public member function to query the number of cars produced at each factory. The class definitions for the CarFactory class and derived classes are as follows:

```
export class CarFactory
{
    public:
    virtual ~CarFactory() = default; // Always a virtual destructor!
    // Omitted defaulted default ctor, copy/move ctor, copy/move assignment op.

    std::unique_ptr<ICar> requestCar()
    {
    // Increment the number of cars produced and return the new car.
    ++m_numberOfCarsProduced;
    return createCar();
    }

    unsigned getNumberOfCarsProduced() const { return m_numberOfCarsProduced; }

    private:
    virtual std::unique_ptr<ICar> createCar() = 0;
    unsigned m_numberOfCarsProduced { 0 };
};
```