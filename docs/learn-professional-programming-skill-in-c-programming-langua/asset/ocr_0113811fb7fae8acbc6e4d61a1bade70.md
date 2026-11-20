child class object to access the overridden member function of its base or parent class:

Child_Class_Object . Base_Class_Name :: Function_Name

In the above declaration the Child_Class_Object indicates name of the child class object we want to use it to access the overridden function of the base or parent class. The Base_Class_Name indicates the name of the base or parent class, the double full colon :: indicates the Scope Resolution Operator, and the Function_Name indicates the overridden function of the base or parent class we want to access it using an object of the derived or child class. Following is the programming example of the derived or child class object and the Scope Resolution Operator to access the overridden function of the base class:

# Program # 9

Write a program that accesses the overridden member function of a base class using the object of the derived or child class.

#include <conio.h>
#include <iostream>
using namespace std;
class BaseClass
{
public:
void Func1()
{
cout<<"The Function Func1() of the Bass Class\n";
}
};
class ChildClass : public BaseClass
{
public:
void Func1()
{