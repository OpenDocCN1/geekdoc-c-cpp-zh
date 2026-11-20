

## 类的静态函数成员

By declaring a function member as static, you make it independent of any particular object of the class. Referencing members of the class from within a static function must be done using qualified names (as you would do with an ordinary global function accessing a public data member). The static member function has the advantage that it exists, and can be called, even if no objects of the class exist. In this case, only static data members can be used because they are the only ones that exist. Thus, you can call a static function member of a class to examine static data members, even when you do not know for certain that any objects of the class exist. You could, therefore, use a static member function to determine whether some objects of the class have been created or, indeed, how many have been created.

Of course, after the objects have been defined, a static member function can access private as well as public members of class objects. A static function might have this prototype:

```
static void Afunction(int n);
```

A static function can be called in relation to a particular object by a statement such as the following:

```
aBox.Afunction(10);
```

where aBox is an object of the class. The same function could also be called without reference to an object. In this case, the statement would take the following form,

```
CBox::Afunction(10);
```

where CBox is the class name. Using the class name and the scope resolution operator serves to tell the compiler to which class the function Afunction() belongs.

## 类对象的指针和引用

Using pointers, and particularly references to class objects, is very important in object-oriented programming and, in particular, in the specification of function parameters. Class objects can involve considerable amounts of data, so using the pass-by-value mechanism by specifying parameters to a function to be objects can be very time-consuming and inefficient because each argument object will be copied. There are also some techniques involving the use of references that are essential to some operations with classes. As you'll see, you can't write a copy constructor without using a reference parameter.

## 对象的指针

You declare a pointer to a class object in the same way that you declare other pointers. For example, a pointer to objects of type CBox is declared in this statement:

```
CBox* pBox(nullptr); // Declare a pointer to CBox
```

You can now use this to store the address of a CBox object in an assignment in the usual way, using the address operator:

```
pBox = &cigar;        // Store address of CBox object cigar in pBox
```

As you saw when you used the this pointer in the definition of the Compare() member function, you can call a function using a pointer to an object. You can call the function Volume() for the pointer pBox in a statement like this:

```
cout << pBox->Volume();        // Display volume of object pointed to by pBox
```

Again, this uses the indirect member selection operator. This is the typical notation used by most programmers for this kind of operation, so from now on, I'll use it universally.

## 试一试：类的指针

Let's try exercising the indirect member access operator a little more. We will use the example Ex7_10.cpp as a base, but change it a little.

```cpp
// Ex7_13.cpp
// Exercising the indirect member access operator
#include <iostream>
using std::cout;
using std::endl;

class CBox
{
public:
    // Constructor definition
    explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
    {
        cout << endl << "Constructor called.";
        m_Length = lv;          // Set values of
        m_Width = bv;           // data members
        m_Height = hv;
    }

    // Function to calculate the volume of a box
    double Volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    // Function to compare two boxes which returns true
    // if the first is greater than the second, and false otherwise
    bool Compare(CBox* pBox) const
    {
        if(!pBox)
            return 0;
        return this->Volume() > pBox->Volume();
    }

private:
    double m_Length; // Length of a box in inches
    double m_Width; // Width of a box in inches
    double m_Height; // Height of a box in inches
};

int main()
{
CBox boxes[5]; // Array of CBox objects declared
CBox match(2.2, 1.1, 0.5); // Declare match box
CBox cigar(8.0, 5.0, 1.0); // Declare cigar object
CBox* pB1(&cigar); // Initialize pointer to cigar object address
CBox* pBox = nullptr; // Pointer to CBox initialized to null

cout << endl
<< "Address of cigar is " << pB1 // Display address
<< endl
<< "Volume of cigar is "
<< pB1->Volume(); // Volume of object pointed to

pB2 = &match;
if(pB2->Compare(pB1)) // Compare via pointers
cout << endl
<< "match is greater than cigar";
else
cout << endl
<< "match is less than or equal to cigar";

pB1 = boxes; // Set to address of array
boxes[2] = match; // Set 3rd element to match
cout << endl
<< "Volume of boxes[2] is " << (pB1 + 2)->Volume(); // Now access thru pointer

cout << endl;
return 0;
}
```

code snippet Ex7_13.cpp

If you run the example, the output looks something like that shown here:

```
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Address of cigar is 0012FE20
Volume of cigar is 40
match is less than or equal to cigar
Volume of boxes[2] is 1.21
```

Of course, the value of the address for the object `cigar` may well be different on your PC.

## 工作原理

The only change to the class definition isn't one of great substance. You have modified the `Compare()` function to accept a pointer to a `CBox` object as an argument. You have an `if` statement added to the function that guards against the possibility for the argument to be null. Now that you know about `const` member functions, you declare the `Compare()` as `const` because it doesn't alter the object. The function `main()` merely exercises pointers to `CBox` type objects in various, rather arbitrary, ways.

Within the `main()` function, you declare two pointers to `CBox` objects after declaring an array, `boxes`, and the `CBox` objects `cigar` and `match`. The first, `pB1`, is initialized with the address of the object `cigar`, and the second, `pB2`, is initialized to `nullptr`. All of this uses the pointer in exactly the same way you would when you're applying a pointer to a basic type. The fact that you are using a pointer to a type that you have defined yourself makes no difference.

You use `pB1` with the indirect member access operator to generate the volume of the object pointed to, and the result is displayed. You then assign the address of `match` to `pB2` and use both pointers in calling the compare function. Because the argument of the function `Compare()` is a pointer to a `CBox` object, the function uses the indirect member selection operator in calling the `Volume()` function for the object.

To demonstrate that you can use address arithmetic on the pointer `pB1` when using it to select the member function, you set `pB1` to the address of the first element of the array of type `CBox`, `boxes`. In this case, you select the third element of the array and calculate its volume. This is the same as the volume of `match`.

You can see from the output that there were seven calls of the constructor for `CBox` objects: five because of the array `boxes`, plus one each for the objects `cigar` and `match`.

Overall, there's virtually no difference between using a pointer to a class object and using a pointer to a basic type, such as `double`.

## 类对象的引用

References really come into their own when they are used with classes. As with pointers, there is virtually no difference between the way you declare and use references to class objects and the way in which we've already declared and used references to variables of basic types. To declare a reference to the object `cigar`, for instance, you would write this:

```
CBox& rcigar(cigar); // Define reference to object cigar
```

To use a reference to calculate the volume of the object `cigar`, you would just use the reference name where the object name would otherwise appear:

```
cout << rcigar.Volume(); // Output volume of cigar thru a reference
```

As you may remember, a reference acts as an alias for the object it refers to, so the usage is exactly the same as using the original object name.

