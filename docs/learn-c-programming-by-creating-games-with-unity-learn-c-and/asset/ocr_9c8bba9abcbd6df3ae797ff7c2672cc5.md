```
{
speed += 10;
}
public Vehicle(float newSpeed)
{
speed = newSpeed;
}
}
class Bike : Vehicle
{
public override void accelerate()
{
speed++;
}
public Bike(float newSpeed) : base(newSpeed){}
}
```

In the previous code:

We declare a class
It includes both a protected variable speed and a virtual method called
This method is virtual, which means that inherited classes will be able to
modify (override) it, if need be.

The class Bike has its own constructor; however, this constructor inherits
from the parent's constructor; this means that by calling the constructor of
the class Bike, we effectively call the parent's (of the base's) constructor,
using the syntax:

```
public Bike(float newSpeed) : base(newSpeed){}
```