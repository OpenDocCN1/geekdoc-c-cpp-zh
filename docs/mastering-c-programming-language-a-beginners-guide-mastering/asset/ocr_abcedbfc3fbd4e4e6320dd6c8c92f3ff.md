# Interfaces

An interface specifies a C++ class's behavior or capabilities without committing to a specific implementation of that class.

Abstract classes are used to implement C++ interfaces. These abstract classes should not be confused with data abstraction, which is a notion that separates implementation details from related data.

A class becomes abstract when at least one of its functions is declared as a pure virtual function. The expression “= 0” in the declaration of a pure virtual function is as follows:

```
Example:
class box {
    public:
    // virtual function
    virtual double getVol() = 0;

    private:
    double len; // Box Length
    double breadth; // Box Breadth
    double heig; // Box Height
};
```

An abstract class (also known as an ABC) is used to provide a suitable foundation class from which further classes can be derived. Abstract classes are solely used as a user interface and cannot be utilized to create objects. A compilation error occurs when an object of an abstract class is attempted to be instantiated.