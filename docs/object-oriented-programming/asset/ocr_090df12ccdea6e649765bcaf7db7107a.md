# Creating a Default Constructor

In C++, a constructor is the first member of a class that is invoked automatically when an object of the class is created. This means that whenever an object of a class is created, the constructor of the class is invoked. However, what would happen when you do not declare a constructor in a class? In that case, the C++ compiler creates a constructor for your class. This compiler created constructor is called the default constructor. A default constructor is a constructor that either has no parameter, or has parameters with default values.

You can create a default constructor in a class by simply adding a constructor without any argument and providing the same name as the class name, in the public section of the class. When you declare an instance (an object) of a class, whether you use that object or not, constructor of the class is invoked automatically. Listing 47 shows an example of creating a default constructor in a class (you can find this example in the DefaultConstructor.cpp file on the CD in the codechapter 2 folder).

+   ▶ Listing 47: Creating a Default Constructor

```
#include<iostream.h>
class NumberInitialization
{
 int x,y;
 public:
 NumberInitialization();
};
NumberInitialization:: NumberInitialization ()
{
 cout<<"Default constructor calling"<<endl;
 x=0;
 y=0;
 cout<<"x="<<x<<endl;
 cout<<"y="<<y<<endl;
}
int main()
{
 NumberInitialization n1;
 cout<<"Program Over\n";
 return 0;
}
```

# Output:

Default constructor calling
x=0
y=0
Program Over

The NumberInitialization class has a constructor, called NumberInitialization (), with no parameter to initialize the data members, x and y, of the class. Such kind of constructors are called default constructors.