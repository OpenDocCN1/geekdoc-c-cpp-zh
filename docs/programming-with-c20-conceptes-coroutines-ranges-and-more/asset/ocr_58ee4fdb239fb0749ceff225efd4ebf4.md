```
1 struct Car { // Base class for all cars
2     virtual ~Car() = default;
3     constexpr virtual int speed() const = 0;
4 };
5
6 // Various concrete cars with individual speed
7 struct Mercedes : Car {
8     constexpr int speed() const override { return 5; }
9 };
10 struct Toyota : Car {
11     constexpr int speed() const override { return 6; }
12 };
13 struct Tesla : Car {
14     constexpr int speed() const override { return 9; }
15 };
16
17 // A factory function to create a car
18 constexpr Car* CreateCar(int i)
19 {
20     switch(i) {
21     case 0: return new Mercedes();
22     case 1: return new Toyota();
23     case 2: return new Tesla();
24     }
25
26     return nullptr;
27 }
```

We start by adding a constexpr to the virtual abstract method speed in the base class Car. Like the constructor, the destructor is implicitly constexpr when the compiler provides the implementation. Hence there is no need to change the virtual default destructor.

Accordingly, to speed in the base class, all derived classes overridden methods are marked with constexpr as well.

What is left to do is mark CreateCar and FastestCar constexpr. The last one is shown in Listing 12.13 on page 314, despite that this change is a nobrainer.