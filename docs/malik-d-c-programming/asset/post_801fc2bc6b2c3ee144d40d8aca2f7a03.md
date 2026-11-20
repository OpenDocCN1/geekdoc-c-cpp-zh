

## EXAMPLE 13-2

In Chapter 11, we defined the class rectangleType. We will add a function to this class to illustrate how the pointer this works. We do not give the complete definition of this class. We only show the function that uses the pointer this to return the whole object. The complete definition can be found at the Web site accompanying this book.

```
class rectangleType
{
public:
    //The functions setDimension, getLength, getWidth, area,
    //perimeter, print, and the constructors are the same as before.

    rectangleType doubleDimensions ();
    //Postcondition: length = 2 * length;
    //             width = 2 * width;

private:
    double length;
    double width;
};
```

Suppose that the definition of the member function doubleDimensions is:

```
rectangleType rectangleType::doubleDimensions()
{
    length = 2 * length;
    width = 2 * width;

    return *this;
}
```

The function doubleDimensions doubles both the length and width of the object and uses the pointer this to return the value of the entire object.

Consider the following function main:

```
//Chapter 13: this pointer illustration
#include <iostream>        //Line 1
#include <iomanip>         //Line 2
#include "rectangleType.h" //Line 3
using namespace std;       //Line 4

int main()                 //Line 5
{                          //Line 6
    rectangleType oldYard(20.00, 10.00); //Line 7
    rectangleType newYard;               //Line 8

    cout << fixed << showpoint << setprecision(2); //Line 9
    cout << "Line 10: Area of oldYard = " 
<< oldYard.area() << endl; //Line 10
newYard = oldYard.doubleDimensions(); //Line 11
cout << "Line 12: Area of newYard = " 
<< newYard.area() << endl; //Line 12
return 0; //Line 13
} //Line 14
```

## Sample Run

```
Line 10: Area of oldYard = 200.00
Line 12: Area of newYard = 800.00
```

For the most part, the output is self-explanatory. The statement in Line 7 creates the object oldYard and sets the length and width to 20.00 and 10.00, respectively. The statement in Line 8 creates the object newYard using the default constructor sets the length and width to 0.00, and 0.00, respectively. The statement in Line 10 outputs the area of oldYard. The statement in Line 11 doubles the dimensions of oldYard and then the object oldYard, with new length and width, is returned by the pointer this. The assignment operator then copies the value of oldYard into newYard. The statement in Line 12 outputs the area of newYard.

The following example shows another way of how the pointer this works.

## EXAMPLE 13-3

Consider the following class:

```
class rectangleType
{
public:
    void setDimension(double l, double w);
    double getLength() const;
    double getWidth() const;
    double area() const;
    double perimeter() const;
    void print() const;
    rectangleType& setLength(double l);
    //Function to set the length.
    //Postcondition: length = l
    // After setting the length, a reference to the object,
    // that is, the address of the object, is returned.
    rectangleType& setWidth(double w);
    //Function to set the width.
    //Postcondition: width = w
    // After setting the width a reference to the object,
    // that is, the address of the object, is returned.
    rectangleType(double l = 0.0, double w = 0.0);
private:
double length;
double width;
};
```

Note that the definition of the class rectangleType is the same as given in Chapter 11, except that here, in the definition of the class rectangleType, we have added the functions setLength and setWidth to individually set a rectangle's length and width, and then return the entire object. We have also replaced the constructors with the constructor with default parameters.

The definitions of the functions print, setDimension, getLength, getWidth, area, and perimeter are the same as before. The definition of the constructor with default parameters is the same as the definition of the constructor with parameters. The definitions of the functions setLength and setWidth are as follows:

```
rectangleType& rectangleType::setLength(double l)
{
 length = l;
 return *this;
}
```

```
rectangleType& rectangleType::setWidth(double w)
{
 width = w;
 return *this;
}
```

The following program shows how to use the class rectangleType. (We assume that the definition of the class rectangleType is in the file rectangleType.h.)

```
//Test Program: class rectangleType
```

