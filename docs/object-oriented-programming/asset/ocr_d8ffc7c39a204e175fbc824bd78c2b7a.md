```
Default Constructor of c class
Main Program
Destructor of C class
Destructor of B class
Destructor of A class
```

In Listing 66, three classes, A, B, and C are created. Each class has its own pair of default constructor and a destructor. Class C is derived from the A and B base classes. The object, obj, of the C class invokes the constructors of all the classes in the order of inheritance, that is, the constructor of class A, then the constructor of class B, and then the constructor of class C. However, the destructors of these classes are invoked in just reversed order, that is, derived to base.

It is important to note that changing the order of inheritance affects the order of constructor and destructor invocation. Listing 67 shows how the order of constructor invocation is affected when the order of inheritance is changed in the ConsOrderAffectInheritance.cpp file (you can find the ConsOrderAffectInheritance.cpp file on the CD in the code\chapter 2 folder):

# Listing 67: Modifying the Order of Inheritance

```
#include<iostream.h>

class A
{
public:
A()
{
cout<<"Default Constructor of A class"<<endl;
}
~A()
{
cout<<"Destructor of A class"<<endl;
}
};

class B
{
public:
B()
{
cout<<"Default Constructor of B class"<<endl;
}
~B()
{
cout<<"Destructor of B class"<<endl;
}
};

class c:public B,public A
//order of inheritance is changed
{
public:
C()
{
cout<<"Default Constructor of C class"<<endl;
}
~C()
{
cout<<"Destructor of class C"<<endl;
}
```