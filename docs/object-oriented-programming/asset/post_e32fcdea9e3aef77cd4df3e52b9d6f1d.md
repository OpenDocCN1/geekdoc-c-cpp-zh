
## Listing 63: Implementing Multilevel Inheritance

```cpp
#include<iostream.h>
class A
{
protected:
    int a;
};
class B: public A
{
protected:
    int b;
public:
    void display()
    {
        a=10;
        b=20;
        cout<<"Class B Display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Value in variable b="<<b<<endl;
    }
};
class C: public B
{
protected:
    int c;
public:
    void display()
    {
        a=10;
        b=20;
        c=30;
        B::display();
        cout<<"Class C Display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Value in variable b="<<b<<endl;
        cout<<"Value in variable c="<<c<<endl;
    }
};
int main()
{
    C object;
    object.display();
    return 0;
}
```

### Output:

```
Class B Display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20
Class C Display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20
Class C variable calling
Value in variable c=30
```

In Listing 63, three classes, A, B, and C are created. Class B is inherited from class A, and class C is inherited from class B. This means that the class C is the derived class of class A and at the same time it is the base class of class C. The A class has a protected variable, a, and the B class has a protected variable, b. Both, the a and b variables are initialized and displayed in the display() function of the B class. Then, the display() function of the C class explicitly calls the display() function of the B class, and also has its own additional functionality. Finally, in the main() function, the object of the C class invokes the display() function of its own class as well as of the B class.

It is important to note that, in multilevel inheritance, the order in which constructors of the base and derived classes are invoked is base-to-derived and for destructors, the order is derived-to-base. Listing 64 shows the order in which a constructor and destructor are invoked in multilevel inheritance in the ConsDes_MultilevelInheritance.cpp file (you can find the ConsDes_MultilevelInheritance.cpp file on the CD in the code\chapter2 folder).

## Listing 64: Invoking a Constructor and Destructor in Multilevel Inheritance

```cpp
#include<iostream.h>
class vehicle
{
public:
Vehicle()
{
cout<<"constructor of Vehicle class"<<endl;
}
~Vehicle()
{
cout<<"Destructor of Vehicle class"<<endl;
}
};
class Maruti: public Vehicle
{
public:
Maruti()
{
cout<<"Constructor of Maruti class"<<endl;
}
~Maruti()
{
cout<<"Destructor of Maruti class"<<endl;
}
};
class Car: public Maruti
{
public:
Car()
{
    cout<<"Constructor of Car class"<<endl;
}
~Car()
{
    cout<<"Destructor of Car class"<<endl;
}
};
int main()
{
    Car zen;
    cout<<"Main program is here"<<endl;
    return 0;
}
```

### Output:

```
Constructor of Vehicle class
Constructor of Maruti class
Constructor of Car class
Main program is here
Destructor of Car class
Destructor of Maruti class
Destructor of Vehicle class
```

In Listing 64, the object, zen, of the Car class invokes the constructor of the base class, that is, the Vehicle class first, and then it invokes the constructors of the Maruti and Car classes. However, the order of invocation of destructors is reversed, that is, first, the destructor of the Car class is invoked, followed by the invocation of the destructor of the Maruti class, and then the destructor of the Vehicle class is called.

Let's learn about the multiple inheritance in the next subsection.

## Multiple Inheritance

A form of inheritance where a derived class is inherited from two or more base classes is called multiple inheritance. Figure 5 shows an example of multiple inheritance:

![](img/f9857ae7ef08568f471b41c07cb64954_135_0.png)

Figure 5: Displaying Multiple Inheritance

In Figure 5, class C is inherited from two base classes, A and B.
Listing 65 shows an example of multiple inheritance in the MultipleInheritance.cpp file (you can find the MultipleInheritance.cpp file on the CD in the code/chapter 2 folder):

## Listing 65: Implementing Multiple Inheritance

