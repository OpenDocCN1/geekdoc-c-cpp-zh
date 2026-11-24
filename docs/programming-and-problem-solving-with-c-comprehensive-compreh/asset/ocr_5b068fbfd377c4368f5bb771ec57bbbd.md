subtle details that we have yet to cover formally, and we'll point some of them out along the way. But don't worry: We'll come back to the C++ rules that govern all of these issues later. For now, we want to drill down into some concrete code, so that you can begin to get a sense of how a real class is implemented.

# Constructors

The constructors for **TimeOfDay** are very straightforward. In the default constructor, 0 is stored in each data field.

```
TimeOfDay::TimeOfDay()
{
    hours = 0;
    minutes = 0;
    seconds = 0;
}
```

In the parameterized constructor, the first parameter is stored in **hours**, the second is stored in **minutes**, and the third is stored in **seconds**.

```
TimeOfDay::TimeOfDay(int initHours, int initMinutes,
             int initSeconds)
{
    hours = initHours;
    minutes = initMinutes;
    seconds = initSeconds;
}
```

Note that the name of the class must precede the name of each function, with the `::` scope resolution operator appearing in between. This format indicates to which class the function definition belongs.

# Increment

In this function we are returning a new object that is the same as the current object, except that it has been incremented by one second. In C++, we also refer to the current object as the *instance*, meaning the object to which a member function is *applied*. Keep in mind that member functions are defined within a class; thus, when you invoke one of them, it is running within the context of the other declarations within its class. This is a different notion of executing a function than we're used to—the member function is not running separately at