
## DISPLAY 15.13 More Inheritance with Virtual Functions (part 1 of 2)

```
//Program to illustrate use of a virtual function
//to defeat the slicing problem.

#include <string>
#include <iostream>
using namespace std;

class Pet
{
public:
    virtual void print();
    string name;
};

class Dog : public Pet
{
public:
    virtual void print(); //Keyword virtual not needed, but put
    string breed;         //here for clarity. (It is also good style!)
};

int main()
{
    Dog vdog;
    Pet vpet;

    vdog.name = "Tiny";
    vdog.breed = "Great Dane";
    vpet = vdog;

    //vpet.breed; is illegal since class Pet has no member named breed

    Dog *pdog;
    pdog = new Dog;
    pdog->name = "Tiny";
    pdog->breed = "Great Dane";

    Pet *ppet;
    ppet = pdog; // These two print the same output:
    ppet->print(); // name: Tiny breed: Great Dane
    pdog->print(); // name: Tiny breed: Great Dane

    //The following, which accesses member variables directly
    //rather than via virtual functions, would produce an error:
    //cout << "name: " << ppet->name << " breed: "
//     << ppet->breed << endl;
//generates an error message: 'class Pet' has no member
//named 'breed'.
//See Pitfall section "Not Using Virtual Member Functions"
//for more discussion on this.

return 0;
}
void Dog::print()
{
    cout << "name: " << name << endl;
    cout << "breed: " << breed << endl;
}
void Pet::print()
{
    cout << "name: " << endl;//Note no breed mentioned
}
```

## Sample Dialogue

name: Tiny
breed: Great Dane
name: Tiny
breed: Great Dane

## PITFALL The Slicing Problem

Although it is legal to assign a derived class object to a base class variable, assigning a derived class object to a base class object slices off data. Any data members in the derived class object that are not also in the base class will be lost in the assignment, and any member functions that are not defined in the base class are similarly unavailable to the resulting base class object.

```
Dog vdog;
Pet vpet;
vdog.name = "Tiny";
vdog.breed = "Great Dane";
vpet = vdog;
```

then vpet cannot be a calling object for a member function introduced in Dog, and the data member, Dog::breed, is lost.

## PITFALL Not Using Virtual Member Functions

In order to get the benefit of the extended type compatibility we discussed earlier, you must use virtual member functions. For example, suppose we had not used member functions in the example in Display 15.13. Suppose that in place of

```
ppet->print();
```

we had used the following:

```
cout << " name: " << ppet->name
     << " breed: " << ppet->breed << endl;
```

This code would have precipitated an error message. The reason for this is that the expression

```
*ppet
```

has its type determined by the pointer type of ppet. It is a pointer type for the type Pet, and the type Pet has no field named breed.

But print() was declared virtual by the base class, Pet. So, when the compiler sees the call

```
ppet->print();
```

it checks the virtual table for classes Pet and Dog and sees that ppet points to an object of type Dog. It therefore uses the code generated for

```
Dog::print(),
```

rather than the code for

```
Pet::print().
```

Object-oriented programming with dynamic variables is a very different way of viewing programming. This can all be bewildering at first. It will help if you keep two simple rules in mind:

- 1. If the domain type of the pointer p_ancestor is a base class for the domain type of the pointer p_descendant, then the following assignment of pointers is allowed:

```
p_ancestor = p_descendant;
```

Moreover, none of the data members or member functions of the dynamic variable being pointed to by p_descendant will be lost.

- 2. Although all the extra fields of the dynamic variable are there, you will need virtual member functions to access them.

## PITFALL Attempting to Compile Class Definitions Without Definitions for Every Virtual Member Function

It is wise to develop incrementally. This means code a little, then test a little, then code a little, and test a little more, and so forth. However, if you try to compile classes with virtual member functions but do not implement each member, you may run into some very hard to understand error messages, even if you do not call the undefined member functions!

If any virtual member functions are not implemented before compiling, then the compilation fails with error messages similar to this: "undefined reference to `Class_Name` virtual table." Even if there is `no` derived class and there is only `one virtual` member, this kind of message still occurs if that function does not have a definition.

What makes the error messages very hard to decipher is that without definitions for the functions declared `virtual`, there may be further error messages complaining about an undefined reference to default constructors, even if these constructors really are already defined.

## PROGRAMMING TIP Make Destructors Virtual

It is a good policy to always make destructors virtual, but before we explain why this is a good policy, we need to say a word or two about how destructors and pointers interact and about what it means for a destructor to be virtual.

Consider the following code, where `SomeClass` is a class with a destructor that is not virtual:

```cpp
SomeClass *p = new SomeClass;
...
delete p;
```

When `delete` is invoked with `p`, the destructor of the class `SomeClass` is automatically invoked. Now, let’s see what happens when a destructor is marked `virtual`.

The easiest way to describe how destructors interact with the virtual function mechanism is that destructors are treated as if all destructors had the same name (even though they do not really have the same name). For example, suppose `Derived` is a derived class of the class `Base` and suppose the destructor in the class `Base` is marked `virtual`. Now consider the following code:

```cpp
Base *pBase = new Derived;
...
delete pBase;
```

When `delete` is invoked with `pBase`, a destructor is called. Since the destructor in the class `Base` was marked `virtual` and the object pointed to is of type Derived, the destructor for the class Derived is called (and it in turn calls the destructor for the class Base). If the destructor in the class Base had not been declared as virtual, then only the destructor in the class Base would be called.

Another point to keep in mind is that when a destructor is marked as virtual, then all destructors of derived classes are automatically virtual (whether or not they are marked virtual). Again, this behavior is as if all destructors had the same name (even though they do not).

Now we are ready to explain why all destructors should be virtual. Suppose the class Base has a member variable pB of a pointer type, the constructor for the class Base creates a dynamic variable pointed to by pB, and the destructor for the class Base deletes the dynamic variable pointed to by pB. And suppose the destructor for the class Base is not marked virtual. Also suppose that the class Derived (which is derived from Base) has a member variable pD of a pointer type, the constructor for the class Derived creates a dynamic variable pointed to by pD, and the destructor for the class Derived deletes the dynamic variable pointed to by pD. Consider the following code:

```
Base *pBase = new Derived;
delete pBase;
```

Since the destructor in the base class is not marked virtual, only the destructor for the class Base will be invoked. This will return to the freestore the memory for the dynamic variable pointed to by pB, but the memory for the dynamic variable pointed to by pB will never be returned to the freestore (until the program ends).

On the other hand, if the destructor for the base class Base were marked virtual, then when delete is applied to pBase, the destructor for the class Derived would be invoked (since the object pointed to is of type Derived). The destructor for the class Derived would delete the dynamic variable pointed to by pB and then automatically invoke the destructor for the base class Base, and that would delete the dynamic variable pointed to by pB. So, with the base class destructor marked as virtual, all the memory is returned to the freestore. To prepare for eventualities such as these, it is best to always destructors as virtual.

## SELF-TEST EXERCISES

- 12. Why can't we assign a base class object to a derived class variable?

- 13. What is the problem with the (legal) assignment of a derived class object to a base class variable?

- 14. Suppose the base class and the derived class each have a member function with the same signature. When you have a pointer to a base class object
