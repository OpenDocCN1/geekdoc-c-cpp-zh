+   - Overloaded operators follow the syntax rules of the original operators that cannot be overridden.
+   - You cannot use friend functions to overload certain operators. Table 18 lists the operators that cannot be overloaded with friend functions:

# Table 18: Operators that Cannot Be Overloaded with Friend Functions

| Operators | Description |
| :--- | :--- |
| = | Assignment operator |
| () | Function call operator |
| [] | Subscripting operator |
| -> | Class member access operator |

Let's overload the binary + operator to make your concept of operator overloading clear. Listing 28 shows the overloading of the addition(+) operator in a class as a member function (you can find this example in the AdditionOperatorOverload.cpp file on the CD in the code/chapter 2 folder).

# Listing 28: Overloading of the Addition Operator (+) as a Member Function

```
#include<iostream.h>
class Distance
{
int i;
public:
Distance(int a=0)
{
i=a;
}
Distance operator +(Distance &o2)
{
int j=i+o2.i;
return Distance(j);
}
void display()
{
cout<<i<<endl;
}
};
void main()
{
Distance length1(20),length2
(100),length3;
length3=length1+length2;
cout<<"The length in first object: ";
length1.display();
cout<<"The length in second object: ";
length2.display();
```