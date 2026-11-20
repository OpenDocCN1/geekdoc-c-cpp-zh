You also can put the definition of a function in the declaration of the class, which automatically makes that function inline. Here’s an example:

```
class Tricycle
{
public:
    int getSpeed() const { return speed; }
    void setSpeed(int newSpeed);
};
```

The getSpeed() definition has changed. Instead of a semicolon after the keyword const, there’s a short block of code within braces. The body of the inline function begins immediately after the declaration of the member function; there’s no semicolon after the parentheses. Whitespace doesn’t matter, so the declaration could be formatted like this:

```
class Tricycle
{
public:
    int getSpeed() const
    {
        return speed;
    }
    void setSpeed(int newSpeed);
};
```

Listings 9.1 and 9.2 re-create the Tricycle class, moving the declaration to Tricycle.hpp and the implementation of the functions to Tricycle.cpp. Listing 9.1 also changes the getSpeed() accessor and the pedal() and brake() functions to inline.

# LISTING 9.1 The Full Text of Tricycle.hpp

```
1: #include <iostream>
2:
3: class Tricycle
4: {
5:     public:
6:         Tricycle(int initialSpeed);
7:         ~Tricycle();
8:         int getSpeed() const { return speed; }
9:         void setSpeed(int speed);
10:        void pedal()
11:        {
12:            setSpeed(speed + 1);
13:            std::cout << " << getSpeed() << " mph\n";
14:        }
15:        void brake()
16:        {
17:            setSpeed(speed - 1);
```