```
#include <iostream>       //Line 1
#include <iomanip>      //Line 2
#include "rectangleType.h"  //Line 3

using namespace std;      //Line 4

int main()                //Line 5
{                         //Line 6
  rectangleType myRectangle;   //Line 7
  rectangleType yourRectangle; //Line 8

  cout << fixed << showpoint << setprecision(2); //Line 9

  myRectangle.setLength(15.25).setWidth(12.00); //Line 10

  cout << "Line 11 -- myRectangle: ";  //Line 11
  myRectangle.print();         //Line 12
  cout << endl;                //Line 13
  yourRectangle.setLength(18.50);       //Line 14
  cout << "Line 15 -- yourRectangle: "; //Line 15
  yourRectangle.print();                //Line 16
  cout << endl;                         //Line 17
  yourRectangle.setWidth(7.50);         //Line 18
  cout << "Line 19 -- yourRectangle: "; //Line 19
  yourRectangle.print();                //Line 20
  cout << endl;                         //Line 21
  return 0;                             //Line 22
}                                     //Line 23
```

## Sample Run

```
Line 11: myRectangle: Length = 15.25; Width = 12.00
Line 15: yourRectangle: Length = 18.50; Width = 0.00
Line 19: yourRectangle: Length = 18.50; Width = 7.50
```

The statements in Lines 7 and 8 declare and, using the constructor with default parameters, initialize the objects myRectangle and yourRectangle, to default values. Consider the statement in Line 10, which is:

```
myRectangle.setLength(15.25).setWidth(12.00);
```

First the expression: myRectangle.setLength(15.25)

is executed because the associativity of the dot operator is from left to right. This expression sets the length of myRectangle to 15.25 and returns a reference of the calling object, which is myRectangle. Thus, the returned *this pointer makes the next expression executed equivalent to myRectangle.setWidth(12.00)

```
myRectangle.setWidth(12.00)
```

which sets the width of myRectangle to 12.00. By returning the dereferenced this pointer, member functions can be “chained” like this. The statement in Line 12 outputs the value of myRectangle.

The statement in Line 14 sets the length of the object yourRectangle to 18.50, and ignores the *this value returned. The statement in Line 16 outputs the value of yourRectangle. Notice the output in Line 15. The value printed for width is 0.00, which was stored when the object was declared in Line 8. Next, the statement in Line 18 sets the width of yourRectangle, and the statement in Line 20 outputs the value of yourRectangle.

## Friend Functions of Classes

A **friend function** of a class is a nonmember function of the class but has access to all of the members (**public** or **non-public**) of the class. To make a function be a friend to a class, the reserved word **friend** precedes the function prototype (in the class definition). The word **friend** appears only in the function prototype in the class definition, not in the definition of the **friend** function. In other words, friendship is always given by the class, never taken by the function.

Consider the following statements:

```
class classIllusFriend
{
    friend void two(/*parameters*/);
    .
    .
    .
};
```

In the definition of the **class classIllusFriend**, **two** is declared as a **friend** of the **class classIllusFriend**. That is, it is a nonmember function of the **class classIllusFriend**. When you write the definition of the function **two**, any object of type **classIllusFriend**, which included in the definition as either a local variable of **two** or a formal parameter of **two**, can access its **private** members within the definition of the function **two**. (Example 13-4 illustrates this concept.) Moreover, because a **friend** function is not a member of a class, its declaration can be placed within the **private**, **protected**, or **public** part of the class. However, they are typically placed before any member function declaration.

## DEFINITION OF A FRIEND FUNCTION

When writing the definition of a **friend** function, the name of the class and the scope resolution operator do not precede the name of the **friend** function in the function heading because it is not a member function of the class. Also, recall that the word **friend** does not appear in the heading of the **friend** function's definition. Thus, the definition of the function **two** in the previous **class classIllusFriend** is:

```
void two(/*parameters*/)
{
    .
    .
    .
}
```

Of course, we will place the definition of the **friend** function in the implementation file.

The next section illustrates the difference between a member function and a nonmember function (**friend** function) when we overload some of the operators for a specific class.

The following example shows how a **friend** function accesses the **private** members of a class.

