
there will be many classes with single argument constructors where you don't want this to happen.
In these situations, you can use the explicit keyword in the definition of the constructor to
prevent it:

```
explicit CBox(double side): m_Length(side), m_Width(side), m_Height(side) {}
```

With the constructor declared as explicit, it will only be called when it is explicitly invoked, and it
will not be used for implicit conversions. With the constructor declared as explicit, the statement
assigning the value 99.0 to the box object will not compile. In general, unless you want your
single-parameter constructors to be used as implicit-type conversions, it is best to declare all such
constructors as explicit.

There's another way you can get implicit conversions that you may not intend. In the previous
version of the CBox class, the constructor has default values for all three parameters. This is how it
looks using an initialization list:

```
CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0) :
m_Length(lv), m_Width(bv), m_Height(hv)
{
cout << endl << "Constructor called.";
}
```

Because there are default values for the second and third parameters, the following statements will
compile:

```
CBox box;
box = 99.0;
```

This time, you will get an implicit call to the constructor above with the first argument value as 99.0
and the other two arguments with default values. This is unlikely to be what you want. To prevent
this, make the constructor explicit:

```
explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0) :
m_Length(lv), m_Width(bv), m_Height(hv)
{
cout << endl << "Constructor called.";
}
```

## PRIVATE MEMBERS OF A CLASS

Having a constructor that sets the values of the data members of a class object, but still admits
the possibility of any part of a program being able to mess with what are essentially the guts of
an object, is almost a contradiction in terms. To draw an analogy, after you have arranged for a
brilliant surgeon such as Dr. Kildare, whose skills were honed over years of training, to do things to
your insides, letting the local plumber or bricklayer have a go hardly seems appropriate. You need
some protection for your class data members.

You can get the security you need by using the keyword private when you define the class
members. Class members that are private can, in general, be accessed only by member functions of a class. There's one exception, but we'll worry about that later. A normal function has no direct means of accessing the private members of a class. This is shown in Figure 7-6.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_424_0.png)

## FIGURE 7-6

Having the possibility of specifying class members as private also enables you to separate the interface to the class from its internal implementation. The interface to a class is composed of the public members and the public member functions, in particular, because they can provide indirect access to all the members of a class, including the private members. By keeping the internals of a class private, you can later modify them to improve performance, for example, without necessitating modifications to the code that uses the class through its public interface. To keep data and function members of a class safe from unnecessary meddling, it's good practice to declare those that don't need to be exposed as private. Only make public what is essential to the use of your class.

## TRY IT OUT Private Data Members

You can rewrite the CBox class to make its data members private.

```cpp
// Ext_07.cpp
// A class with private members
#include <iostream>
using std::cout;
using std::endl;

class CBox                             // Class definition at global scope
{
   public:
   // Constructor definition using an initialization list
   explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0):
      m_Length(lv), m_Width(bv), m_Height(hv)
   {
      cout << endl << "Constructor called.";
   }

   // Function to calculate the volume of a box
   double Volume()
   {
      return m_Length*m_Width*m_Height;
   }

   private:
   double m_Length;                     // Length of a box in inches
   double m_Width;                      // Width of a box in inches
   double m_Height;                     // Height of a box in inches
};

int main()
{
   CBox match(2.2, 1.1, 0.5);           // Declare match box
   CBox box2;                           // Declare box2 - no initial values

   cout << endl
      << "Volume of match = "
      << match.Volume();

   // Uncomment the following line to get an error
   // box2.m_Length = 4.0;

   cout << endl
      << "Volume of box2 = "
      << box2.Volume();

   cout << endl;
   return 0;
}
```

## How It Works

The CBox constructor is now explicit to prevent unwanted implicit conversions. The definition of the CBox class now has two sections. The first is the public section containing the constructor and the member function Volume(). The second section is specified as private and contains the data members. Now, the data members can only be accessed by the member functions of the class. You don't have to modify any of the member functions — they can access all the data members of the class, anyway. If you uncomment the statement in the function main() that assigns a value to the m_Length member of the object box2, however, you'll get a compiler error message confirming that the data member is inaccessible. If you haven't already done so, take a look at the members of the CBox class in Class View; you'll see that the icon alongside each member indicates its accessibility; a small padlock in the icon shows when a member is private.

A point to remember is that using a constructor or a member function is now the only way to get a value into a private data member of an object. You have to make sure that all the ways in which you might want to set or modify private data members of a class are provided through member functions.

You can also put functions into the private section of a class. In this case, they can only be called by other function members of the same class. If you put the function Volume() in the private section, you will get a compiler error from the statements that attempt to use it in the function main(). If you put the constructor in the private section, you won't be able to declare any objects of the class type.

The preceding example generates this output:

```
Constructor called.
Constructor called.
Volume of match = 1.21
Volume of box2 = 1
```

The output demonstrates that the class is still working satisfactorily, with its data members defined as having the access attribute private. The major difference is that they are now completely protected from unauthorized access and modification.

If you don't specify otherwise, the default access attribute that applies to members of a class is private. You could, therefore, put all your private members at the beginning of the class definition and let them default to private by omitting the keyword. It's better, however, to take the trouble to explicitly state the access attribute in every case, so there can be no doubt about what you intend.

Of course, you don't have to make all your data members private. If the application for your class requires it, you can have some data members defined as private and some as public. It all depends on what you're trying to do. If there's no reason to make members of a class public, it is better to make them private, as it makes the class more secure. Ordinary functions won't be able to access any of the private members of your class.

### Accessing private Class Members

On reflection, declaring the data members of a class as private is rather extreme. It's all very well protecting them from unauthorized modification, but that's no reason to keep their values a secret. What you need is a Freedom of Information Act for private members.

You don't have to start writing to your state senator to get it — it's already available to you. All that's necessary is to write a member function to return the value of a data member. Look at this member function for the class CBox:

```
inline double CBox::GetLength()
{
   return m_Length;
}
```
