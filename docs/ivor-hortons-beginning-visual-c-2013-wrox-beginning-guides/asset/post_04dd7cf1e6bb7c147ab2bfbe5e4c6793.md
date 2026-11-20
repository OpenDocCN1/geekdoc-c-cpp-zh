
## How It Works

The CBox constructor is explicit to prevent implicit conversions. The CBox class definition now has two sections. The first is the public section containing the constructor and the member function, volume(). The second section is specified as private and contains the data members. The data members can only be accessed by the member functions of the class. You don't have to modify any of the member functions — they can access all the data members of the class anyway. If you uncomment the statement in main() that assigns a value to the m_Length member of the box2 object, you'll get a compiler error message confirming that the data member is inaccessible. If you haven't already done so, take a look at the members of the CBox class in Class View; the icon alongside a member indicates its accessibility; a small padlock in the icon shows when a member is private.

A point to remember is that using a constructor or a member function is the only way to get a value into a private data member of an object. You have to make sure that all the ways in which you might want to set or modify private data members of a class are provided for through member functions.

You can put functions in the private section of a class. In this case, they can only be called by other member functions. If you put the volume() function in the private section, you will get compiler errors for the statements that attempt to use it in main(). If you put the constructor in the private section, you won't be able to create any objects of the class type.

The example generates this output:

```
Constructor called.
Constructor called.
Volume of match = 1.21
Volume of box2 = 1
```

The output demonstrates that the class is still working satisfactorily, with its data members defined as private. The major difference is that they are now completely protected from unauthorized access and modification.

If you don't specify otherwise, the default access attribute for class members is private. You could put all your private members at the beginning of the class definition and leave them default to private. It's better, however, to explicitly state the access attribute in every case, so there is no doubt about what you intend.

Of course, you don't have to make all data members private. If the application for your class requires it, you can have some data members defined as private and some as public. It depends on what you're trying to do. If there's no reason to make members public, it's better to make them private because it makes the class more secure. Ordinary functions can't access the private members of your class.

## Accessing private Class Members

On reflection, declaring the data members of a class as private is rather extreme. It's all very well protecting them from unauthorized modification, but that's no reason to keep their values a secret. What you need is a Freedom of Information Act for private members. You don't have to start writing to your state senator to get it — it's already available. You can write a member function to return the value of a data member. Look at this member function for the CBox class:

```cpp
inline double CBox::getLength()
{
   return m_Length;
}
```

Just to show how it looks, I have written this as a member function definition that is external to the class. I've specified it as inline because we'll benefit from the speed increase without increasing the size of the code much. As I said earlier, this is not strictly necessary with Visual C++. With the definition of the function in the public section of the class, you can use it like this:

```cpp
double len {box2.getLength()}; // Obtain data member length
```

You can write a similar function for each data member that you want to make available to the outside world, and their values can be accessed without prejudicing the security of the class. Of course, if the function definitions are within the class, they will be inline by default.

### The friend Functions of a Class

There will be circumstances when you want certain selected functions that are not members of a class to be able to access all the members of a class — a sort of elite group with special privileges. Such functions are called *friend functions* of a class and are defined using the keyword *friend*. You can either include the prototype of a friend function in the class definition, or you can include the whole function definition. Functions that are friends of a class and are defined within the class definition are also inline by default.

> NOTE Friend functions are not members of the class, so the access attributes do not apply to them. They are just ordinary global functions with special privileges.

Imagine that you want to implement a friend function in the CBox class to compute the surface area of a CBox object.

### TRY IT OUT Using a friend function to Calculate the Surface Area

You can see how a friend function works in the following example:

```cpp
// Ex7_08.cpp
// Creating a friend function of a class
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;

class CBox
{
    public:
        // Constructor definition
        // (double lv, double wv, double hv) :
        m_Length( lv ) , m_Width( wv ) , m_Height{ hv }
        {
            cout << "3-arg Constructor called." << endl;
        }

        explicit CBox(double side) : CBox( side, side, side )
        {
            cout << "1-arg Constructor called." << endl;
        }

        CBox() = default;

        // Function to calculate the volume of a box
        double volume()
        {
            return m_Length*m_Width*m_Height;
        }

    private:
        double m_Length;        // Length of a box in inches
        double m_Width;         // Width of a box in inches
        double m_Height;        // Height of a box in inches

        // Friend function
        friend double boxSurface(const CBox& aBox);
    };

    // friend function to calculate the surface area of a Box object
    double boxSurface(const CBox& aBox)
    {
        return 2.0*aBox.m_Length*aBox.m_Width +
               aBox.m_Width*aBox.m_Height +
               aBox.m_Height*aBox.m_Width;
    }

    int main()
    {
        CBox match( 2.2, 1.1, 0.5 );    // match box using 3-arg constructor
        CBox cube{ 5.0 };               // Define cube using 1-arg constructor
        CBox box;                       // Define box using default constructor

        cout << "Volume of match = " << setw(10) << match.volume()
             << " Surface area = " << boxSurface(match) << endl;

        cout << setw(16) << "Volume of cube = " << setw(10) << cube.volume()
             << " Surface area = " << boxSurface(cube) << endl;

        cout << "Volume of box = " << setw(10) << box.volume()
             << " Surface area = " << boxSurface(box) << endl;

        return 0;
    }
```

This example also calls a constructor in the member initializer list and specifies that the default constructor should be included using the default keyword. The output is something like:

```
3-arg Constructor called.
3-arg Constructor called.
1-arg Constructor called.
Volume of match = 1.21 Surface area = 8.14
Volume of cube = 125 Surface area = 150
Volume of box = -7.92985e+185 Surface area = 5.14037e+124
```

## How It Works

You define the boxSurface() function as a friend of the CBox class by writing the function prototype in the class definition with the keyword friend at the front. The boxSurface() function is global, so it makes no difference where you put the friend definition within the class definition. It's a good idea to be consistent where you position this sort of definition, though. I chose to position it after all the public and private members of the class. Remember, a friend function isn't a class member, so all access attributes don't apply.

The friend function definition follows that of the class. You specify access to the data members of the object within the definition of boxSurface(), using the CBox object specified by the parameter. Because a friend function isn't a class member, the data members can't be referenced just by their names. They each have to be qualified by an object name in exactly the same way as an ordinary function accesses public members. A friend function is the same as an ordinary function, except that it can access all the members of the class for which it is a friend, without restriction.

The output should be exactly what you would expect. The first line of output is from the constructor that creates the match object. The second line of output is from the call of the three-arg constructor in the constructor initializer list of the one-arg constructor. The third line of output is from the body of the one-arg constructor so this demonstrates that the member initializer list executes before the body of a constructor.

The friend function is computing the surface area of CBox objects from the values of the private data members. In the case of the box object created by the default constructor, the dimensions are junk values so the volume and surface area are also junk.

## Placing friend Function Definitions Inside the Class

You could combine the definition of the function with its definition as a friend of the CBox class within the class definition, and the code would run as before. The function definition in the class would be:

```cpp
friend double boxSurface(const CBox& aBox)
{
    return 2.0*(aBox.m_Length*aBox.m_Width +
                aBox.m_Length*aBox.m_Height +
                aBox.m_Height*aBox.m_Width);
}
```

However, this has a disadvantage. Although the function still has global scope, this might not be obvious to readers of the code, because the function is buried in the class definition.
