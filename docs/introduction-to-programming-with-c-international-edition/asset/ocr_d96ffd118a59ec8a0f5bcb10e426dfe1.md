```
double f2();
};
```

There is another way to define inline functions for classes. You may define inline functions in the class's implementation file. For example, to define function f2 as an inline function, precede the inline keyword in the function header as follows:

```
// Implement function as inline
inline double A::f2()
{
    // Return a number
}
```

As noted in Section 6.10, short functions are good candidates for inline functions, but long functions are not.

# 9.14 How do you implement all functions inline in Listing 9.4, Circle.cpp?

# 9.9 Data Field Encapsulation

> Key Point
> Making data fields private protects data and makes the class easy to maintain.

The data fields radius in the Circle class in Listing 9.1 can be modified directly (e.g., circle1.radius = 5). This is not a good practice—for two reasons:

+   - First, data may be tampered with.
+   - Second, it makes the class difficult to maintain and vulnerable to bugs. Suppose you want to modify the Circle class to ensure that the radius is nonnegative after other programs have already used the Circle class. You have to change not only the Circle class, but also the programs that use the Circle class. This is because the clients may have modified the radius directly (e.g., myCircle.radius = -5).

To prevent direct modifications of properties, you should declare the data field private, using the private keyword. This is known as data field encapsulation. Making the radius data field private in the Circle class, you can define the class as follows:

```
class Circle
{
public:
    Circle();
    Circle(double);
    double getArea();
private:
    double radius;
};
```

A private data field cannot be accessed by an object through a direct reference outside the class that defines the private field. But often a client needs to retrieve and/or modify a data field. To make a private data field accessible, provide a get function to return the field's value. To enable a private data field to be updated, provide a set function to set a new value.

> Note
> Colloquially, a get function is referred to as an accessor, and a set function is referred to as a mutator.