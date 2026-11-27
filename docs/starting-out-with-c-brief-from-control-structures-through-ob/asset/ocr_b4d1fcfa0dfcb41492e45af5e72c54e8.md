# Figure 14-4

![](bbox=[0.28, 0.13, 0.7, 0.3])

The solution to this problem is to create a _copy constructor_ for the object. A copy constructor is a special constructor that's called when an object is initialized with another object's data. It has the same form as other constructors, except it has a reference parameter of the same class type as the object itself. For example, here is a copy constructor for the `PersonInfo` class:

```
```cpp
PersonInfo(PersonInfo &obj)
{
    name = new char[strlen(obj.name) + 1];
    strcpy(name, obj.name);
    age = obj.age;
}
```
```

When the = operator is used to initialize a `PersonInfo` object with the contents of another `PersonInfo` object, the copy constructor is called. The `PersonInfo` object that appears on the right side of the = operator is passed as an argument to the copy constructor. For example, look at the following statement:

```
```cpp
PersonInfo person1("Molly McBride", 27);
PersonInfo person2 = person1;
```
```

In this code, the `person1` object is passed as an argument to the `person2` object's copy constructor.

> > **NOTE:** C++ requires that a copy constructor's parameter be a reference object.

As you can see from studying the copy constructor's code, `person2`'s `name` member will properly reference its own dynamically allocated memory. There will be no danger of `person1` inadvertently destroying or corrupting `person2`'s data.

# Using const Parameters in Copy Constructors

Because copy constructors are required to use reference parameters, they have access to their argument's data. Since the purpose of a copy constructor is to make a copy of the argument, there is no reason the constructor should modify the argument's data. With this in mind, it's a good idea to make copy constructors' parameters constant by specifying the `const` key word in the parameter list. Here is an example: