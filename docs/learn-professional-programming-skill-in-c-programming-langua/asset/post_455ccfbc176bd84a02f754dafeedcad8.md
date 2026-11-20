
```
void display()
{
cout<<"The value of x = "<<x<<"\n";
cout<<"The value of y = "<<y;
}
};
int main()
{
A Obj1; //Declare an object Obj1 from class A
Obj1.input(); //Invoked the member function input()
Obj1.display(); //Invoked the member function display()
getch();
return 0;
}
```

In the above program we declared two private integer variables x and y and two public member functions i.e. input() and display() in a class A and in the main function of the program we declared an object Obj1 of the class A and invoked both the member functions input() and display() using the object Obj1. When we run the above program then the object Obj1 first invokes the member function input() that reads two integer values from the keyboard and stores the input values in the variables x and y. The object Obj1 then invokes the second member function display() that displays the values of variable x and variable y on the screen.

## Destructor

A destructor is a special member function of a class that is automatically invoked or called when an object of a class is destroyed. A destructor is usually used to release the previously allocated dynamic memory, release other resources previously allocated to a process, and release the database connection and so on. The name of a destructor is similar to the name of its class name and a special symbol that is called tilde ~ is used with the destructor name as a prefixed. The constructor and destructor are both the member functions of a class and both have the same names as a class name but the main difference between the constructor and the destructor is that a constructor is invoked or called when an object is created while a destructor is invoked or called when an object is destroyed. Following are some characteristics of a destructor:

- The name of a destructor is the same as the name of its class and a tilde ~ symbol is used with a destructor name as a prefixed.
- A destructor cannot take any arguments or parameters unlike a constructor.
- A destructor has no return type like a constructor.
- A single class has only a single destructor. It means that we cannot declare more than one destructor in a single class.
- A destructor cannot be overloaded because it does not take any arguments and the overloaded destructors cannot be differentiated without arguments. Therefore, we cannot overload a destructor.

## Encapsulation/ Data Hiding

This feature of a class describes the ability of an object to hide its data and functions from rest of the program. When we declared an object from a class then it combines or bundled all the member data and member functions of that class. The combination of member data and member functions of a class into a single object is called data encapsulation or data hiding. The data of a class can be hiding by using the private and protected access modifiers with the class member data and member functions.

## Inheritance

It is a process in which we derive new classes from the existing classes. The existing classes are called base classes, parent classes, or super classes and the new classes are called derived classes, subclasses, or child classes. When we derive a new class from an existing class then all the members (member data and member functions) of the base or parent class are inherited into the derived or child class. A derived class can access the member functions and member data of the base or parent class. The accessibility of the parent class members depends on the access Modifiers. Each member of a class is declared with a specific access Modifier such as private, public, and protected. Each access Modifier has its own scope and access level. When we derive a new class from an existing class then derived class or child class can access all the public and protected members of the parent class but cannot access the private members of the parent class. The private members are always local to the class where they are declared and they cannot be accessed outside from that class. A new class can be derived from one or from more existing classes. When we derived a new class from one existing class then this process is called single inheritance and when we derived a new class from more than one existing classes then this process is called multiple inheritance.

When we derived a new class or child from a base class then all the members (member data and member functions) of a base class are inherited into the new or child class except the constructors, destructor, overloaded operators, and friend functions of a base class. The constructors, a destructor, overloaded operators, and friend functions of a base class are not inherited into the child class and the child class cannot use or access the constructors and a destructor of the base class directly. To derive new classes from existing classes the following general declaration is used:

```
class Derived_Class : Access-Modifier Base_Class
```

In the above declaration the **Derived_Class** specifies a derived or child class name we want to derive from an existing class, the **Access-Modifier** specifies an access modifier such as private, public, and protected, and the **Base_Class** specifies the existing class name from which we want to derive a new class. A new class is derived from an existing class by using one of the Access-Modifier. An Access-Modifier is used to control the access level of the existing or base class members.

## Types of Inheritance according to Access Level

When we derive a child class from a base or parent class then we use an Access-Modifier to control the access level or accessibility of the base or parent class members. Each Access-Modifier performs some restrictions on a child class when we derive it from a base class. When we do not use an Access-Modifier then the private Access-Modifier is used by default that does not inherits the members of the base or parent class into the child or derived class. According to the access level there is the following three types of inheritance:

- Public Inheritance
- Protected Inheritance
- Private Inheritance

### Public Inheritance

When we derive a child class from a public base class then the public members of the base class becomes public members of the child or derived class, the protected members of the base class become protected members of the child or derived class, and the private members of the base class do not inherit in the child or derived class. Following is the general declaration of the public inheritance:

```
class Derived_Class : public Base_Class
```

### Protected Inheritance

When we derive a child class from a protected base class then the public and protected members of the base class become protected members of the child class and private members of the base class do not inherit in the child class. Following is the general declaration of the protected inheritance:

```
class Derived_Class : protected Base_Class
```

### Private Inheritance

When we derive a child class from a private base class then the public and protected members of the base class becomes the private members of the child class and the private members do not inherit in the child class. Following is the general declaration of the private inheritance:

```
class Derived_Class : private Base_Class
```

## Program # 5

```
Write a program that demonstrates inheritance.
#include <iostream>
#include <conio.h>
using namespace std;

class A
{
public:
void funcA()
{
cout<<"The Function of Class A"<<"\n";
}
};

class B : public A
{
public:
void funcB()
{
cout<<"The function of Class B";
}
};

int main()
{
A Obj1;
B Obj2;
Obj1.funcA(); //call function funcA() of Class A using the
//object of class A
Obj2.funcA(); //call function funcA() of Class A using the
//object of class B
Obj2.funcB(); //call function funcB() of Class B using the
//object of class B
getch();
return 0;
}
```

In the above program we declared two classes such as class A and class B. The class A is a parent or a base class of class B and class B is a child or derived class of class A because we derived class B from class A. When we derive a new class from an existing class then all the member data and member functions of the existing or parent class are inherited into the derived or child class according to the access modifiers we used with the members of the base or parent class. The derived or child class can access all the data members and all the member functions of its parent class but the parent class cannot access the member data and member functions of its child class directly. In the above program we declared two objects Obj1 and Obj2 in the main function of the program. The object Obj1 is declared from class A and the object Obj2 is declared from class B. The object of class A Obj1 only can access and call the function of its own class i.e. funcA() and cannot access and call the member function funcB() of class B directly while the object Obj2 of class B can access and call the member function of class A as well as the member function of its own class directly because class B is a child class of class A and the member function funcA() is a public member function of class A that is inherited in class B.

## Accessing the members of Child Classes using the Base Class

The base or parent class object cannot access the members of its child class directly. The base or parent class can access the member functions of the derived or child class if the parent and child classes have the same name functions and that function is declared as a
