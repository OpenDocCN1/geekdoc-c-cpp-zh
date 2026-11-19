
operator+ overload. It merely uses the original C++ definition of the plus operator (+) for the addition of two int variables.

```cpp
#include <iostream>
using namespace std;

class FirstClass {
public:
FirstClass () {nr = 0;}
FirstClass (int x) {nr = x;}
void putNr (int x) { nr = x; }
int getNr () { return nr; }
void addNr (int x) { nr += x; }
void addNr () { ++nr; }
int operator+ (FirstClass& x)
{ return this->nr + x.nr; }
private:
int nr;
};

int main() { int c = 4, d = 7;
FirstClass A (3), B (5);
cout << "Sum of the nr data members of objects A and B is "
<< A + B << endl;
cout << "Sum of the two integers c and d is " << c + d << endl;
return EXIT_SUCCESS;
}
```

The output from running this program is shown immediately below.

```
Sum of the nr data members of objects A and B is 8
Sum of the two integers c and d is 11
```

Most C++ classes have more than one data member. So this means that the initial elementary class that was demonstrated above is decidedly the exception. When a class has more than one data member, the elementary arithmetic involving objects of the class becomes more complex, and the use of operator overloads helps to simplify the application programming requirements.

## 13.2.1 Overloads with Parameter Passing and Return by Value

A somewhat more complex example using an operator overload with a class definition is the definition of a class that supports objects containing ordered pairs of numbers used as coordinates on a Cartesian (x, y) plane. The definition of the **OrderedPair** class below illustrates each coordinate of a point object on the plane as a pair of data members. In addition, the definitions of the three types of constructors and an operator overload for plus (+) are shown. The **operator+** overload receives a single parameter of type **OrderedPair**, which is passed by value. This means that the **operator+** overload method receives a copy of the object and not a pointer to the original object that exists within the running program. Also, the return-type of this overload indicates that it returns an **OrderedPair** object to the calling program. These are only a few of the methods which can be defined for this class.

```cpp
class OrderedPair {
  public:
    OrderedPair ( );
    OrderedPair ( int a, int b );
    OrderedPair ( OrderedPair& z );
    OrderedPair operator+ ( OrderedPair );
  private:
    int x;
    int y;
};

OrderedPair::OrderedPair ( ) { x = y = 0; }
OrderedPair::OrderedPair ( int a, int b )
  { x = a; y = b; }

OrderedPair::OrderedPair ( OrderedPair& z )
  { x = z.x; y = z.y; }

OrderedPair OrderedPair::operator+ ( OrderedPair z )
  { OrderedPair temp;
  temp.x = x + z.x;
  temp.y = y + z.y;
  return temp; }
```

In the main function below, three OrderedPair objects are instantiated. Two are provided initial values using the overload constructor. The third is instantiated by the default constructor and will be assigned the result of executing the overloaded plus (+) operator.

```cpp
int main ( ) {
    OrderedPair A (1, 3), B (2, 5);
    OrderedPair C;
    C = A + B;
    return EXIT_SUCCESS;
}
```

You will notice that this example contains no output to the user's terminal display. This is because there is no method defined in the class that will output the OrderedPair data for an object. In many environments, programmers will overload the << operator to display the data members of such an object. An overload of the << operator is a local solution to a very specific problem. Instead, we create a more general solution by creating a pair of class methods which retrieve the values of the x and y data members from an OrderedPair object. These methods can be used in many other contexts to retrieve the values of those data members. The two methods are defined in the class definition as follows:

```cpp
double getX ( ) { return x; }
double getY ( ) { return y; }
```

Using these two methods, we can update the main function above to display the values of the data members of an object at the user's monitor.

```cpp
int main ( ) {
    OrderedPair A (1, 3), B (2, 5);
    OrderedPair C;
    C = A + B;
    cout << "The ordered pair of data members "
    << "for the sum is " << C.getX ( )
    << " and " << C.getY ( ) << endl;
    return EXIT_SUCCESS;
}
```

The output values of the OrderedPair resulting from this addition, as shown in the cout<< statement, are as follows:

The ordered pair of data members for the sum is 3 and 8

These are the expected results from the addition of the elements of the ordered pairs of values.

## 13.2.2 Overloads with Parameter Passing and Return by Reference

The definition of the OrderedPair class can be changed to include a definition of the operator+ overload that includes an OrderedPair parameter, which is passed by reference, and a return-type, which is declared to be by reference. The updated operator+ method is shown in the abbreviated class definition below.

```cpp
class OrderedPair {
public:
    ...
    OrderedPair& operator+ ( OrderedPair& z );
private:
    int x;
    int y;
};
```

```cpp
OrderedPair& OrderedPair::operator+ ( OrderedPair& z )
{
    x += z.x;
    y += z.y;
    return *this;
}
```

This method could have been written using the reference to the this object throughout the body of the method in those places where the data members of the this object appear.

```cpp
OrderedPair& OrderedPair::operator+ ( OrderedPair& z )
{ this->x += z.x;
  this->y += z.y;
  return *this; }
```

The OrderedPair parameter is passed to the operator+ method by reference, which means that a pointer value to the z object in the parameter list is passed to the function, and that the original z object itself is retained in the address space of the caller. Also, it is important to understand that this operator+ overload method is destructive. This method returns an object that is in fact the target of the operator+ method call in the calling program. This means that the object in the calling program that is the target of the operator+ invocation will be updated when the execution of the method is complete.

If we use the main() defined above, which uses the previous version of the class, we find that the results of the computation will be the same. Given the program code

```cpp
int main ( ) {
OrderedPair A (1, 3), B (2, 5);
OrderedPair C;
C = A + B;
cout << "The ordered pair of data members for the sum is "
<< C.getX ( ) << " and " << C.getY ( ) << endl;
return EXIT_SUCCESS;
}
```

The output of the cout<< statement above will be as follows:

Ordered pair of data members for the sum is 3 and 8

However, if we produced a cout<< statement for the A object, we will find a surprise, which is that the result of the calculation does not conform to standard arithmetic. If we write the code

```cpp
int main () {
OrderedPair A (1, 3), B (2, 5);
OrderedPair C;
C = A + B;
cout << "Ordered pair of data members "
<< "for the A object is "
<< A.getX () << " and "
<< A.getY () << endl;
return EXIT_SUCCESS;
}
```

we will find that the values of the data members of the object A have also been updated. The output of the cout<< statement above will be as follows:

Ordered pair of data members for the A object is 3 and 8

This means that the value of the object A is affected by this execution. How can this be?

If we look at the original definition of the operator+ overload method, i.e., its header line, we see that the expression A + B can be rewritten as A.operator+(B). This format uses the original expression of the operator+ overload as a method of the OrderedPair class. In this format, the object A is clearly the target operand of the invocation of the operator+ method. Because the return value of this operator+ method is been defined as return-by-reference, the operand A receives a pointer to the value returned by this method. Accordingly the data members of the object A receive the values that have been calculated for the object that is returned from the operator+ method.

Note: In ordinary addition, this update of the object referenced by this is an undesirable side effect. But there are other situations in which it is acceptable. So the programmer is advised to check whether not this update of the initial parameter to the operator+ call is desirable. If this pass-by-reference form of the operator+ is not desirable, the programmer can revert to the form of the operator+ overload that uses pass-by-value, as shown in the preceding section.
