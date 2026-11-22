After creating a default constructor, let's discuss how to code a parameterized constructor within a class.

# Creating a Parameterized Constructor

Similar to a function, you can pass arguments to a class constructor. Constructors with arguments are called parameterized constructors. In C++, a constructor with arguments can co-exist with another constructor without any argument. This concept is called constructor overloading.

You learn more about constructor overloading later in this chapter.

Listing 48 shows an example of a constructor with parameters (you can find this example in the ParameterizedConstructor.cpp file on the CD in the code\chapter 2 folder):

# ▶ Listing 48: Creating a Parameterized Constructor

```
#include<iostream.h>
class NumberInitialization
{
int x,y;
public:
NumberInitialization();
//Default constructor prototype
NumberInitialization(int a, int b);
//Parameterized constructor prototype
};
NumberInitialization::NumberInitialization()
{
cout<<"Default constructor calling"<<endl;
x=0;
y=0;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
}
NumberInitialization::NumberInitialization(int a, int b)
{
cout<<"Parameterized constructor calling"<<endl;
x=a;
y=b;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
}
int main()
{
NumberInitialization n1;
NumberInitialization n2(23,33);
cout<<"Program over"<<n;
return 0;
}
```