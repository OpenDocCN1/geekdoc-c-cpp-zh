
correctly, an instance of the ADT should be manipulated *only* through the operations that form the public interface. We will have more to say about this issue later in the chapter.

C++ does not require you to declare public and private class members in a fixed order. By default, class members are private; the word **public** is used to “open up” any members for public access. Once you have done so, if you wish to declare subsequent members as private, you must insert the **private** reserved word, as we did in the preceding example. A class can contain any number of public and private sections.

Regarding public versus private accessibility, we can now describe more fully the difference between C++ structs and classes. C++ defines a struct to be a class whose members are all, by default, public. In contrast, members of a class are, by default, private. Furthermore, it is common to use only data— not functions—as members of a struct. Note that you *can* declare struct members to be private and you *can* include member functions in a struct—but then you might as well use a class! Hence, most programmers use the struct in the manner that is traditional from C, as a way to represent a record structure, and implement ADTs only with classes.

## MATTERS OF STYLE Declaring Public and Private Class Members

![](img/bd41361c8cd4e736eeb035c1237fbe0f_809_0.png)

Because the members of a class are private by default, we could write the **TimeOfDay** class declaration as follows:

```cpp
class TimeOfDay
{
    int hours;
    int minutes;
    int seconds;
public:
    TimeOfDay();
    TimeOfDay(int hours, int minutes, int seconds);
    TimeOfDay Increment() const;
    void Write() const;
    bool Equal(TimeOfDay otherTime) const;
    bool LessThan(TimeOfDay otherTime) const;
};
```

The variables hours, minutes, and seconds are automatically private. The public part in this example extends from the word public to the end of the class declaration.

Our preference is to locate the public part first so as to focus attention on the public interface and deemphasize the private data representation. This style of organizing the members of a class means that we must explicitly indicate those members that are private, which we also believe is more self-documenting.

```cpp
class TimeOfDay
{
public:
    TimeOfDay();
    TimeOfDay(int initHours, int initMinutes, int initSeconds);
    TimeOfDay Increment() const;
    void Write() const;
    bool Equal(TimeOfDay otherTime) const;
    bool LessThan(TimeOfDay otherTime) const;
private:
    int hours;
    int minutes;
    int seconds;
};
```

In this version, the reader immediately sees the public interface for the class, and there is no question that the data members are private. We use this style throughout the remainder of the book.

## Implementing the Member Functions

Let's take a look at how we implement the TimeOfDay class. There are many subtle details that we have yet to cover formally, and we'll point some of them out along the way. But don't worry: We'll come back to the C++ rules that govern all of these issues later. For now, we want to drill down into some concrete code, so that you can begin to get a sense of how a real class is implemented.

### Constructors

The constructors for **TimeOfDay** are very straightforward. In the default constructor, 0 is stored in each data field.

```cpp
TimeOfDay::TimeOfDay()
{
    hours = 0;
    minutes = 0;
    seconds = 0;
}
```

In the parameterized constructor, the first parameter is stored in **hours**, the second is stored in **minutes**, and the third is stored in **seconds**.

```cpp
TimeOfDay::TimeOfDay(int initHours, int initMinutes,
             int initSeconds)
{
    hours = initHours;
    minutes = initMinutes;
    seconds = initSeconds;
}
```

Note that the name of the class must precede the name of each function, with the `::` scope resolution operator appearing in between. This format indicates to which class the function definition belongs.

### Increment

In this function we are returning a new object that is the same as the current object, except that it has been incremented by one second. In C++, we also refer to the current object as the *instance*, meaning the object to which a member function is *applied*. Keep in mind that member functions are defined within a class; thus, when you invoke one of them, it is running within the context of the other declarations within its class. This is a different notion of executing a function than we're used to—the member function is not running separately at the level of main.

We'll soon take a closer look at the semantics of member function execution. For now, just note that we use different terminology (instance to which it is applied) as a way to remind ourselves that a function is executing in a different environment.

The first step in **Increment** is to declare a duplicate of the **TimeOfDay** object to which the function is applied. To do so, we need to call the parameterized constructor, passing the data members of the current object.

```cpp
TimeOfDay TimeOfDay::Increment() const
{
    // Create a duplicate of Instance
    TimeOfDay result(hours, minutes, seconds); // Constructor call
}
```

Notice that we do not pass anything into the **Increment** function. Because it resides inside the current object (instance), it has access to all of the values it needs to create the new object.

Next the **seconds** data member (of the duplicate) is incremented. If this action makes the value greater than 59, **seconds** must be set to 0, and the **minutes** data member must be incremented. If it makes the value of **minutes** greater than 59, then it must be set to 0, and the **hours** data member must be incremented. If the **hours** data member becomes greater than 23, it must be set to 0.

```cpp
result.seconds++;    // Increment seconds
if (result.seconds > 59)    // Adjust if seconds carry
{
    result.seconds = 0;
    result.minutes++;    // Adjust if minutes carry
    if (result.minutes > 59)
    {
        result.minutes = 0;
        result.hours++;    // Adjust if hours carry
        if (result.hours > 23)
            result.hours = 0;
    }
}
return result;
}
```

Look closely at the difference between how we accessed the member fields of the instance in the constructor call and how we access the fields of the result object. We can refer directly to members of the instance (**hours**, **minutes**, **seconds**). When we want to access members of another object, however, we must use dot notation, just as we did for a struct (result.**hours**, result.**minutes**, result.**seconds**).

Wait—how can we access the data members of the **result** object? Aren't they private? Yes, but in C++, the **private** keyword only restricts access by client code. Within the implementation of a class, we are allowed to access the private members of any objects of the same class.

### Write

To make the time uniform, we want to print two digits for each field, so we must check whether the value in each field is a single digit. If it is, we must print a 0 before we print the value. Again, notice that nothing is passed into **Write**—it automatically has access to the member fields of the instance.

```cpp
void TimeOfDay::Write() const
{
    if (hours < 10)
        cout << '0';
    cout << hours << ':';
    if (minutes < 10)
        cout << '0';
    cout << minutes << ':';
    if (seconds < 10)
        cout << '0';
    cout << seconds;
}
```

### LessThan

This Boolean operation compares two objects of class **TimeOfDay**: The first is the instance, and the second is passed in through a parameter of the function. As we saw with **Increment**, the data members of the instance can be accessed directly, but the data members of the other object must be accessed with dot notation.

How do we compare times? First we check the hours. If they are the same, we then check the minutes. If they are the same, we check the seconds. Let's look at this process in algorithm form.

| LessThan(In: otherTime) |
| Return value: Boolean |
