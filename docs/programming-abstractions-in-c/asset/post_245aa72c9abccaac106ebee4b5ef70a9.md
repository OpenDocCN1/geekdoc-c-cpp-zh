
## FIGURE 6-1 A simple version of the Point class

```cpp
/* 
 * Class: Point 
 * 
 * This class represents an x-y coordinate point on a two-dimensional 
 * integer grid. 
 */ 
 
#include <string> 
#include "strlib.h" 
using namespace std; 
 
class Point { 
 public: 
   Point() { 
     x = 0; 
     y = 0; 
   } 
 
   Point(int xc, int yc) { 
     x = xc; 
     y = yc; 
   } 
 
   int getX() { 
     return x; 
   } 
 
   int getY() { 
     return y; 
   } 
 
   string toString() { 
     return "(" + integerToString(x) + ", " 
          + integerToString(y) + ")"; 
   } 
 
 private: 
   int x; 
   int y; 
 };
```

For the most part, the code in Figure 6-1 should be easy to understand. The only subtlety that might cause confusion shows up in the names of the parameters to the second form of the constructor. Logically, the constructor takes an x and a y coordinate, and it is therefore reasonable to expect that the parameter names would be x and y instead of xc and yc (where I’ve included the c to suggest the word coordinate). Using the names x and y as parameters to the constructor would result in confusion as to whether a reference to the variable x was intended to refer to the parameter or to the instance variable with that name.

Having one variable hide an identically named variable in some larger scope is called **shadowing**. In Chapter 11, you'll learn a simple technique to resolve this ambiguity; unfortunately, that technique depends on concepts that are as yet beyond your knowledge. For the moment, therefore, the examples in this text avoid the problem of shadowing altogether by choosing different names for parameters and instance variables.

The other question you may have after reading the code in Figure 6-1 is why certain methods aren't part of the class. Although the getter methods make it possible to get information out of a `Point` object, the current definition provides no means of changing the values of these fields. One approach that is useful in some situations is to export methods that set the values of specific instance variables. Such methods are called **mutators** or, more informally, **setters**. If the `Point` class were to export a `setX` and a `setY` method that allowed the client to change the values of these fields, you could easily replace any application that previously used the old structure type with a version that relies entirely on the new `Point` class. All you would need to do is replace every assignment of the form

```
pt.x = value;
```

with a call to

```
pt.setX(value);
```

Similarly, every reference to `pt.y` that isn't on the left side of an assignment statement would need to be rewritten as `pt.getY()`.

It is, however, a bit unsatisfying to think about adding setter methods to a class so soon after deciding that it was important to make its instance variables private. After all, part of the reason for making instance variables private is to ensure that clients don't have unrestricted access to them. Having every instance variable in a class come with a public setter method circumvents those restrictions and eliminates the advantages one might have obtained by making those variables private in the first place. In general, it is considerably safer to allow clients to **read** the values of the instance variables than it is to have clients **change** those values. As a result, setter methods are far less common than getters in object-oriented design.

Many programmers, in fact, take the recommendation against allowing change to an even higher level by making it impossible to change the values of any instance variables after an object has been created. Classes designed in this way are said to be **immutable**. The `Point` class is immutable, as that concept tends to be defined in practice in C++. Although it is still possible to change the contents of a `Point` object by assigning another `Point` to it, there is no way to change the individual fields in a point independently.

## Separating the interface from the implementation

The `Point` class as it appears in Figure 6-1 is useful only if you plan to use that class entirely within the context of a single source file. It is generally more useful to export class definitions in a library, thereby making those definitions available to a broader set of applications. In this case, what you would like to do is create a `point.h` file that serves as the interface for the class and a separate `point.cpp` file that includes the corresponding implementation.

As you know from Chapter 2, an interface typically contains only the prototypes for its functions and not the full implementation. The same is true for the methods in a class. The class definition in the interface includes only the method prototypes, deferring the code for those methods to the implementation. The header files therefore look similar to header files for the other libraries you have seen, except for the fact that the prototypes appear inside a class definition. The structure of the implementation file, however, is somewhat different.

In C++, when you separate the interface for a class from its implementation, the class definition itself exists only in the `.h` file. The corresponding code appears in the `.cpp` file as independent method definitions that are not nested within a class definition in the way that the prototypes are. For this reason, the method definitions need to specify the class to which they belong in a different way. In C++, this identification is accomplished by adding the class name as a `qualifier` before the method name, separating the two with a double colon. Thus, the fully qualified name of the `getX` method in the `Point` class is `Point::getX`.

Once that minor syntactic wrinkle is out of the way, the implementations are straightforward. Figure 6-2 provides a complete interface for the `Point` class, and the corresponding implementation appears in Figure 6-3.

## Hiding the underlying representation

One of the primary reasons for separating an interface from its implementation is that doing so hides complexity from the client. A well-designed interface contains only the information that is necessary to use the entries it exports. The details of how those entries work should be hidden inside the interface. The `point.h` interface in Figure 6-2 approaches this goal by specifying only the prototypes for the methods; the corresponding implementations are hidden away in `point.cpp`.

### FIGURE 6-2 Preliminary interface for the Point class

```cpp
/* File: point.h
 *
 * This interface exports the Point class, which represents a point on
 * a two-dimensional integer grid.
 */

#ifndef _point_h
#define _point_h

#include <string>

class Point {
public:
/*
 * Constructor: Point
 * Usage: Point origin;
 *        Point pt(xc, yc);
 * --------------------------
 * Creates a Point object. The default constructor sets the coordinates
 * to 0; the second form sets the coordinates to xc and yc.
 */
Point();
Point(int xc, int yc);

/*
 * Methods: getX, getY
 * Usage: int x = pt.getX();
 *        int y = pt.getY();
 * --------------------------
 * These methods returns the x and y coordinates of the point.
 */
int getX();
int getY();

/*
 * Method: toString
 * Usage: string str = pt.toString();
 * --------------------------
 * Returns a string representation of the Point in the form "(x,y)".
 */
std::string toString();

private:
int x; /* The x-coordinate */
int y; /* The y-coordinate */
};

#endif
```

### FIGURE 6-3 Preliminary implementation of the Point class

```cpp
/**
 * File: point.cpp
 *
 * This file implements the point.h interface.
 */
#include <string>
#include "point.h"
#include "strlib.h"
using namespace std;
/**
 * Implementation notes: Constructors
 * The constructors initialize the instance variables x and y. In the
 * second form of the constructor, the parameter names are xc and yc
 * to avoid the problem of shadowing the instance variables.
 */
Point::Point() {
   x = 0;
   y = 0;
}

Point::Point(int xc, int yc) {
   x = xc;
   y = yc;
}

/**
 * Implementation notes: Getters
 * The getters return the value of the corresponding instance variable.
 * No setters are provided to ensure that Point objects are immutable.
 */
int Point::getX() {
   return x;
}

int Point::getY() {
   return y;
}

/**
 * Implementation notes: toString
 * The implementation of toString uses the integerToString function
 * from the strlib.h interface.
 */
string Point::toString() {
   return "(" + integerToString(x) + "," + integerToString(y) + ")";
}
```
