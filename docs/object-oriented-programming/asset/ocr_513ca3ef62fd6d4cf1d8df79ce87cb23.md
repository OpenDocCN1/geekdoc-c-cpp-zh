When a class is inherited from more than one base class, the object of the derived class invokes the constructors of base classes as well as of its own class, in the order of base-to derived. Listing 66 shows the order in which constructors are invoked in multiple inheritance in the ConsOrder_MultipleInheritance.cpp file (you can find the ConsOrder_MultipleInheritance.cpp file on the CD in the code/chapter 2 folder):

# Listing 66: Invoking Constructors in Multiple Inheritance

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
class C:public A, public B
{
public:
C()
{
cout<<"Default Constructor of C class"<<endl;
}
~C()
{
cout<<"Destructor of C class"<<endl;
}
};
int main()
{
C obj;
cout<<"Main Program"<<endl;
return 0;
}
```

# Output:

Default Constructor of A class
Default Constructor of B class