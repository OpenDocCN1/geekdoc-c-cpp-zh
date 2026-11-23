
The solution is to use another C++11 feature called in-class member initializers, which are discussed in Chapter 6. The following code uses an in-class member initializer to initialize `mInt` to 0. The `Sub(int i)` constructor can still change this initialization and initialize `mInt` to the constructor argument i.

```
class Sub : public Super
{
    public:
        using Super::Super;
        Sub(int i) : Super(""), mInt(i) {}
    protected:
        int mInt = 0;
};
```

## Special Cases in Overriding Methods

Several special cases require attention when overriding a method. In this section, we have outlined the cases that you are likely to encounter.

### The Superclass Method Is static

In C++, you cannot override a `static` method. For the most part, that's all you need to know. There are, however, a few corollaries that you need to understand.

First of all, a method cannot be both `static` and `virtual`. This is the first clue that attempting to override a `static` method will not do what you intend for it to do. If you have a `static` method in your subclass with the same name as a `static` method in your superclass, you actually have two separate methods.

The following code shows two classes that both happen to have `static` methods called `beStatic()`. These two methods are in no way related.

```
class SuperStatic
{
    public:
        static void beStatic() {
            cout << "SuperStatic being static." << endl;
        }
};
class SubStatic : public SuperStatic
{
    public:
        static void beStatic() {
            cout << "SubStatic keepin' it static." << endl;
        }
};
```

Because a `static` method belongs to its class, calling the identically named methods on the two different classes will call their respective methods:

```
SuperStatic::beStatic();
SubStatic::beStatic();
```

Will output:

```
SuperStatic being static.
SubStatic keepin' it static.
```

Everything makes perfect sense as long as the methods are accessed by class. The behavior is less clear when objects are involved. In C++, you can call a `static` method using an object, but since the method is `static`, it has no this pointer and no access to the object itself, so it is equivalent to calling it by `classname::method()`. Referring to the previous example classes, you can write code as follows, but the results may be surprising:

```
SubStatic mySubStatic;
SuperStatic& ref = mySubStatic;
mySubStatic.beStatic();
ref.beStatic();
```

The first call to `beStatic()` will obviously call the `SubStatic` version because it is explicitly called on an object declared as a `SubStatic`. The second call might not work as you expect. The object is a `SuperStatic` reference, but it refers to a `SubStatic` object. In this case, `SuperStatic`'s version of `beStatic()` will be called. The reason is that C++ doesn't care what the object actually is when calling a `static` method. It cares about only the compile-time type. In this case, the type is a reference to a `SuperStatic`.

The output of the previous example is as follows:

```
SubStatic keepin' it static.
SuperStatic being static.
```

> static methods are scoped by the name of the class in which they are defined, but are not methods that apply to a specific object. A method in a class that calls a static method calls the version determined by normal name resolution. When called syntactically by using an object, the object is not actually involved in the call, except to determine the type.

### The Superclass Method Is Overloaded

When you override a method by specifying a name and a set of parameters, the compiler implicitly hides all other instances of the name in the superclass. The idea is that if you have overridden one method of a given name, you might have intended to override all the methods of that name, but simply forgot, and therefore this should be treated as an error. It makes sense if you think about it — why would you want to change some versions of a method and not others? Consider the following subclass, which overrides a method without overriding its associated overloaded siblings:

```
class Super
{
public:
    virtual void overload() { cout << "Super's overload()" << endl; }
    virtual void overload(int i) {
        cout << "Super's overload(int i)" << endl;
    }
};
class Sub : public Super
{
public:
    virtual void overload() { cout << "Sub's overload()" << endl; }
};
```

If you attempt to call the version of `overload()` that takes an `int` parameter on a `Sub` object, your code will not compile because it was not explicitly overridden.

```
mySub.overload(2); // BUG! No matching method for overload(int).
```

It is possible, however, to access this version of the method from a `Sub` object. All you need is a pointer or a reference to a `Super` object.

```
Sub mySub;
Super* ptr = &mySub;
ptr->overload(7);
```

The hiding of unimplemented overloaded methods is only skin deep in C++. Objects that are explicitly declared as instances of the subtype will not make the method available, but a simple cast to the superclass will bring it right back.

The `using` keyword can be employed to save you the trouble of overloading all the versions when you really only want to change one. In the following code, the `Sub` class definition uses one version of `overload()` from `Super` and explicitly overloads the other:

```
class Super
{
public:
    virtual void overload() { cout << "Super's overload()" << endl; }
    virtual void overload(int i) {
        cout << "Super's overload(int i)" << endl;
    }
};
class Sub : public Super
{
public:
    using Super::overload;
    virtual void overload() { cout << "Sub's overload()" << endl; }
};
```

The `using` clause has certain risks. Suppose a third `overload()` method is added to `Super`, which should have been overridden in `Sub`. This will now not be detected as an error because due to the `using` clause, the designer of the `Sub` class has explicitly said “I am willing to accept all other overloads of this method from the parent class.”

> > To avoid obscure bugs, you should override all versions of an overloaded method, either explicitly or with the using keyword, but keep the risks of the using clause in mind.

### The Superclass Method Is private or protected

There's absolutely nothing wrong with overriding a private or protected method. Remember that the access specifier for a method determines who is able to call the method. Just because a subclass can't call its parent's private methods doesn't mean it can't override them. In fact, overriding a private or protected method is a common pattern in object-oriented languages. It allows subclasses to define their own “uniqueness” that is referenced in the superclass.

For example, the following class is part of a car simulator that estimates the number of miles the car can travel based on its gas mileage and amount of fuel left:

```
```cpp
class MilesEstimator
{
    public:
        virtual int getMilesLeft() {
            return getMilesPerGallon() * getGallonsLeft();
        }
        virtual void setGallonsLeft(int inValue) { mGallonsLeft = inValue; }
        virtual int getGallonsLeft() { return mGallonsLeft; }
    private:
        int mGallonsLeft;
        virtual int getMilesPerGallon() { return 20; }
};
```
Code snippet from MilesEstimator/MilesEstimator.h
```

The getMilesLeft() method performs a calculation based on the results of two of its own methods. The following code uses the MilesEstimator to calculate how many miles can be traveled with 2 gallons of gas:

```
```cpp
MilesEstimator myMilesEstimator;
myMilesEstimator.setGallonsLeft(2);
cout << "I can go " << myMilesEstimator.getMilesLeft() << " more miles." << endl;
```
Code snippet from MilesEstimator/TestMilesEstimator.cpp
```

The output of this code is as follows:

I can go 40 more miles.

To make the simulator more interesting, you may want to introduce different types of vehicles, perhaps a more efficient car. The existing MilesEstimator assumes that all cars get 20 miles