```cpp
#include<iostream.h>
class A
{
protected:
int a;
};
class B
{
protected:
int b;
};
class C: public A, public B
{
protected:
int c;
public:
void display()
{
a=10;
b=20;
c=30;
cout<<endl<<"Class C Display method"<<endl;
cout<<"Class A variable calling"<<endl;
cout<<"Value in variable a="<<a<<endl;
cout<<"Class B variable calling"<<endl;
cout<<"Value in variable b="<<b<<endl;
cout<<"Class C variable calling"<<endl;
cout<<"Value in variable c="<<c<<endl;
}
};
int main()
{
C object;
object.display();
return 0;
}
```

### Output:

```
Class C display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20
Class C variable calling
Value in variable c=30
```

In Listing 65, A and B are the base classes of the C class. The member variables, a and b, of the A and B classes respectively, are inherited by class C. In the main() function, the object of the C class invokes the display() function of the C class.

When a class is inherited from more than one base class, the object of the derived class invokes the constructors of base classes as well as of its own class, in the order of base-to derived. Listing 66 shows the order in which constructors are invoked in multiple inheritance in the ConsOrder_MultipleInheritance.cpp file (you can find the ConsOrder_MultipleInheritance.cpp file on the CD in the code/chapter 2 folder):

## Listing 66: Invoking Constructors in Multiple Inheritance

```cpp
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
class C: public A, public B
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

### Output:

```
Default Constructor of A class
Default Constructor of B class
Default Constructor of C class
Main Program
Destructor of C class
Destructor of B class
Destructor of A class
```

In Listing 66, three classes, A, B, and C are created. Each class has its own pair of default constructor and a destructor. Class C is derived from the A and B base classes. The object, obj, of the C class invokes the constructors of all the classes in the order of inheritance, that is, the constructor of class A, then the constructor of class B, and then the constructor of class C. However, the destructors of these classes are invoked in just reversed order, that is, derived to base.

It is important to note that changing the order of inheritance affects the order of constructor and destructor invocation. Listing 67 shows how the order of constructor invocation is affected when the order of inheritance is changed in the ConsOrderAffectInheritance.cpp file (you can find the ConsOrderAffectInheritance.cpp file on the CD in the code\chapter 2 folder):

## Listing 67: Modifying the Order of Inheritance

```cpp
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

class C: public B, public A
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
};
int main()
{
    C obj;
    cout<<"Main Program"<<endl;
    return 0;
}
```

### Output:

```
Default Constructor of B class
Default Constructor of A class
Default Constructor of C class
Main Program
Destructor of C class
Destructor of A class
Destructor of B class
```

In Listing 67, A and B are base classes of class C. However, the order of inheritance is changed from Listing 66, that is, class C is inherited from the B class first and then from the A class, as shown in the following code snippet:

```
class C: public B, public A
{
};
```

This changed order of inheritance also affects the order of constructor invocation and of destructor invocation for all the three classes: A, B, and C. Now, the object of class C, within the main() function, invokes the constructor of class B first, then it invokes the constructor of class A, and then the constructor of class C. However, the destructors are invoked in the opposite sequence, that is, the destructor of the class C is invoked first, then the destructor of class A is invoked, and finally, the destructor of class B.

What happens when the base classes in multiple inheritance have constructors with parameters? In such a case, the derived class invokes the base class constructors explicitly. Listing 68 shows explicit invocation of base class constructors in multiple inheritance in the ExplicitInvokeBaseCons.cpp file (you can find the ExplicitInvokeBaseCons.cpp file on the CD in the code\chapter 2 folder):

## Listing 68: Invoking a Base Class Constructor Explicitly in Multiple Inheritance

```cpp
#include<iostream.h>
class A
{
public:
A()
{
cout<<"Default Constructor of A class"<<endl;
}
A(int a)
{
cout<<"Parameterized constructor of A class, storing the value of a"<<a<<endl;
```
