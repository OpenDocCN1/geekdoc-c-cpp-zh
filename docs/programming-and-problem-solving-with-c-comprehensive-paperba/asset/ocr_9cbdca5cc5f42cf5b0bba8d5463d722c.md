```
class DerivedClass : BaseClass
{
public:
    void NewFunction();
    DerivedClass(int StartValue);
    .
    .
    .
};
```

The client writes the following code to call the constructor for an object of type DerivedClass, and then prints the fields in the newly created object.

```
DerivedClass anObject(10);
anObject.PrintFields();
```

The compiler reports an error for the second statement. What's wrong? How would you fix this problem?

# 9. Consider the following base and derived class declarations:

```
class BaseClass
{
public:
    void BaseAlpha();
private:
    void BaseBeta();
    float BaseField;
};
```

```
class DerivedClass : public BaseClass
{
public:
    void DerivedAlpha();
    void DerivedBeta();
private:
    int derivedField;
};
```

For each class, do the following:

+   a. List all private data members.

+   b. List all private data members that the class's member functions can reference directly.

+   c. List all functions that the class's member functions can invoke.

+   d. List all member functions that a client of the class may invoke.

# 10. A class called DerivedClass is a subclass of a class called BaseClass. DerivedClass also has a member field that is an object of class ComposedClass.

+   a. Which class's constructor is called first when an object of class DerivedClass is created?

+   b. Which class's constructor is called last when an object of class DerivedClass is created?

# 11. Why does slicing occur with pass by value but not with pass by reference when a derived class object is passed to a parameter of its base class?