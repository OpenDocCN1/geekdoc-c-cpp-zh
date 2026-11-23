If you want to build a new class, called Derived, which inherits from Base, you use the following syntax:

```
class Derived : public Base
{
    public:
    void someOtherFunction() {}
};
```

Derived is a full-fledged class that just happens to share the characteristics of the Base class. Don't worry about the word public for now—its meaning is explained later in this chapter. Figure 10.1 shows the simple relationship between Derived and Base. You can declare objects of type Derived just like any other object. You could even define a third class that inherits from Derived, forming a chain of classes, as shown in Figure 10.2.

![](bbox=[0.82, 0.225, 0.92, 0.33])

Derived doesn't have to be the only derived class of Base. Additional classes can also inherit from Base, effectively becoming siblings to Derived, as shown in Figure 10.3.

![](bbox=[0.82, 0.335, 0.92, 0.48])

Internally, a derived class contains an instance of the base class as a subobject. Graphically this can be represented as in Figure 10.4.

# A Client's View of Inheritance

To a client, or another part of your code, an object of type Derived is also an object of type Base because Derived inherits from Base. This means that all the public member functions and data members of Base and all the public member functions and data members of Derived are available.

![](bbox=[0.73, 0.52, 0.92, 0.62])

Code that uses the derived class does not need to know which class in your inheritance chain has defined a member function in order to call it. For example, the following code calls two member functions of a Derived object, even though one of the member functions is defined by the Base class:

```
Derived myDerived;
myDerived.someFunction();
myDerived.someOtherFunction();
```

![](bbox=[0.78, 0.66, 0.92, 0.79])

It is important to understand that inheritance works in only one direction. The Derived class has a clearly defined relationship to the Base class, but the Base class, as written, doesn't know anything about the Derived class. That means objects of type Base do not have access to member functions and data members of Derived because Base is not a Derived.

The following code does not compile because the Base class does not contain a public member function called someOtherFunction():

```
Base myBase;
myBase.someOtherFunction(); // Error! Base doesn't have a someOtherFunction().
```