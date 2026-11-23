
printIn("I can access base class data member m_protectedInt.");
printIn("Its value is {}", m_protectedInt);
printIn("The value of m_privateInt is {}", m_privateInt); // Error!
}

The private access specifier gives you control over how a potential derived class could interact with your class.

Chapter 4, “Designing Professional C++ Programs,” gives the following rule: all data members should be private; provide public getters and setters if you want to provide access to data members from outside the class. This rule can now be extended to include the protected access specifier.

> WARNING All data members should be private. Provide public getters and setters if you want to provide access to data members from outside the class and provide protected getters and setters if you want only derived classes to access them.

The reason to make data members private by default is that this provides the highest level of encapsulation. This means that you can change how you represent your data while keeping the public and protected interfaces unchanged. Additionally, without giving direct access to data members, you can easily add checks on the input data in your public and protected setters. Member functions should also be private by default. Only make those member functions public that are designed to be public and make member functions protected if you want only derived classes to have access to them.

> NOTE From the perspective of a derived class, all public and protected data members and member functions from the base class are available for use.

The following table summarizes the meaning of all three access specifiers:

| ACCESS SPECIFIER | MEANING | WHEN TO USE |
|---|---|---|
| public | Any code can call a public member function or access a public data member of an object. | Behaviors (member functions) that you want clients to use. Access member functions (getters and setters) for private and protected data members. |
| protected | Any member function of the class can call protected member functions and access protected data members. Member functions of derived classes can access protected members of a base class. | “Helper” member functions that you do not want clients to use. |
| private | Only member functions of the class can call private member functions and access private data members. Member functions in derived classes cannot access private members of a base class. | Everything should be `private` by default, especially data members. You can provide protected getters and setters if you only want to allow derived classes to access them, and provide `public` getters and setters if you want clients to access them. |

## Preventing Inheritance

C++ allows you to mark a class as `final`, which means trying to inherit from it will result in a compilation error. A class can be marked as `final` with the `final` keyword right behind the name of the class. For example, if a class tries to inherit from the following `Foo` class, the compiler will produce an error:

```
class Foo final { };

```

## Overriding Member Functions

The main reasons to inherit from a class are to add or replace functionality. The definition of `Derived` adds functionality to its parent class by providing an additional member function, `someOtherFunction()`. The other member function, `someFunction()`, is inherited from `Base` and behaves in the derived class exactly as it does in the base class. In many cases, you will want to modify the behavior of a class by replacing, or _overriding_, a member function.

## The virtual Keyword

Simply defining a member function from a base class in a derived class does not properly override that member function. To correctly override a member function, we need a new C++ keyword called `virtual`. Only member functions that are declared as `virtual` in the base class can be overridden properly by derived classes. The keyword goes at the beginning of a member function declaration as shown in the modified version of `Base` that follows:

```
class Base
{
public:
    virtual void someFunction();
    // Remainder omitted for brevity.
};

```

The same holds for the `Derived` class. Its member functions should also be marked `virtual` if you want to override them in further derived classes:

```
class Derived : public Base
{
public:
    virtual void someOtherFunction();
};

```

The virtual keyword is not repeated in front of the member function definition, e.g.:

```
void Base::someFunction()
{
    printIn("This is Base's version of someFunction()");
}
```

> WARNING Attempting to override a non-virtual member function from a base class hides the base class definition, and it will be used only in the context of the derived class.

## Syntax for Overriding a Member Function

To override a member function, you redeclare it in the derived class definition exactly as it was declared in the base class, but you add the override keyword and remove the virtual keyword. For example, if you want to provide a new definition for someFunction() in the Derived class, you must first add it to the class definition for Derived, as follows:

```
class Derived : public Base
{
    public:
        void someFunction() override; // Overrides Base's someFunction()
        virtual void someOtherFunction();
};
```

The new definition of someFunction() is specified along with the rest of Derived's member functions. Just as with the virtual keyword, you do not repeat the override keyword in the member function definition:

```
void Derived::someFunction()
{
    printIn("This is Derived's version of someFunction()");
}
```

If you want, you are allowed to add the virtual keyword in front of overridden member functions, but it's redundant. Here's an example:

```
class Derived : public Base
{
    public:
        virtual void someFunction() override; // Overrides Base's someFunction()
};
```

Once a member function or destructor is marked as virtual, it is virtual for all derived classes even if the virtual keyword is removed from derived classes.

## A Client's View of Overridden Member Functions

With the preceding changes, other code still calls someFunction() the same way it did before. Just as before, the member function could be called on an object of class Base or an object of class Derived. Now, however, the behavior of someFunction() varies based on the class of the object.

For example, the following code works just as it did before, calling Base's version of someFunction():

```cpp
Base myBase;
myBase.someFunction(); // Calls Base's version of someFunction().
```

The output of this code is as follows:

This is Base's version of someFunction().

If the code declares an object of class Derived, the other version is automatically called:

```cpp
Derived myDerived;
myDerived.someFunction(); // Calls Derived's version of someFunction()
```

The output this time is as follows:

This is Derived's version of someFunction().

Everything else about objects of class Derived remains the same. Other member functions that might have been inherited from Base still have the definition provided by Base unless they are explicitly overridden in Derived.

As you learned earlier, a pointer or reference can refer to an object of a class or any of its derived classes. The object itself “knows” the class of which it is actually a member, so the appropriate member function is called as long as it was declared virtual. For example, if you have a Base reference that refers to an object that is really a Derived, calling someFunction() actually calls the derived class’s version, as shown next. This aspect of overriding does not work properly if you omit the virtual keyword in the base class.

```cpp
Derived myDerived;
Base& ref { myDerived };
ref.someFunction(); // Calls Derived's version of someFunction()
```

Remember that even though a Base reference or pointer knows that it is referring to a Derived instance, you cannot access Derived class members that are not defined in Base. The following code does not compile because a Base reference does not have a member function called someOtherFunction():

```cpp
Derived myDerived;
Base& ref { myDerived };
myDerived.someOtherFunction(); // This is fine.
ref.someOtherFunction(); // Error
```

This derived class knowledge characteristic is not true for nonpointer or nonreference objects. You can cast or assign a Derived to a Base because a Derived is a Base. However, the object loses any knowledge of the Derived class at that point.

```cpp
Derived myDerived;
Base assignedObject { myDerived }; // Assigns a Derived to a Base.
assignedObject.someFunction(); // Calls Base's version of someFunction()
```

One way to remember this seemingly strange behavior is to imagine what the objects look like in memory. Picture a Base object as a box taking up a certain amount of memory. A Derived object is a box that is slightly bigger because it has everything a Base has plus a bit more. Whether you have a Derived or Base reference or pointer to a Derived, the box doesn’t change—you just have a new
