

## 默认拷贝构造函数

Suppose you define and initialize a CBox object like this:

```
CBox box1 (78.0, 24.0, 18.0);
```

You now want to create another CBox object, identical to box1. In other words you would like to initialize a new CBox object with box1. Let's try it.

## TRY IT OUT Copying Information Between Instances

The following example shows this in action:

```
// Ex7_09.cpp
// Initializing an object with an object of the same class
#include <iostream>
using std::cout;
using std::endl;

class CBox                                         // Class definition at global scope
{
   public:
   // Constructor definition
   explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0) :
                         m_Length(lv), m_Width(wv), m_Height(hv)
   { cout << "Constructor called." << endl; }

   // Function to calculate the volume of a box
   double volume()
   {
      return m_Length*m_Width*m_Height;
   }

   private:
   double m_Length;                                 // Length of a box in inches
   double m_Width;                                  // Width of a box in inches
   double m_Height;                                 // Height of a box in inches
};

int main()
{
   CBox box1 (78.0, 24.0, 18.0);
   CBox box2 (box1);                                // Initialize box2 with box1

   cout << "box1 volume = " << box1.volume() << endl
        << "box2 volume = " << box2.volume() << endl;

   return 0;
}
```

This example produces the following output:

```
Constructor called.
box1 volume = 33696
box2 volume = 33696
```

## How It Works

The program is working exactly as you would want, with both boxes having the same volume. However, as you can see from the output, our constructor was called only once — to create box1. So how was box2 created?

The mechanism is similar to when you had no constructor defined. The compiler supplied a default constructor to allow an object to be created. In this instance, the compiler generates a default version of what is referred to as a copy constructor.

A copy constructor does exactly what we're doing here — it creates a new object that is a copy of an existing object of the same type. The default version of the copy constructor creates a new object by copying the existing object, member by member.

This is fine for simple classes such as CBox, but for many classes — classes that have pointers as members, for example — the default copy constructor won't work as you would want. Indeed, with such classes the member-by-member copying that is done by the default copy constructor can create serious errors in your program. In these cases, you must create your own copy constructor, which will replace the default version. This requires a special approach that you'll look into more fully toward the end of this chapter and again in the next chapter.

## THE POINTER THIS

You wrote the volume() member of the CBox class in terms of the class member names in the definition of the class. Of course, every CBox object that you create contains their own independent set of these members, so there has to be a mechanism for the function to refer to the members of the particular object for which it is called.

When any member function executes, it always contains a hidden pointer with the name this, which contains the address of the object used to call the function. Therefore when the m_Length member name appears in the body of the volume() function, it's actually this->m_Length, which is the fully specified reference to the member of the object that is used to call the function. The compiler takes care of adding this to the member names in the function.

You can use this explicitly within a member function if you need to — when you want to return a pointer to the current object, for example.

## TRY IT OUT Explicit Use of this

You can add a public function to the CBox class that compares the volumes of two CBox objects:

```cpp
// Ex7_10.cpp
// Using the pointer this
#include <iostream>
using std::cout;
using std::endl;

class CBox
// Class definition at global scope
{
public:
// Constructor definition
explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0) :
m_Length{lv}, m_Width{wv}, m_Height{hv}
{
cout << "Constructor called." << endl;
}
// Function to calculate the volume of a box
double volume()
{
return m_Length*m_Width*m_Height;
}
// Function to compare two boxes which returns true
// if the first is greater than the second, and false otherwise
bool compare(CBox& xBox)
{
return this->volume() > xBox.volume();
}
private:
double m_Length; // Length of a box in inches
double m_Width; // Width of a box in inches
double m_Height; // Height of a box in inches
};
int main()
{
CBox match {2.2, 1.1, 0.5}; // Define match box
CBox cigar {8.0, 5.0, 1.0}; // Define cigar box
if(cigar.compare(match))
cout << "match is smaller than cigar" << endl;
else
cout << "match is equal to or larger than cigar" << endl;
return 0;
}
```

## How It Works

The compare() member returns true if the CBox object for which the member function is called has a greater volume than the CBox object passed as the argument, and false if it doesn't. The parameter to compare() is a reference type to avoid unnecessary copying of the argument. In the return statement, the prefixed object is referred to through the pointer access operator, using the indirect member access operator, ->.

Remember that you use the direct member access operator when accessing members through objects and the indirect member access operator when accessing members through pointers to objects. this is a pointer, so you use the -> operator.

The -> operator works the same for pointers to class objects as it did when you were dealing with a struct. Using this here demonstrates that it exists and *does* work, but it's quite unnecessary to use it explicitly in this case. You could change the return statement in `compare()` to:
`return volume() > xBox.volume();`

You will find that the program works just as well. Any references to unadorned member names are automatically the members of the object pointed to by `this`.

You use the `compare()` function in `main()` to check the relationship between the volumes of the objects `match` and `cigar`. The output is:

```
Constructor called.
Constructor called.
match is smaller than cigar
```

This confirms that the cigar object is larger than the `match` object.

It wasn't essential to define the `compare()` function as a class member. You could just as well have written it as an ordinary function with the objects as arguments. Note that this isn't true of the `volume()` function because it needs to access the private data members of the class. Of course, if you implemented `compare()` as an ordinary function, it wouldn't have access to the pointer `this`, but it would still be very simple:

```cpp
// Comparing two CBox objects - ordinary function version
bool compare(CBox& box1, CBox& box2)
{
    return box1.volume() > box2.volume();
}
```

This has two CBox objects as arguments and returns true if the volume of the first is greater than the second. You could use this function to perform the same function as in the last example with this statement:

```cpp
if(compare(cigar, match))
    cout << "match is smaller than cigar" << endl;
else
    cout << "match is equal to or larger than cigar" << endl;
```

If anything this looks slightly better and easier to read than the original, however, there's a much better way to do this, which you'll learn about in the next chapter.

## CONST OBJECTS

The `volume()` function in the `CBox` class doesn't alter the object for which it is called; neither does a function such as `getHeight()` that returns the value of the `m_Height` member. Likewise, the `compare()` function in the previous example didn't change the class objects. This may seem at first sight to be a mildly interesting but largely irrelevant observation, but it isn't — it's quite important. Let's think about it.

