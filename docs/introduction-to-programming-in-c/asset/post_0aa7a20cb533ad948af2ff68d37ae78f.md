
these statements we see that the getCount method can be accessed with any of the names of the instantiated objects occurring to the left of the dot (.) operator.

```cpp
STATIC A;
cout << "Current number of objects is " << A.getCount()
<< " for value " << A.getValue() << endl;
STATIC B ('B');
cout << "Current number of objects is " << B.getCount()
<< " for value " << B.getValue() << endl;
STATIC C (B);
cout << "Current number of objects is " << C.getCount()
<< " for value " << C.getValue() << endl;
C.putValue ('C');
cout << "Current number of objects is " << C.getCount()
<< " for value " << C.getValue() << endl;
```

The next three lines of the main take a different approach to instantiating an object of the STATIC class. They define a pointer to STATIC, named D. Then they use the new operator to allocate Heap memory for a STATIC object whose value data member is provided with the value D by using the overload constructor of the class. The third statement tests if the required memory has been successfully assigned. The following subordinate scope will be shown and discussed next, after these three lines of code.

```cpp
STATIC* D;
D = new STATIC ('D');
if ( D != NULL)
```

If the space for the new object has been allocated in Heap memory and the object D has been instantiated, the following scope of the if statement displays the current count of objects and the value of the data member appValue which is retained in the object D. Then, the delete operator is used to deallocate the object, and another display of the current count of objects is made.

```cpp
{ cout << "Current number of objects is " << D->getCount()
<< " for value " << D->getValue() << endl;
delete D;
cout << "Current number of objects is " << STATIC::getCount()
<< " after deleting object D" << endl;
}
```

Finally, we see that the first three STATIC objects that were instantiated in the main function are deconstructed in reverse order at the point of the closing curly brace for the main.

A complete listing of this program appears below, and this will be followed by a transcript of the display output from a run of the program. These can be correlated with the discussion above.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
#include <cstdlib>

class STATIC {
private:
	char appValue;
	static int count; // declaration of static data member to count
				 // instantiated STATIC objects
public:
	STATIC () { appValue = 'A'; ++count; } // default constructor
	STATIC (char x) { appValue = x; ++count; } // overload constructor
	STATIC (STATIC& X) { appValue = X.appValue; ++count; } // copy constructor
	~STATIC (); // destructor prototype
	static int getCount ( ) { return count; }
	static void decrementCount ( ) { --count; }
	char getValue ( ) { return appValue; }
	void putValue ( char x ) { appValue = x; }
};

int STATIC::count = 0; // initialize count
```

STATIC::~STATIC () {
    cout << "Deleting object number " << getCount() << " for value "
         << getValue() << endl;
    --count;
}

```cpp
int main ()
{
    STATIC A;             // instantiation using default constructor
    cout << "Current number of objects is " << A.getCount() << " for value "
         << A.getValue() << endl;
    STATIC B ('B');       // using overload constructor
    cout << "Current number of objects is " << B.getCount() << " for value "
         << B.getValue() << endl;
    STATIC C (B);         // using copy constructor
    cout << "Current number of objects is " << C.getCount() << " for value "
         << C.getValue() << endl;
    C.putValue ('C');     // updating object's value data member
    cout << "Current number of objects is " << C.getCount() << " for value "
         << C.getValue() << endl;
    STATIC* D;            // declare D as pointer to STATIC
    D = new STATIC ('D'); // overload constructor used here when
                          // creating object in Heap
    if ( D != NULL) {
        cout << "Current number of objects is " << D->getCount()
             << " for value " << D->getValue() << endl;
        delete D;         // explicitly delete object pointed to by pointer variable D
        cout << "Current number of objects is " << STATIC::getCount()
             << " after deleting object D" << endl;
        STATIC::decrementCount (); // explicitly reduce count of objects
        cout << "Current number of objects is " << STATIC::getCount()
             << " after decrementing count" << endl;
    }
    cout << "End of main" << endl;
    return EXIT_SUCCESS;  // objects C, B and A deleted here by destructor
}
```

The output from the execution of this program is as follows.

```cpp
Current number of objects is 1 for value A
Current number of objects is 2 for value B
Current number of objects is 3 for value B
Current number of objects is 3 for value C
Current number of objects is 4 for value D
Deleting object number 4 for value D
Current number of objects is 3 after deleting object D
Current number of objects is 2 after decrementing count
End of main
Deleting object number 2 for value C
Deleting object number 1 for value B
Deleting object number 0 for value A
```

## 12.8 Example of Programming for an OrderedPair class

In the two examples that follow in this section and the next, pay attention to the problem analyses for each. Good object-oriented problem analysis may take many forms.

However, its main purpose is to explicitly describe the needs for which a program will be written. For example, you will see that the calling program that demonstrates the OrderedPair class needs to declare a minimum of two objects in order to complete its work, while the calling program that uses the AddSum class requires the declaration of only one object.

The first example below uses a two-dimensional point, i.e., a point in a plane. Such a point requires only two coordinates expressed as an ordered pair of numbers to be fully identified. These are retained in the private data members x and y, which are defined as double-precision. Also, we see that there are ten methods specified for the OrderedPair class, which will access the data members of the objects of the class in various ways. These methods will be fully defined subsequent to the class definition itself.

```cpp
class OrderedPair {
public:
    OrderedPair ();
    OrderedPair (double, double);
    OrderedPair (OrderedPair&);
    ~OrderedPair();
    void putX(double);
    double getX();
    void putY(double);
    double getY();
    double distanceToOtherPoint(const OrderedPair);
    double slopeOfLine(const OrderedPair);
private:
    double x;
    double y;
};
```

The three constructors allow the program to declare new objects in the three available ways. The default constructor will provide values of 0 for the two data members. The overload constructor will allow the program to specify variable names or hard-coded values for the data members, and the copy constructor gives the reference to another OrderedPair object that already exists. That OrderedPair object will provide the initial values for the newly-created OrderedPair object. The full definitions of the three constructors are as follows:

```cpp
OrderedPair::OrderedPair() { x = y = 0; }
OrderedPair::OrderedPair(double a, double b) { x = a; y = b; }
OrderedPair::OrderedPair(OrderedPair & Z) { x = Z.x; y = Z.y; }
```

Following the three constructors is the destructor, which is not essential for the OrderedPair class of objects because there is no action to perform when the program exits the scope in which the object is defined.

```cpp
OrderedPair::~OrderedPair() { }
```

All four of the above methods are not directly callable from the using program, and they do not have designated return-types.

Observe that the default constructor for the **OrderedPair** class can be programmed as

```cpp
OrderedPair::OrderedPair() {}
```

This minimal definition is allowed for the purpose of inheritance, which is discussed in Chapter 18, "Inheritance and Delegation (Polymorphism)." However, it does not do any initializations.

Next are the four methods to access the `x` and `y` data members to **put** and **get** their values. Because these methods are directly callable from the **using** program, they have return-types. The two **put** methods have return-type **void** because they have no actual data to return to the caller. But, they each have a parameter that provides an update value for either the `x` or `y` data member. The two **get** methods have return-types of **double** because they provide the double-precision value of their respective data members to the caller. Also, we note that these two methods do not require parameters because they receive no incoming data values.

```cpp
void OrderedPair::putX(double a) {x = a;}
double OrderedPair::getX() {return x;}
void OrderedPair::putY(double a) {y = a;}
double OrderedPair::getY() {return y;}
```

These four methods, which provide access to each of the data members of objects of the **OrderedPair** class, serve the valuable purpose of making the data members of the class more accessible to calling code in the program.
