```
struct Car { // Base class for all cars
    virtual ~Car() = default;
    constexpr virtual int speed() const = 0;
};

// Various concrete cars with individual speed
struct Mercedes : Car {
    constexpr int speed() const override { return 5; }
};
struct Toyota : Car {
    constexpr int speed() const override { return 6; }
};
struct Tesla : Car {
    constexpr int speed() const override { return 9; }
};

// A factory function to create a car
constexpr Car* CreateCar(int i)
{
    switch(i) {
    case 0: return new Mercedes();
    case 1: return new Toyota();
    case 2: return new Tesla();
    }
    return nullptr;
}
```

We start by adding a constexpr to the virtual abstract method speed in the base class Car. Like the constructor, the destructor is implicitly constexpr when the compiler provides the implementation. Hence there is no need to change the virtual default destructor.

Accordingly, to speed in the base class, all derived classes overridden methods are marked with constexpr as well.

What is left to do is mark CreateCar and FastestCar constexpr. The last one is shown in Listing 12.13 on page 314, despite that this change is a nobrainer.